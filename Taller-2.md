# Migración a Microservicios (Strangler Pattern)

## Módulo Estrangulado: Procesamiento de Pagos

---

## Matriz de Decisión

| Módulo             | Carga CPU | Frecuencia de Cambio | Acoplamiento con DB | Decisión                  |
|--------------------|-----------|----------------------|---------------------|---------------------------|
| Autenticación      | Baja      | Baja                 | Alto (JWT global)   | ✅ Mantener en Django      |
| Catálogo/Productos | Media     | Media                | Alto (FK inventory) | ✅ Mantener en Django      |
| Órdenes            | Media     | Baja                 | Alto (cart+products)| ✅ Mantener en Django      |
| **Pagos**          | **Alta**  | **Alta**             | **Bajo (stateless)**| 🔴 **Estrangular → Flask** |

### Justificación

El módulo de pagos fue seleccionado como candidato a estrangular por las siguientes razones:

1. **Alta frecuencia de cambio**: Los métodos de pago cambian constantemente (nuevas pasarelas, actualizaciones de APIs de bancos, nuevos métodos como Nequi o Daviplata).
2. **Carga por latencia externa**: Las llamadas a APIs bancarias (PSE, procesadoras de tarjetas) bloquean el hilo principal de Django, causando timeouts para otros usuarios.
3. **Bajo acoplamiento**: Gracias al `PaymentFactory` ya implementado, la lógica de pagos es prácticamente stateless y no tiene dependencias directas con otras tablas de la base de datos.
4. **Lógica autocontenida**: Los `PaymentProcessor` son unidades independientes, fáciles de extraer sin romper el resto del sistema.

---

## Arquitectura Nueva

```mermaid
graph TD
    Cliente -->|HTTP :80| Nginx

    Nginx -->|/api/v1/ → legacy| Django["Django\n(Monolito)\n:8000"]
    Nginx -->|/api/v2/payments/ → nuevo| Flask["Flask\n(Microservicio Pagos)\n:5000"]

    Django --> DB[(PostgreSQL)]
    Flask -.->|stateless, sin DB| Flask
```

---

## Separación Técnica

### Ruteo Nginx

```nginx
    # ── Microservicio Flask (Estrangulado) ─────────────────────────────────
    location /api/v2/payments/ {
        proxy_pass         http://flask_payment_service;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_read_timeout 60s;
    }

    # ── Monolito Django (Legacy) ───────────────────────────────────────────
    location / {
        proxy_pass         http://django_web;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_read_timeout 60s;
    }
```

### Endpoints

| Versión | Endpoint | Servicio |
|---------|----------|----------|
| `v1` | `POST /api/v1/payments/process/` | Django (legacy) |
| `v1` | `GET  /api/v1/payments/methods/` | Django (legacy) |
| `v2` | `POST /api/v2/payments/process/` | Flask ⭐ nuevo |
| `v2` | `GET  /api/v2/payments/methods/` | Flask ⭐ nuevo |
| `v2` | `GET  /api/v2/payments/health/`  | Flask ⭐ nuevo |

### Ejemplo de uso — microservicio Flask

```bash
# Procesar pago PSE
curl -X POST http://localhost/api/v2/payments/process/ \
  -H "Content-Type: application/json" \
  -d '{
    "payment_method": "pse",
    "amount": 4800000,
    "payment_data": {
      "bank_code": "1022",
      "document_type": "CC",
      "document_number": "123456789"
    }
  }'

# Respuesta
{
  "status": "pending",
  "transaction_id": "PSE-1022-001",
  "amount": 4800000,
  "method": "pse",
  "redirect_url": "https://pse.com/pay/..."
}
```

---

## Impacto Esperado en el Sistema

- **Disponibilidad**: Si el microservicio de pagos falla, el resto del monolito (catálogo, órdenes, usuarios) sigue funcionando sin interrupción.
- **Escalabilidad independiente**: El servicio de pagos puede escalarse horizontalmente sin afectar Django.
- **Despliegues independientes**: Actualizaciones de pasarelas de pago no requieren redesplegar todo el monolito.
- **Migración gradual**: El endpoint `/api/v1/payments/` sigue funcionando en Django durante la transición; los clientes se migran a `v2` progresivamente.

---

## Cómo levantar el sistema

```bash
# Construir y levantar todos los servicios
docker compose up --build

# Verificar que el microservicio está vivo
curl http://localhost/api/v2/payments/health/
# {"service": "flask-payment-service", "status": "ok"}
```

---

## Estructura de archivos agregados

```
cellhub/
├── flask_payment_service/     ← Microservicio nuevo
│   ├── app.py                 ← Rutas Flask
│   ├── processors.py          ← PaymentFactory + Processors (extraído de Django)
│   ├── requirements.txt
│   └── Dockerfile
├── nginx/
│   └── nginx.conf             ← Bifurcación de tráfico v1/v2
├── docker-compose.yml         ← Orquestación completa
└── Dockerfile                 ← Django (existente, dockerizado)
```

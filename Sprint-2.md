<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CellHub — Wiki Entrega 2</h1>
<p><strong>Universidad EAFIT</strong>
<strong>Tópicos Especiales en Ingeniería de Software</strong></p>

Integrante | GitHub
-- | --
Samuel Daza Carvajal | @sdazac
Arturo Murgueytio | @ArturoM05
Esteban Salazar Orozco | @Salazarrrrr


<hr>
<h2>10. Guía de uso rápido</h2>
<h3>Credenciales de prueba</h3>
<pre><code>Admin:   admin   / admin123      → http://3.94.94.27/admin/
Usuario: juan123 / password123   → login via API
</code></pre>
<h3>Despliegue local con Docker Compose</h3>
<pre><code class="language-bash">git clone https://github.com/ArturoM05/CellHub.git
cd CellHub
docker compose build
docker compose up -d
# Acceder en http://localhost/
</code></pre>
<h3>Conexión SSH a EC2</h3>
<pre><code class="language-bash">ssh -i cellhub-key.pem ubuntu@3.94.94.27

# Verificar servicios
docker ps

# Ver logs
docker compose logs -f django_web

# Actualizar código
git pull &amp;&amp; docker compose restart django_web
</code></pre>
<h3>Comandos de diagnóstico útiles</h3>
<pre><code class="language-bash"># Ver todos los logs en tiempo real
docker compose logs -f

# Revisar log de bootstrap
tail -f /var/log/cellhub-bootstrap.log

# Verificar todos los endpoints clave
curl http://3.94.94.27/health/
curl http://3.94.94.27/api/v1/system/info/
curl http://3.94.94.27/api/v1/products/
curl http://3.94.94.27/api/v1/ally/info/
</code></pre>
<hr>
<p><strong>Versión:</strong> 2.0.0
<strong>Fecha:</strong> Mayo 2026
<strong>Repositorio:</strong> https://github.com/ArturoM05/CellHub
<strong>IP de producción:</strong> http://3.94.94.27</p></body></html><!--EndFragment-->
</body>
</html>

# CellHub — Wiki Entrega 2

**Universidad EAFIT**

**Tópicos Especiales en Ingeniería de Software**

| Integrante | GitHub |
|-----------|--------|
| Samuel Daza Carvajal | [[@sdazac](https://github.com/sdazac)]  (https://github.com/sdazac)  |
| Arturo Murgueytio | [[@ArturoM05](https://github.com/ArturoM05)]  (https://github.com/ArturoM05) |
| Esteban Salazar Orozco | [[@Salazarrrrr](https://github.com/Salazarrrrr)]  (https://github.com/Salazarrrrr) |

---

## Tabla de contenidos

1. [[Descripción general](https://claude.ai/chat/63facef8-3441-4458-8f66-82b416f32272#1-descripci%C3%B3n-general)](#1-descripción-general)
2. [[Arquitectura del sistema](https://claude.ai/chat/63facef8-3441-4458-8f66-82b416f32272#2-arquitectura-del-sistema)](#2-arquitectura-del-sistema)
3. [[Infraestructura y despliegue](https://claude.ai/chat/63facef8-3441-4458-8f66-82b416f32272#3-infraestructura-y-despliegue)](#3-infraestructura-y-despliegue)
4. [[Patrones de diseño implementados](https://claude.ai/chat/63facef8-3441-4458-8f66-82b416f32272#4-patrones-de-dise%C3%B1o-implementados)](#4-patrones-de-diseño-implementados)
5. [[Servicios y endpoints](https://claude.ai/chat/63facef8-3441-4458-8f66-82b416f32272#5-servicios-y-endpoints)](#5-servicios-y-endpoints)
6. [[Integración con equipo aliado](https://claude.ai/chat/63facef8-3441-4458-8f66-82b416f32272#6-integraci%C3%B3n-con-equipo-aliado)](#6-integración-con-equipo-aliado)
7. [[Comunicación asíncrona](https://claude.ai/chat/63facef8-3441-4458-8f66-82b416f32272#7-comunicaci%C3%B3n-as%C3%ADncrona)](#7-comunicación-asíncrona)
8. [[Internacionalización (i18n)](https://claude.ai/chat/63facef8-3441-4458-8f66-82b416f32272#8-internacionalizaci%C3%B3n-i18n)](#8-internacionalización-i18n)
9. [[Correcciones Entrega 1](https://claude.ai/chat/63facef8-3441-4458-8f66-82b416f32272#9-correcciones-entrega-1)](#9-correcciones-entrega-1)
10. [[Guía de uso rápido](https://claude.ai/chat/63facef8-3441-4458-8f66-82b416f32272#10-gu%C3%ADa-de-uso-r%C3%A1pido)](#10-guía-de-uso-rápido)

---

## 1. Descripción general

CellHub es una plataforma de e-commerce especializada en la venta de celulares y accesorios. Desarrollada como proyecto universitario para la materia de Topología de Ingeniería de Software.

La Entrega 2 evoluciona la arquitectura monolítica hacia un ecosistema híbrido y resiliente desplegado en AWS Academy, aplicando el **Strangler Pattern** para extraer funcionalidades a microservicios, orquestando el tráfico mediante **Nginx como API Gateway**, e implementando **comunicación asíncrona** con Celery y Redis.

**Stack tecnológico:**

| Capa | Tecnología |
|------|-----------|
| Backend principal | Django 4.2 + Django REST Framework |
| Microservicio de pagos | Flask |
| Frontend | React + Vite + Shopify Polaris |
| Base de datos | PostgreSQL 16 |
| Cache / Message Broker | Redis 7 |
| Tareas asíncronas | Celery |
| API Gateway | Nginx 1.27 |
| Contenedores | Docker Compose |
| Cloud | AWS Academy — EC2 Ubuntu 24.04 LTS |
| Autenticación | JWT (SimpleJWT) |
| Documentación API | drf-spectacular (Swagger UI) |

---

## 2. Arquitectura del sistema

### Diagrama de arquitectura

<!-- INSERTAR IMAGEN DEL DIAGRAMA AQUÍ -->
> 📌 *Diagrama de arquitectura con topología AWS, servicios Docker y flujo de tráfico Nginx.*

### Descripción del flujo

```
Internet
    │
    ▼
Nginx (puerto 80) — API Gateway  [IP: 3.94.94.27]
    ├── /          → React frontend (archivos estáticos)
    ├── /api/v1/   → Django monolito (puerto 8000 interno)
    └── /api/v2/   → Flask microservicio pagos (puerto 5000 interno)

Django
    ├── PostgreSQL 16 (puerto 5432 interno)
    ├── Redis 7     (puerto 6379 interno)
    └── Celery Worker
```

### Patrón Strangler aplicado

Nginx bifurca el tráfico entre el monolito Django (`/api/v1/`) y el microservicio Flask (`/api/v2/`). Flask reemplaza gradualmente funcionalidades de pagos sin necesidad de reescribir el monolito completo ni interrumpir el servicio.

---

## 3. Infraestructura y despliegue

### Instancia EC2 en AWS Academy

| Parámetro | Valor |
|-----------|-------|
| IP elástica | `3.94.94.27` |
| AMI | Ubuntu Server 24.04 LTS |https://github.com/ArturoM05/CellHub/wiki/_new
| Tipo de instancia | t3.small (2 vCPU, 2 GB RAM) |
| Almacenamiento | 8 GiB gp3 |
| Región | us-east-1 |
| Security Group | SSH 22, HTTP 80, HTTPS 443 |
| Swap adicional | 2 GB (configurado en user-data) |

### Servicios Docker Compose

| Contenedor | Imagen | Puerto | Función |
|-----------|--------|--------|---------|
| `cellhub_nginx` | nginx:1.27-alpine | 80 | API Gateway |
| `cellhub_django` | cellhub-django_web | 8000 (interno) | Monolito principal |
| `cellhub_flask` | cellhub-flask_payment_service | 5000 (interno) | Microservicio pagos |
| `cellhub_db` | postgres:16-alpine | 5432 (interno) | Base de datos |
| `cellhub_redis` | redis:7-alpine | 6379 | Broker y cache |
| `cellhub_celery` | cellhub-celery_worker | — | Worker tareas asíncronas |

Todos los servicios tienen **health checks**, **restart policy `unless-stopped`**, **logging centralizado** y están conectados en la red interna `cellhub_network`.

### Auto-despliegue con user-data

El archivo `user-data.sh` se ejecuta automáticamente al crear la instancia EC2 y realiza:

1. Configuración de 2 GB de swap
2. Instalación de Docker y Docker Compose
3. Clonado del repositorio desde GitHub
4. `docker-compose build && docker-compose up -d`
5. Ejecución de migraciones y carga de seed data
6. Log completo en `/var/log/cellhub-bootstrap.log`

Todo el proceso tarda aproximadamente 4–5 minutos sin intervención manual.

### Verificación del despliegue

```bash
# Health check del sistema
curl http://3.94.94.27/health/
# → {"status":"up"}

# Estado de servicios Django, Redis y Celery
curl http://3.94.94.27/api/v1/system/info/
# → {"service":"cellhub","version":"1.0.0","database":{"status":"connected"},
#    "broker":{"status":"connected"},"celery":{"status":"connected","workers":1}}

# Documentación interactiva
http://3.94.94.27/api/docs/
```

---

## 4. Patrones de diseño implementados

### 4.1 Builder Pattern

**Archivos:** `core/builders/order_builder.py`, `core/builders/product_query_builder.py`

Permite construir objetos complejos paso a paso con encadenamiento fluido. Corregido en E2 para cumplir correctamente el patrón:

- Todos los métodos retornan `self` para habilitar el encadenamiento
- `build()` valida campos obligatorios y lanza `ValueError` si faltan
- `_reset()` limpia el estado interno tras construir para evitar reuso accidental

```python
order = (
    OrderBuilder(user=request.user)
    .add_item(product=iphone, quantity=1, price=Decimal("4800000"))
    .set_shipping_address(address)
    .set_payment_method("pse")
    .add_notes("Entregar en portería")
    .build()
)
```

### 4.2 Factory Pattern

**Archivo:** `core/factories/payment_factory.py`

Gestiona la creación de procesadores de pago. Corregido en E2 para cumplir el principio **Abierto/Cerrado (OCP)**:

- Registry dinámico con diccionario en lugar de `if/elif`
- Método `register()` para agregar nuevos procesadores sin modificar el factory
- Manejo de métodos desconocidos con `ValueError` descriptivo

```python
# Agregar un nuevo método de pago sin modificar el factory
PaymentFactory.register("daviplata", DaviPlataProcessor)
processor = PaymentFactory.get_processor("daviplata")
```

Procesadores disponibles: `credit_card`, `pse`, `cash`, `nequi`.

### 4.3 Adapter Pattern

**Archivo:** `core/adapters/third_party.py`

Desacopla el sistema de las APIs externas mediante una interfaz abstracta:

- `ThirdPartyAdapter`: interfaz abstracta
- `RequestsThirdPartyAdapter`: implementación HTTP real
- `MockThirdPartyAdapter`: implementación para testing sin API externa

Si la API externa cambia su contrato, solo se actualiza el adapter — el resto del sistema no se entera.

**Endpoints que lo usan:**
```
GET /api/v1/products/external/?query=samsung
GET /api/v1/products/external-pricing/{product_id}/
POST /api/v1/orders/submit-to-ally/
```

### 4.4 Proxy Pattern (consumo del servicio aliado)

**Archivo:** `core/views_ally.py`

Django actúa como proxy hacia el servicio del equipo aliado, evitando problemas de CORS en el frontend y centralizando el manejo de errores:

- Mide latencia de la respuesta del aliado
- Normaliza el formato de respuesta al esquema interno de CellHub
- Maneja gracefully: `ConnectionError`, `Timeout`, `HTTPError`, respuesta no JSON

---

## 5. Servicios y endpoints

### Endpoints principales

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| GET | `/health/` | Estado del API Gateway | No |
| GET | `/api/v1/system/info/` | Info del sistema (para aliados) | No |
| POST | `/api/v1/users/register/` | Registro de usuario | No |
| POST | `/api/v1/users/login/` | Login → JWT | No |
| GET | `/api/v1/products/` | Catálogo con filtros | No |
| GET | `/api/v1/products/{id}/specs/` | Especificaciones técnicas | No |
| GET | `/api/v1/products/compare/?ids=1,2` | Comparar productos | No |
| GET | `/api/v1/products/external/?query=` | Productos via Adapter | No |
| GET | `/api/v1/inventory/{id}/stock/` | Verificar stock | No |
| GET | `/api/v1/cart/` | Ver carrito | Sí |
| POST | `/api/v1/cart/items/` | Agregar al carrito | Sí |
| POST | `/api/v1/orders/create/` | Crear orden (Builder) | Sí |
| POST | `/api/v1/payments/process/` | Procesar pago (Factory) | Sí |
| GET | `/api/v1/ally/info/` | Proxy servicio aliado | No |
| GET | `/api/docs/` | Swagger UI interactivo | No |
| GET | `/admin/` | Panel de administración | Admin |

### Filtros de productos

```
GET /api/v1/products/?brand=Samsung
GET /api/v1/products/?os=ios
GET /api/v1/products/?min_price=1000000&max_price=5000000
GET /api/v1/products/?min_ram=8
GET /api/v1/products/?q=galaxy&ordering=-price
GET /api/v1/products/?in_stock=true
```

### Autenticación JWT

```bash
POST /api/v1/users/login/
Body: {"username": "juan123", "password": "password123"}

# Respuesta:
{"access": "eyJ...", "refresh": "eyJ..."}

# Uso en headers:
Authorization: Bearer eyJ...
```

---

## 6. Integración con equipo aliado

### Servicio que CellHub expone

El equipo aliado consume el endpoint de información del sistema:

```
GET http://3.94.94.27/api/v1/system/info/
```

Respuesta:
```json
{
  "service": "cellhub",
  "version": "1.0.0",
  "environment": "development",
  "database": {"status": "connected", "backend": "django.db.backends.sqlite3"},
  "broker": {"status": "connected", "backend": "redis://redis:6379/0"},
  "celery": {"status": "connected", "workers": 1}
}
```

### Servicio que CellHub consume

CellHub consume el sistema del equipo aliado a través de un proxy Django:

```
GET http://3.94.94.27/api/v1/ally/info/
```

El proxy en `core/views_ally.py` llama internamente a `http://34.206.119.120/api/v1/sistema/info/` y retorna:

```json
{
  "status": "ok",
  "source": "ally_service",
  "latency_ms": 145,
  "fetched_at": "2026-05-24T20:00:00Z",
  "data": { ... },
  "summary": {
    "videojuegos": 10,
    "planes": 5,
    "suscripciones": 20,
    "usuarios": 50
  }
}
```

El componente React `AllyServiceDashboard.jsx` muestra estos datos en el frontend con cards visuales por categoría, indicador de latencia y estado de conexión en tiempo real.

---

## 7. Comunicación asíncrona

**Archivos:** `config/celery.py`, `apps/orders/tasks.py`

Celery con Redis como broker gestiona tareas en background para no bloquear las respuestas HTTP:

| Tarea | Descripción | Retry |
|-------|-------------|-------|
| `notify_order_confirmed` | Notificación al usuario al confirmar orden | Sí (3 intentos) |
| `audit_order_event` | Registro de eventos para auditoría | No |
| `generate_sales_report` | Reporte periódico de ventas | No |

### Verificar worker activo

```bash
# Desde EC2
docker compose logs -f celery_worker

# Disparar tarea manualmente
docker compose exec django_web python manage.py shell
>>> from apps.orders.tasks import generate_sales_report
>>> result = generate_sales_report.delay('2026-05-01', '2026-05-31')
>>> result.get()
```

---

## 8. Internacionalización (i18n)

Soporte bilingüe completo EN/ES sin textos hardcodeados:

- `LocaleMiddleware` activo en el middleware stack de Django
- `LANGUAGE_CODE = 'es-co'` como idioma por defecto
- `LANGUAGES = [('en', 'English'), ('es', 'Español')]`
- `gettext_lazy` usado en todo el código (modelos, vistas, serializers)
- Archivos de traducción en `locale/en/` y `locale/es/`
- URLs web con `i18n_patterns` para soporte por URL

### Comandos i18n

```bash
# Generar archivos de traducción
bash i18n-setup.sh

# Editar traducciones
nano locale/es/LC_MESSAGES/django.po

# Compilar
python manage.py compilemessages

# Probar cambio de idioma
curl -H "Accept-Language: en" http://3.94.94.27/
curl -H "Accept-Language: es" http://3.94.94.27/
```

---

## 9. Correcciones Entrega 1

Ver documento completo: [[CORRECCIONES_E1.md](https://claude.ai/CORRECCIONES_E1.md)](../CORRECCIONES_E1.md)

### Resumen de cambios aplicados

| Área | Corrección |
|------|-----------|
| Builder Pattern | Encadenamiento fluido, validaciones en `build()`, `_reset()` automático |
| Factory Pattern | Registry dinámico, OCP cumplido, método `register()` |
| Interfaz UI | Specs técnicas en ficha de producto, comparación, formularios con validación |
| Seed data | De 4 productos/2 usuarios a 15+ productos, 10 usuarios, 8 órdenes demo |

---

## 10. Guía de uso rápido

### Credenciales de prueba

```
Admin:   admin   / admin123      → http://3.94.94.27/admin/
Usuario: juan123 / password123   → login via API
```

### Despliegue local con Docker Compose

```bash
git clone https://github.com/ArturoM05/CellHub.git
cd CellHub
docker compose build
docker compose up -d
# Acceder en http://localhost/
```

### Conexión SSH a EC2

```bash
ssh -i cellhub-key.pem ubuntu@3.94.94.27

# Verificar servicios
docker ps

# Ver logs
docker compose logs -f django_web

# Actualizar código
git pull && docker compose restart django_web
```

### Comandos de diagnóstico útiles

```bash
# Ver todos los logs en tiempo real
docker compose logs -f

# Revisar log de bootstrap
tail -f /var/log/cellhub-bootstrap.log

# Verificar todos los endpoints clave
curl http://3.94.94.27/health/
curl http://3.94.94.27/api/v1/system/info/
curl http://3.94.94.27/api/v1/products/
curl http://3.94.94.27/api/v1/ally/info/
```

---

**Versión:** 2.0.0
**Fecha:** Mayo 2026
**Repositorio:** https://github.com/ArturoM05/CellHub
**IP de producción:** http://3.94.94.27

# Modulo: Procesamiento de la orden de compra
## Problema: 
El proceso de compra mezclaba validaciones de stock, creación de órdenes y procesamiento de pagos directamente en la vista Django, generando alto acoplamiento y código difícil de mantener.

## Solución Arquitectonica:
### Service Layer: 
Se creó CheckoutService para orquestar el flujo completo de compra, separando la lógica de negocio de la capa de presentación.

### Factory: 
PagoFactory decide dinámicamente qué procesador de pago utilizar según el método seleccionado por el usuario.

### Builder: 
OrdenBuilder permite construir la orden paso a paso, validando stock y calculando el total antes de persistir el objeto.

## Snippet Clave:

### Antes

``` python
#Carrito
def procesar_compra(self, usuario, data):
    orden = {
        "usuario": usuario,
        "productos": data["productos"],
        "direccion": data["direccion"],
        "total": sum(p["precio"] for p in data["productos"])
    }

    if data["metodo_pago"] == "tarjeta":
        print("Pagando con tarjeta:", orden["total"])
    elif data["metodo_pago"] == "paypal":
        print("Pagando con PayPal:", orden["total"])
    else:
        raise Exception("Método de pago no soportado")

    print("Guardando orden en base de datos:", orden)

    return orden
```
### Después

``` python
#services.py
   class CompraService:
    def __init__(self, procesador_pago):
        self.procesador_pago = procesador_pago

    def ejecutar_proceso_compra(self, usuario, producto, cantidad):
        orden = (
            OrdenBuilder()
            .con_usuario(usuario)
            .agregar_producto(producto, cantidad)
            .calcular_total()
            .build()
        )

        self.procesador_pago.pagar(orden.total)

        orden.save()
        return orden
```
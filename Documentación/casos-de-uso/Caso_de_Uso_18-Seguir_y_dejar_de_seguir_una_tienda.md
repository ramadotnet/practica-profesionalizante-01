**Caso de uso:** Seguir y dejar de seguir una tienda

_Actor_: Usuario (actor primario)

_Precondición_: El usuario inició sesión.

_Camino básico_

1. El usuario solicita seguir una tienda (`POST /tiendas/seguir/:idTienda`).
2. El sistema verifica que la tienda exista y esté activa.
3. El sistema registra al usuario como cliente de la tienda con la suscripción activa.
4. El sistema responde con código 200.

_Caminos alternativos_

- 1.a El usuario solicita dejar de seguir la tienda (`DELETE /tiendas/seguir/:idTienda`).
    - 1.a.1 El sistema desactiva la suscripción, conservando al usuario como cliente, y responde con código 200.
- 2.a La tienda no existe o está dada de baja.
    - 2.a.1 El sistema responde con código 404.
- 3.a El usuario ya era cliente de la tienda.
    - 3.a.1 El sistema activa la suscripción del cliente existente.
    - 3.a.2 Continúa en el paso 4.

_Escenario de éxito_

El usuario queda suscripto a la tienda y recibirá sus promociones.

_Escenario alternativo_

El usuario deja de seguir la tienda y no recibe más promociones.

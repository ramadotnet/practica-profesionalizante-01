**Caso de uso:** Registrar una interacción

_Actor_: Usuario (actor primario)  
_Actor secundario_: Servicio de Feed

_Precondición_: El usuario inició sesión.

_Camino básico_

1. El usuario informa que vio el detalle de un producto (`POST /tracking/detalle`).
2. El sistema encola la interacción para su procesamiento y responde con código 202.
3. El sistema entrega la interacción al Servicio de Feed.
4. El Servicio de Feed registra la interacción y suma los puntos correspondientes a la afinidad del usuario con el producto, su categoría y su tienda.

_Caminos alternativos_

- 1.a El usuario informa que visitó la tienda de un producto (`POST /tracking/visita-tienda`) o que agregó un producto al carrito (`POST /tracking/carrito`).
    - 1.a.1 Continúa en el paso 2.
- 4.a El usuario ya había realizado la misma interacción sobre el producto en las últimas 24 horas.
    - 4.a.1 El Servicio de Feed no suma puntos.
- 4.b El producto no figura en el índice del Servicio de Feed.
    - 4.b.1 El Servicio de Feed descarta la interacción.

_Escenario de éxito_

La interacción queda registrada e influye en el feed del usuario (CU-42).

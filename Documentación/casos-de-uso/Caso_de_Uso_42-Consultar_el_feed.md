**Caso de uso:** Consultar el feed

_Actor_: Visitante (actor primario)  
_Actor secundario_: Servicio de Feed

_Precondición_: Ninguna.

_Camino básico_

1. El visitante solicita el feed y, opcionalmente, indica la cantidad de productos y el desplazamiento (`GET /feed`).
2. El sistema solicita al Servicio de Feed la lista ordenada de productos.
3. El Servicio de Feed ordena los productos disponibles por su tendencia y devuelve sus identificadores.
4. El sistema obtiene los datos de esos productos y descarta los que no estén activos o cuya tienda no esté activa.
5. El sistema responde con código 200 y los productos en el orden indicado.

_Caminos alternativos_

- 3.a Quien consulta inició sesión y tiene intereses pero no interacciones registradas.
    - 3.a.1 El Servicio de Feed ordena por tendencia los productos de sus categorías de interés.
    - 3.a.2 Continúa en el paso 4.
- 3.b Quien consulta inició sesión y tiene interacciones registradas.
    - 3.b.1 El Servicio de Feed calcula el puntaje personalizado de cada producto, excluye los que la persona ya compró y los ordena por puntaje.
    - 3.b.2 Continúa en el paso 4.
- 3.c Quien consulta es un Emprendedor.
    - 3.c.1 El Servicio de Feed excluye los productos de su propia tienda.
    - 3.c.2 Continúa en el paso 4.

_Escenario de éxito_

Quien consulta obtiene una página de productos ordenada según su perfil.

_Escenario de fracaso_

El Servicio de Feed no está disponible y el sistema no puede armar el feed.

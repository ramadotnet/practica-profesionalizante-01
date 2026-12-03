**Caso de uso:** Buscar productos

_Actor_: Visitante (actor primario)

_Precondición_: Ninguna.

_Camino básico_

1. El visitante solicita el feed indicando un texto de búsqueda y/o una categoría (`GET /feed` con `busqueda` o `idCat`).
2. El sistema busca los productos activos de tiendas activas cuyo nombre contiene el texto y que pertenecen a la categoría indicada.
3. El sistema responde con código 200 y los productos encontrados, ordenados por nombre, hasta la cantidad solicitada.

_Caminos alternativos_

- 2.a Ningún producto coincide con la búsqueda.
    - 2.a.1 El sistema responde con código 200 y una lista vacía.

_Escenario de éxito_

El visitante obtiene los productos que se ajustan a su búsqueda.

**Caso de uso:** Eliminar un cupón

_Actor_: Emprendedor (actor primario)

_Precondición_: El emprendedor inició sesión.

_Camino básico_

1. El emprendedor solicita eliminar un cupón (`DELETE /cupones/:idCuponDesc`).
2. El sistema verifica que el cupón exista y pertenezca a la tienda del emprendedor.
3. El sistema elimina el cupón y su asociación con productos.
4. El sistema responde con código 200.

_Caminos alternativos_

- 2.a El cupón no existe o pertenece a otra tienda.
    - 2.a.1 El sistema responde con código 404.

_Escenario de éxito_

El cupón deja de existir. Las ventas que lo utilizaron se conservan sin la referencia al cupón.

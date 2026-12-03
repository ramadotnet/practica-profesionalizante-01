**Caso de uso:** Modificar un producto

_Actor_: Emprendedor (actor primario)  
_Actor secundario_: AWS S3

_Precondición_: El emprendedor inició sesión.

_Camino básico_

1. El emprendedor envía los datos que desea cambiar de un producto (`PUT /productos/fisicos/:idProducto` o `PUT /productos/digitales/:idProducto`).
2. El sistema verifica que el producto exista, pertenezca a la tienda del emprendedor y sea del tipo indicado.
3. El sistema actualiza los datos del producto y, si fue enviada, su característica.
4. El sistema responde con código 200.

_Caminos alternativos_

- 2.a El producto no existe, pertenece a otra tienda o es de otro tipo.
    - 2.a.1 El sistema responde con código 404.
- 3.a El producto es digital y se envió un nuevo archivo.
    - 3.a.1 El sistema reemplaza en AWS S3 el archivo anterior por el nuevo.
    - 3.a.2 Continúa en el paso 3.

_Escenario de éxito_

Los datos del producto quedan actualizados.

_Escenario de fracaso_

El emprendedor intenta modificar un producto que no le pertenece.

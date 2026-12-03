**Caso de uso:** Publicar un producto

_Actor_: Emprendedor (actor primario)  
_Actores secundarios_: AWS S3, Servicio de Feed

_Precondición_: El emprendedor inició sesión.

_Camino básico_

1. El emprendedor envía la categoría, el nombre, la descripción, el precio, una característica con su valor, el stock y la imagen del producto (`POST /productos/fisicos`).
2. El sistema verifica que se haya enviado una imagen.
3. El sistema almacena la imagen en AWS S3.
4. El sistema registra el producto de tipo `FISICO` en la tienda del emprendedor, con su stock.
5. El sistema registra la característica: la incorpora a la categoría si no existía y guarda su valor para el producto.
6. El sistema informa el nuevo producto al Servicio de Feed.
7. El sistema responde con código 201, el identificador del producto y la dirección de su imagen.

_Caminos alternativos_

- 1.a El producto es digital.
    - 1.a.1 El emprendedor envía, en lugar del stock, el archivo del producto y la indicación de si utiliza licencia (`POST /productos/digitales`).
    - 1.a.2 El sistema verifica que se hayan enviado la imagen y el archivo, y los almacena en AWS S3; el archivo, en forma privada.
    - 1.a.3 El sistema registra el producto de tipo `DIGITAL` con su archivo.
    - 1.a.4 Continúa en el paso 5.
- 2.a No se envió la imagen, el archivo enviado como imagen no es una imagen o, en un producto digital, no se envió el archivo.
    - 2.a.1 El sistema responde con código 400 e indica qué falta.
    - 2.a.2 Vuelve al paso 1.

_Escenario de éxito_

El producto queda publicado en la tienda y disponible para el feed.

_Escenario de fracaso_

El emprendedor no completa los datos obligatorios y desiste de la publicación.

**Caso de uso:** Obtener una sugerencia con IA

_Actor_: Emprendedor (actor primario)  
_Actores secundarios_: AWS S3, Servicio de Feed, API de Claude

_Precondición_: El emprendedor inició sesión.

_Camino básico_

1. El emprendedor envía el nombre tentativo del producto, su categoría y una foto (`POST /productos/enhance`).
2. El sistema verifica el formato y el tamaño de la foto.
3. El sistema obtiene la categoría con sus características existentes y almacena la foto en AWS S3.
4. El sistema solicita la sugerencia al Servicio de Feed, que la obtiene de la API de Claude.
5. El sistema responde con código 200 y el nombre, la descripción y una característica con su valor sugeridos, sin guardarlos.

_Caminos alternativos_

- 1.a El emprendedor no envía una foto e indica un producto ya publicado.
    - 1.a.1 El sistema verifica que el producto pertenezca a su tienda y utiliza la imagen ya registrada.
    - 1.a.2 Continúa en el paso 3.
- 2.a La foto no es PNG, JPG o WEBP, supera los 5 MB, o no se envió foto ni producto.
    - 2.a.1 El sistema responde con código 400.
    - 2.a.2 Vuelve al paso 1.
- 3.a La categoría no existe o el producto indicado no pertenece a la tienda.
    - 3.a.1 El sistema responde con código 404.
- 4.a El Servicio de Feed o la API de Claude no pueden generar la sugerencia.
    - 4.a.1 El sistema responde con código 502 e indica el motivo.

_Escenario de éxito_

El emprendedor obtiene una sugerencia que puede utilizar al publicar o modificar el producto (CU-20, CU-21).

_Escenario de fracaso_

La sugerencia no puede generarse y el emprendedor completa los datos manualmente.

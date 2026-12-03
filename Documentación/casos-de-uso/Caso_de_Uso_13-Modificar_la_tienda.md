**Caso de uso:** Modificar la tienda

_Actor_: Emprendedor (actor primario)  
_Actor secundario_: AWS S3

_Precondición_: El emprendedor inició sesión.

_Camino básico_

1. El emprendedor envía el nuevo nombre y/o el nuevo logo de su tienda (`PUT /tiendas`).
2. El sistema almacena el logo en AWS S3, si fue enviado.
3. El sistema actualiza los datos de la tienda y responde con código 200.

_Caminos alternativos_

- 1.a El archivo enviado como logo no es una imagen.
    - 1.a.1 El sistema responde con código 400.
    - 1.a.2 Vuelve al paso 1.

_Escenario de éxito_

Los datos de la tienda quedan actualizados.

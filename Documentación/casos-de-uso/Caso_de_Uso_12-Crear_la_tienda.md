**Caso de uso:** Crear la tienda

_Actor_: Usuario (actor primario)  
_Actor secundario_: AWS S3

_Precondiciones_:

- El usuario inició sesión.
- El rol del usuario es Usuario.

_Camino básico_

1. El usuario envía el nombre de la tienda y, opcionalmente, su CUIT y el logo (`POST /tiendas`).
2. El sistema verifica que el usuario no tenga una tienda.
3. El sistema registra al usuario como emprendedor y crea la tienda.
4. El sistema almacena el logo en AWS S3 y registra su dirección en la tienda.
5. El sistema responde con código 201 y un nuevo token de sesión con rol Emprendedor.

_Caminos alternativos_

- 1.a El archivo enviado como logo no es una imagen.
    - 1.a.1 El sistema responde con código 400.
    - 1.a.2 Vuelve al paso 1.
- 2.a El usuario ya tiene una tienda.
    - 2.a.1 El sistema responde con código 409 e indica que ya tiene una tienda.
- 4.a El usuario no envió logo.
    - 4.a.1 Continúa en el paso 5.

_Escenario de éxito_

La tienda queda creada y activa, y el usuario pasa a actuar como Emprendedor.

_Escenario de fracaso_

El usuario ya tenía una tienda; si está dada de baja puede reactivarla (CU-15).

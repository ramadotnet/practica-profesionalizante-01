**Caso de uso:** Reactivar la tienda

_Actor_: Usuario (actor primario)  
_Actor secundario_: Servicio de Feed

_Precondiciones_:

- El usuario inició sesión.
- El usuario tiene una tienda dada de baja.

_Camino básico_

1. El usuario solicita la reactivación de su tienda (`PATCH /tiendas`).
2. El sistema busca la tienda del usuario y la marca como activa.
3. El sistema informa al Servicio de Feed la disponibilidad de los productos activos de la tienda.
4. El sistema responde con código 200 y un nuevo token de sesión con rol Emprendedor.

_Caminos alternativos_

- 2.a El usuario no tiene ninguna tienda.
    - 2.a.1 El sistema responde con código 404.

_Escenario de éxito_

La tienda queda activa y el usuario pasa a actuar como Emprendedor.

_Escenario de fracaso_

El usuario nunca creó una tienda; debe crearla (CU-12).

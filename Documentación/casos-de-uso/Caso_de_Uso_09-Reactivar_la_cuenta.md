**Caso de uso:** Reactivar la cuenta

_Actor_: Usuario (actor primario)  
_Actor secundario_: Servicio de Feed

_Precondiciones_:

- La cuenta del usuario está dada de baja.
- El usuario posee un token de sesión vigente.

_Camino básico_

1. El usuario solicita la reactivación de su cuenta (`PATCH /usuarios/reactivar`).
2. El sistema marca la cuenta como activa.
3. El sistema determina el rol y responde con código 200 y un nuevo token de sesión.

_Caminos alternativos_

- 2.a El usuario posee una tienda.
    - 2.a.1 El sistema marca la tienda como activa e informa al Servicio de Feed la disponibilidad de sus productos.
    - 2.a.2 Continúa en el paso 3.

_Escenario de éxito_

La cuenta y, si la tenía, la tienda quedan activas, y el usuario obtiene una nueva sesión.

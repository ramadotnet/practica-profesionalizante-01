**Caso de uso:** Dar de baja la cuenta

_Actor_: Usuario (actor primario)  
_Actor secundario_: Servicio de Feed

_Precondición_: El usuario inició sesión.

_Camino básico_

1. El usuario solicita la baja de su cuenta (`DELETE /usuarios`).
2. El sistema marca la cuenta como inactiva.
3. El sistema responde con código 200.

_Caminos alternativos_

- 2.a El usuario posee una tienda.
    - 2.a.1 El sistema marca la tienda como inactiva e informa al Servicio de Feed que sus productos dejan de estar disponibles.
    - 2.a.2 Continúa en el paso 3.

_Escenario de éxito_

La cuenta y, si la tenía, la tienda quedan inactivas. El usuario solo puede reactivar su cuenta.

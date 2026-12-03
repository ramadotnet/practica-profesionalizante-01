**Caso de uso:** Modificar los datos de la cuenta

_Actor_: Usuario (actor primario)  
_Actor secundario_: Servicio de Feed

_Precondición_: El usuario inició sesión.

_Camino básico_

1. El usuario envía los datos que desea cambiar: nombre, apellido, teléfono, dirección y/o categorías de interés (`PUT /usuarios`).
2. El sistema actualiza los intereses, si fueron enviados, e informa los cambios al Servicio de Feed.
3. El sistema actualiza la ubicación, si fue enviada, y los datos personales.
4. El sistema responde con código 200.

_Caminos alternativos_

- 3.a La ubicación del usuario es compartida con otra persona.
    - 3.a.1 El sistema crea una ubicación nueva con los cambios y la asigna al usuario, sin alterar la compartida.
    - 3.a.2 Continúa en el paso 4.

_Escenario de éxito_

Los datos de la cuenta quedan actualizados.

_Escenario de fracaso_

El usuario envía datos inválidos y desiste de la modificación.

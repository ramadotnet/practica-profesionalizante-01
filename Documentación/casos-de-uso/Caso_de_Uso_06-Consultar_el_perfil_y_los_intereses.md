**Caso de uso:** Consultar el perfil y los intereses

_Actor_: Usuario (actor primario)

_Precondición_: El usuario inició sesión.

_Camino básico_

1. El usuario solicita su perfil (`GET /usuarios/perfil`).
2. El sistema responde con código 200 y los datos personales y la ubicación del usuario.
3. El usuario solicita sus categorías de interés (`GET /usuarios`).
4. El sistema responde con código 200 y la lista de categorías.

_Escenario de éxito_

El usuario obtiene sus datos y sus intereses.

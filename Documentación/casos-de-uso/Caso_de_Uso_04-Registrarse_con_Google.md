**Caso de uso:** Registrarse con Google

_Actor_: Visitante (actor primario)  
_Actores secundarios_: Google, Google Maps, Servicio de Feed

_Precondición_: El visitante obtuvo de Google un token de identidad y no tiene una cuenta registrada con ese email.

_Camino básico_

1. El visitante envía el token de identidad de Google junto con su teléfono, dirección y categorías de interés (`POST /usuarios/auth/google/registro`).
2. El sistema solicita a Google la verificación del token y obtiene email, nombre y apellido.
3. El sistema solicita a Google Maps la validación de la dirección.
4. El sistema registra la ubicación, la persona con tipo de autenticación `GOOGLE` y sus intereses, e informa los intereses al Servicio de Feed.
5. El sistema responde con código 201 y un token de sesión con rol Usuario.

_Caminos alternativos_

- 2.a Google informa que el token es inválido o está vencido.
    - 2.a.1 El sistema responde con código 401.
- 3.a Google Maps no puede determinar la dirección.
    - 3.a.1 El sistema responde con código 400 e indica que la dirección no es válida.
    - 3.a.2 Vuelve al paso 1.
- 4.a El email ya pertenece a otra cuenta.
    - 4.a.1 El sistema rechaza el registro e informa que el email ya está registrado.

_Escenario de éxito_

La cuenta queda registrada y el visitante obtiene una sesión como Usuario.

_Escenario de fracaso_

El visitante no logra ingresar una dirección válida o desiste del registro.

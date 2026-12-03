**Caso de uso:** Registrarse con email y contraseña

_Actor_: Visitante (actor primario)  
_Actores secundarios_: Google Maps, Servicio de Feed

_Precondición_: El visitante no tiene una cuenta registrada con ese email.

_Camino básico_

1. El visitante envía su email, contraseña, nombre, apellido, teléfono, dirección y categorías de interés (`POST /usuarios`).
2. El sistema solicita a Google Maps la validación de la dirección.
3. Google Maps devuelve la dirección normalizada.
4. El sistema verifica que el email no esté registrado, cifra la contraseña y registra la ubicación, la persona con tipo de autenticación `MANUAL` y sus intereses.
5. El sistema informa los intereses al Servicio de Feed y responde con código 201.

_Caminos alternativos_

- 3.a Google Maps no puede determinar calle, número, ciudad, provincia y país.
    - 3.a.1 El sistema responde con código 400 e indica que la dirección no es válida.
    - 3.a.2 Vuelve al paso 1.
- 4.a El email ya pertenece a otra cuenta.
    - 4.a.1 El sistema responde con código 409 e indica que el email ya está registrado.
    - 4.a.2 Vuelve al paso 1.

_Escenario de éxito_

La cuenta queda registrada y activa. El visitante puede iniciar sesión (CU-02).

_Escenario de fracaso_

El visitante no logra ingresar una dirección válida o desiste del registro.

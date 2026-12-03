**Caso de uso:** Iniciar sesión con Google

_Actor_: Visitante (actor primario)  
_Actor secundario_: Google

_Precondición_: El visitante obtuvo de Google un token de identidad.

_Camino básico_

1. El visitante envía el token de identidad de Google (`POST /usuarios/auth/google`).
2. El sistema solicita a Google la verificación del token.
3. Google confirma el token y devuelve email, nombre y apellido.
4. El sistema busca una cuenta con ese email y determina su rol.
5. El sistema responde con código 200, indica que no es necesario registrarse y entrega un token de sesión.

_Caminos alternativos_

- 3.a Google informa que el token es inválido o está vencido.
    - 3.a.1 El sistema responde con código 401.
- 4.a No existe una cuenta con ese email.
    - 4.a.1 El sistema responde con código 200 e indica que es necesario completar el registro.
    - 4.a.2 Continúa en CU-04.
- 4.b La cuenta existente es de tipo `MANUAL`.
    - 4.b.1 El sistema responde con código 409 e indica que debe iniciarse sesión con la contraseña.

_Escenario de éxito_

El visitante obtiene una sesión y pasa a actuar como Usuario o Emprendedor.

_Escenario alternativo_

El visitante no tenía cuenta y es derivado al registro con Google.

_Escenario de fracaso_

El email corresponde a una cuenta con contraseña y el visitante no puede ingresar con Google.

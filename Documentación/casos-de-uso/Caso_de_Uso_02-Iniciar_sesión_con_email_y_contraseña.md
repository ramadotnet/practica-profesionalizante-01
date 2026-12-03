**Caso de uso:** Iniciar sesión con email y contraseña

_Actor_: Visitante (actor primario)

_Precondición_: El visitante tiene una cuenta registrada de tipo `MANUAL`.

_Camino básico_

1. El visitante envía su email y contraseña en el encabezado de autenticación básica (`POST /usuarios/login`).
2. El sistema busca la cuenta y compara la contraseña con la almacenada.
3. El sistema determina el rol: Emprendedor si la persona tiene una tienda activa, Usuario en caso contrario.
4. El sistema responde con código 200 y un token de sesión con vigencia de una hora.

_Caminos alternativos_

- 1.a La petición no incluye las credenciales.
    - 1.a.1 El sistema responde con código 401 e indica que se requieren email y contraseña.
    - 1.a.2 Vuelve al paso 1.
- 2.a El email no existe, la cuenta no tiene contraseña o la contraseña no coincide.
    - 2.a.1 El sistema responde con código 401 e indica que las credenciales son inválidas.
    - 2.a.2 Vuelve al paso 1.

_Escenario de éxito_

El visitante obtiene una sesión y pasa a actuar como Usuario o Emprendedor.

_Escenario de fracaso_

El visitante no recuerda su contraseña (puede recuperarla con CU-05) o no está registrado.

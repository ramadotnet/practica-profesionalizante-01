**Caso de uso:** Recuperar la contraseña

_Actor_: Visitante (actor primario)  
_Actor secundario_: Resend

_Precondición_: El visitante tiene una cuenta registrada.

_Camino básico_

1. El visitante envía su email para solicitar el código de recuperación (`POST /emails/password`).
2. El sistema genera un código de 6 dígitos y solicita a Resend su envío al email indicado.
3. El sistema responde con código 200.
4. El visitante envía su email, el código recibido y la nueva contraseña (`PUT /usuarios/password`).
5. El sistema verifica el código, cifra la nueva contraseña y la registra.
6. El sistema responde con código 200.

_Caminos alternativos_

- 2.a El email no corresponde a ninguna cuenta.
    - 2.a.1 El sistema no envía ningún correo y responde con código 200, sin revelar que el email no está registrado.
- 5.a El código es incorrecto o corresponde a un intervalo ya vencido.
    - 5.a.1 El sistema responde con código 400 e indica que el código es incorrecto o expiró.
    - 5.a.2 Vuelve al paso 1.

_Escenario de éxito_

La contraseña queda modificada y el visitante puede iniciar sesión con ella.

_Escenario de fracaso_

El visitante no tiene acceso al correo asociado a su cuenta.

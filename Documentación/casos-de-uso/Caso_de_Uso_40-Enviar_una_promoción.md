**Caso de uso:** Enviar una promoción

_Actor_: Emprendedor (actor primario)  
_Actor secundario_: Resend

_Precondición_: El emprendedor inició sesión.

_Camino básico_

1. El emprendedor envía el asunto y el contenido de la promoción (`POST /emails/promocion`).
2. El sistema obtiene los clientes de la tienda con suscripción activa y cuenta activa.
3. El sistema arma el correo y solicita a Resend su envío a cada uno de esos clientes.
4. El sistema responde con código 200.

_Caminos alternativos_

- 2.a La tienda no tiene clientes suscriptos.
    - 2.a.1 El sistema no envía ningún correo y responde con código 409.

_Escenario de éxito_

Los clientes suscriptos reciben la promoción.

_Escenario de fracaso_

La tienda no tiene a quién enviar la promoción.

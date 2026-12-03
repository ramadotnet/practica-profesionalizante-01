**Caso de uso:** Validar una licencia

_Actor_: Aplicación del producto digital (actor primario)

_Precondición_: El comprador recibió una clave de licencia por la compra del producto.

_Camino básico_

1. La aplicación envía la clave de licencia, el email del comprador y el identificador del producto (`POST /licencias/validar`).
2. El sistema busca una licencia de ese producto con esa clave, vendida a la persona con ese email.
3. El sistema verifica que la venta esté `CERRADA`.
4. El sistema marca la licencia como utilizada.
5. El sistema responde con código 200 y el identificador del producto.

_Caminos alternativos_

- 2.a No existe una licencia con esos datos.
    - 2.a.1 El sistema responde con código 404.
- 3.a La venta no está `CERRADA`.
    - 3.a.1 El sistema responde con código 409 e indica que la compra no está pagada.
- 4.a La licencia ya fue utilizada.
    - 4.a.1 El sistema responde con código 409 e indica que ya fue utilizada.

_Escenario de éxito_

La licencia es válida y queda registrada como utilizada.

_Escenario de fracaso_

La clave no corresponde al comprador o al producto, o ya fue utilizada.

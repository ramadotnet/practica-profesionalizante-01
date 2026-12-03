**Caso de uso:** Descargar un producto digital

_Actor_: Usuario (actor primario)  
_Actor secundario_: AWS S3

_Precondiciones_:

- El usuario inició sesión.
- El usuario compró un producto digital.

_Camino básico_

1. El usuario solicita la descarga indicando la venta y el producto (`GET /productos/descargar/:idVenta/:idProducto`).
2. El sistema verifica que la venta incluya ese producto digital, que el usuario sea el comprador y que la venta esté `CERRADA`.
3. El sistema solicita a AWS S3 un enlace de descarga con vigencia de una hora.
4. El sistema responde con código 200 y el enlace.

_Caminos alternativos_

- 2.a El usuario no es el comprador, el producto no forma parte de la venta o la venta no está `CERRADA`.
    - 2.a.1 El sistema responde con código 403.

_Escenario de éxito_

El usuario obtiene un enlace temporal para descargar el archivo.

_Escenario de fracaso_

La compra aún no fue pagada o no pertenece al usuario.

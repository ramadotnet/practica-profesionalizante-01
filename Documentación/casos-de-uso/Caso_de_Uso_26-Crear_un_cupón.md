**Caso de uso:** Crear un cupón

_Actor_: Emprendedor (actor primario)

_Precondición_: El emprendedor inició sesión.

_Camino básico_

1. El emprendedor envía el código, el tipo de descuento, el valor, la indicación de que aplica a toda la tienda y, opcionalmente, la fecha de expiración y la cantidad máxima de usos (`POST /cupones`).
2. El sistema verifica que la tienda no tenga otro cupón con el mismo código.
3. El sistema registra el cupón sin usos realizados.
4. El sistema responde con código 201 y el identificador del cupón.

_Caminos alternativos_

- 1.a El cupón aplica solo a determinados productos.
    - 1.a.1 El emprendedor envía, además, la lista de productos alcanzados.
    - 1.a.2 El sistema verifica que todos los productos pertenezcan a su tienda y, al registrar el cupón, lo asocia a esos productos.
    - 1.a.3 Continúa en el paso 4.
- 1.b Algún producto de la lista no existe o pertenece a otra tienda.
    - 1.b.1 El sistema responde con código 400.
    - 1.b.2 Vuelve al paso 1.
- 2.a La tienda ya tiene un cupón con ese código.
    - 2.a.1 El sistema responde con código 409.
    - 2.a.2 Vuelve al paso 1.

_Escenario de éxito_

El cupón queda disponible para ser aplicado en las compras de la tienda.

_Escenario de fracaso_

El emprendedor desiste de crear el cupón.

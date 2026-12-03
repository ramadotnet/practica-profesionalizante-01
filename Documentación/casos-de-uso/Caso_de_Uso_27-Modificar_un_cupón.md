**Caso de uso:** Modificar un cupón

_Actor_: Emprendedor (actor primario)

_Precondición_: El emprendedor inició sesión.

_Camino básico_

1. El emprendedor envía los datos que desea cambiar de un cupón (`PUT /cupones/:idCuponDesc`).
2. El sistema verifica que el cupón exista y pertenezca a la tienda del emprendedor.
3. El sistema verifica que el nuevo código no coincida con el de otro cupón de la tienda y que los productos indicados pertenezcan a la tienda.
4. El sistema actualiza el cupón y, si cambió su alcance, los productos a los que aplica.
5. El sistema responde con código 200.

_Caminos alternativos_

- 2.a El cupón no existe o pertenece a otra tienda.
    - 2.a.1 El sistema responde con código 404.
- 3.a El nuevo código ya está en uso en la tienda.
    - 3.a.1 El sistema responde con código 409.
    - 3.a.2 Vuelve al paso 1.
- 3.b Algún producto indicado no existe o pertenece a otra tienda.
    - 3.b.1 El sistema responde con código 400.
    - 3.b.2 Vuelve al paso 1.

_Escenario de éxito_

El cupón queda actualizado.

_Escenario de fracaso_

El emprendedor desiste de la modificación.

# Reglas de negocio

### De hecho

- **RN-05.** Toda cuenta tiene un tipo de autenticación: `MANUAL` (email y contraseña) o `GOOGLE`.
- **RN-15.** Las bajas de cuentas, tiendas y productos son lógicas: el registro se conserva y se marca como inactivo.
- **RN-18.** Existe un único registro de cliente por cada par persona–tienda.
- **RN-21.** Todo producto pertenece a una tienda y es de tipo `FISICO` o `DIGITAL`.
- **RN-27.** Un producto tiene un único valor por característica; si se informa nuevamente, el valor se reemplaza.
- **RN-31.** La sugerencia generada con IA no se guarda: el emprendedor decide si la utiliza al publicar o modificar el producto.
- **RN-33.** Todo cupón es de tipo `MONTOFIJO` o `PORCENTAJE` y su valor es mayor que cero.
- **RN-36.** Un cupón aplica a toda la tienda o a una lista de al menos un producto, sin repetir, todos pertenecientes a la tienda que lo emite.
- **RN-42.** Toda venta corresponde a una única tienda y a un único cliente, y se encuentra en uno de los estados `ABIERTA`, `CERRADA` o `CANCELADA`. Nace en estado `ABIERTA`.
- **RN-53.** El monto que se cobra es el precio final registrado en la venta; no se considera ningún importe enviado por el cliente.
- **RN-54.** Cada cobro se realiza con la cuenta de Mercado Pago del emprendedor dueño de la tienda.
- **RN-58.** Cada pago se identifica por su número de transacción; las notificaciones sucesivas de una misma transacción actualizan el mismo pago.
- **RN-70.** Cuando no se indica un período, las estadísticas abarcan los últimos 30 días.
- **RN-73.** Las órdenes recientes son las últimas cinco ventas de la tienda, cualquiera sea su estado y sin limitarse al período.
- **RN-83.** La búsqueda devuelve los resultados ordenados por nombre, 20 por defecto y 100 como máximo por consulta.

### Restricciones

- **RN-01.** No puede registrarse una cuenta con un email que ya pertenece a otra persona.
- **RN-02.** La contraseña debe tener entre 6 y 72 caracteres.
- **RN-03.** Cada persona debe indicar entre 1 y 4 categorías de interés, sin repetir.
- **RN-04.** No se acepta una dirección en la que no puedan determinarse calle, número, ciudad, provincia y país.
- **RN-06.** Una cuenta de tipo `MANUAL` no puede iniciar sesión con Google.
- **RN-08.** La sesión caduca una hora después de iniciada.
- **RN-09.** Una cuenta dada de baja no puede realizar ninguna operación, excepto su reactivación.
- **RN-11.** El código de recuperación de contraseña tiene 6 dígitos y solo es válido dentro del intervalo de 5 minutos en que fue generado.
- **RN-13.** Una persona no puede tener más de una tienda.
- **RN-19.** Solo puede seguirse una tienda activa.
- **RN-22.** El tipo de un producto no puede cambiarse una vez publicado.
- **RN-23.** No puede publicarse un producto sin imagen; un producto digital, además, no puede publicarse sin su archivo.
- **RN-24.** El nombre del producto admite hasta 60 caracteres y la descripción hasta 255; el precio no puede ser negativo y el stock debe ser un entero no negativo.
- **RN-25.** Al publicar un producto deben indicarse su categoría y una característica con su valor.
- **RN-28.** Un emprendedor solo puede modificar, dar de baja o reactivar productos de su propia tienda.
- **RN-29.** Solo se muestran públicamente los productos activos de tiendas activas.
- **RN-30.** La imagen utilizada para la sugerencia con IA debe ser PNG, JPG o WEBP y no superar los 5 MB.
- **RN-32.** Una tienda no puede tener dos cupones con el mismo código. La comparación no distingue mayúsculas de minúsculas.
- **RN-34.** El valor de un cupón porcentual no puede superar 100.
- **RN-35.** La fecha de expiración de un cupón no puede ser anterior a la fecha actual.
- **RN-38.** No puede aplicarse a una compra un cupón que no pertenezca a la tienda, que esté vencido, que haya alcanzado su cantidad máxima de usos o que no aplique a ninguno de los productos comprados.
- **RN-43.** No puede crearse una venta en una tienda inexistente o inactiva, ni con productos inactivos o que no pertenezcan a esa tienda.
- **RN-44.** Una venta debe tener al menos un ítem, no puede repetir un producto y la cantidad de cada ítem debe ser un entero positivo.
- **RN-45.** Los productos digitales se compran de a una unidad por venta.
- **RN-46.** No puede comprarse de un producto físico una cantidad superior a su stock.
- **RN-50.** Una venta solo puede ser consultada por su comprador o por la tienda que la realizó.
- **RN-51.** Solo puede pagarse una venta en estado `ABIERTA`, y solo puede hacerlo su comprador.
- **RN-52.** No puede cobrarse con tarjeta si la tienda no vinculó su cuenta de Mercado Pago, ni por QR si no vinculó el cobro por QR y su caja.
- **RN-56.** No se almacena ningún dato de tarjeta; del pago solo se registran el identificador de transacción, el estado, el tipo de medio de pago y el monto.
- **RN-57.** Solo se procesan las notificaciones de pago cuya firma es válida.
- **RN-64.** Un producto digital solo puede ser descargado por quien lo compró y únicamente si la venta está `CERRADA`.
- **RN-65.** El enlace de descarga de un producto digital caduca una hora después de generado.
- **RN-66.** Una licencia solo es válida si la clave, el producto y el email del comprador coinciden y la venta está `CERRADA`.
- **RN-67.** Una licencia puede utilizarse una única vez.
- **RN-68.** Las promociones se envían únicamente a los clientes de la tienda con suscripción activa y cuenta activa. Si no hay ninguno, la promoción no se envía.
- **RN-69.** Un emprendedor solo puede consultar las estadísticas de su propia tienda.
- **RN-75.** Con excepción de la compra, una misma interacción de una persona sobre un producto se contabiliza una sola vez dentro de un período de 24 horas.
- **RN-79.** En el feed por tendencia no se incluyen más de 5 productos de una misma categoría.
- **RN-80.** El feed no presenta más de 3 productos de una misma tienda antes de haber dado lugar a las demás tiendas con productos candidatos.
- **RN-81.** El feed personalizado no incluye los productos que la persona ya compró.
- **RN-82.** El feed de un emprendedor no incluye los productos de su propia tienda.

### Acciones disparadoras

- **RN-10.** Cuando una persona da de baja su cuenta, su tienda se da de baja; cuando la reactiva, su tienda se reactiva.
- **RN-12.** Cuando una persona modifica una dirección que comparte con otra persona, se le asigna una ubicación nueva en lugar de alterar la compartida.
- **RN-14.** Cuando una persona crea o reactiva su tienda se le otorga una sesión con rol Emprendedor; cuando la da de baja, una sesión con rol Usuario.
- **RN-16.** Cuando una tienda se da de baja, todos sus productos se retiran del feed; cuando se reactiva, se reincorporan los que estén activos.
- **RN-20.** Cuando una persona deja de seguir una tienda, se desactiva su suscripción pero conserva su condición de cliente.
- **RN-26.** Cuando la característica indicada no existe en la categoría del producto, se la incorpora a esa categoría. La comparación del nombre no distingue mayúsculas de minúsculas.
- **RN-40.** Cuando se cierra una venta que utilizó un cupón, la cantidad de usos del cupón se incrementa en uno.
- **RN-41.** Cuando se elimina un cupón, las ventas que lo utilizaron se conservan sin la referencia al cupón.
- **RN-49.** Cuando el precio final de una venta es cero, la venta se cierra en el momento, sin intervención de Mercado Pago.
- **RN-60.** Cuando el pago de una venta es aprobado, la venta pasa a `CERRADA`, se le asocia el pago, se descuenta del stock la cantidad vendida de cada producto físico, se envía la confirmación al comprador y se registra una interacción de compra por cada producto. Una venta ya cerrada no vuelve a procesarse.
- **RN-61.** Cuando a las credenciales de Mercado Pago del emprendedor les quedan menos de 24 horas de vigencia, se renuevan antes de utilizarlas.
- **RN-62.** Cuando un emprendedor vincula el cobro por QR, se crean en Mercado Pago una sucursal y una caja con la dirección del local.
- **RN-63.** Cuando se vende un producto digital que utiliza licencia, se genera una clave única para esa venta.

### Cálculos

- **RN-39.** Total aplicable = suma de (precio × cantidad) de los productos de la compra alcanzados por el cupón. Si el cupón es porcentual, descuento = total aplicable × valor / 100. Si es de monto fijo, descuento = valor, sin superar el total aplicable. El descuento se redondea a dos decimales.
- **RN-47.** Subtotal del ítem = precio del producto al momento de crear la venta × cantidad. Ese precio queda registrado como precio unitario del ítem y no se altera por cambios posteriores del producto.
- **RN-48.** Precio final de la venta = suma de los subtotales − descuento, redondeado a dos decimales.
- **RN-55.** Comisión de la plataforma = monto de la venta × porcentaje de comisión / 100, con dos decimales.
- **RN-71.** Ingresos totales = suma del precio final de las ventas `CERRADAS` del período. Cantidad de órdenes = cantidad de esas ventas. Clientes nuevos = clientes de la tienda dados de alta en el período.
- **RN-72.** Los ingresos por día, las ventas por día de la semana, las ventas por categoría y los productos más vendidos se calculan sobre las ventas `CERRADAS` del período. Se informan los cuatro productos con más unidades vendidas.
- **RN-74.** Cada interacción suma puntos a la afinidad de la persona con el producto, su categoría y su tienda, según la tabla de puntos por tipo de interacción.
- **RN-76.** Tendencia de un producto = suma de los puntos de todas las interacciones recibidas en los últimos 7 días.
- **RN-78.** Puntaje personalizado = 0,5 × afinidad con la categoría + 0,2 × afinidad con la tienda + 0,3 × tendencia, donde cada término se divide por el valor máximo de ese término entre los productos candidatos.

Puntos por tipo de interacción:

| Interacción | Producto | Categoría | Tienda |
|---|---|---|---|
| Vista de detalle | 2 | 2 | 1 |
| Visita a la tienda | 0 | 1 | 3 |
| Agregado al carrito | 5 | 5 | 3 |
| Compra | 9 | 9 | 9 |

### Inferencias

- **RN-07.** Si la persona posee una tienda activa, su rol es Emprendedor; en caso contrario, su rol es Usuario.
- **RN-17.** Una persona es cliente de una tienda desde que le compra por primera vez o comienza a seguirla.
- **RN-37.** Un cupón está vencido cuando tiene fecha de expiración y esta es anterior a la fecha actual.
- **RN-59.** Un pago se considera aprobado cuando Mercado Pago informa la orden en estado `processed`.
- **RN-77.** Si quien consulta no está identificado, el feed se ordena por tendencia. Si está identificado y tiene intereses pero no interacciones, se ordena por tendencia dentro de sus categorías de interés. Si tiene interacciones registradas, se ordena por puntaje personalizado.

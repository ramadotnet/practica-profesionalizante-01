# Reglas de negocio

### De hecho

- Toda cuenta tiene un tipo de autenticación: `MANUAL` (email y contraseña) o `GOOGLE`.
- Las bajas de cuentas, tiendas y productos son lógicas: el registro se conserva y se marca como inactivo.
- Existe un único registro de cliente por cada par persona–tienda.
- Todo producto pertenece a una tienda y es de tipo `FISICO` o `DIGITAL`.
- Un producto tiene un único valor por característica; si se informa nuevamente, el valor se reemplaza.
- La sugerencia generada con IA no se guarda: el emprendedor decide si la utiliza al publicar o modificar el producto.
- Todo cupón es de tipo `MONTOFIJO` o `PORCENTAJE` y su valor es mayor que cero.
- Un cupón aplica a toda la tienda o a una lista de al menos un producto, sin repetir, todos pertenecientes a la tienda que lo emite.
- Toda venta corresponde a una única tienda y a un único cliente, y se encuentra en uno de los estados `ABIERTA`, `CERRADA` o `CANCELADA`. Nace en estado `ABIERTA`.
- El monto que se cobra es el precio final registrado en la venta; no se considera ningún importe enviado por el cliente.
- Cada cobro se realiza con la cuenta de Mercado Pago del emprendedor dueño de la tienda.
- Cada pago se identifica por su número de transacción; las notificaciones sucesivas de una misma transacción actualizan el mismo pago.
- Cuando no se indica un período, las estadísticas abarcan los últimos 30 días.
- Las órdenes recientes son las últimas cinco ventas de la tienda, cualquiera sea su estado y sin limitarse al período.
- La búsqueda devuelve los resultados ordenados por nombre, 20 por defecto y 100 como máximo por consulta.

### Restricciones

- No puede registrarse una cuenta con un email que ya pertenece a otra persona.
- La contraseña debe tener entre 6 y 72 caracteres.
- Cada persona debe indicar entre 1 y 4 categorías de interés, sin repetir.
- No se acepta una dirección en la que no puedan determinarse calle, número, ciudad, provincia y país.
- Una cuenta de tipo `MANUAL` no puede iniciar sesión con Google.
- La sesión caduca una hora después de iniciada.
- Una cuenta dada de baja no puede realizar ninguna operación, excepto su reactivación.
- El código de recuperación de contraseña tiene 6 dígitos y solo es válido dentro del intervalo de 5 minutos en que fue generado.
- Una persona no puede tener más de una tienda.
- Solo puede seguirse una tienda activa.
- El tipo de un producto no puede cambiarse una vez publicado.
- No puede publicarse un producto sin imagen; un producto digital, además, no puede publicarse sin su archivo.
- El nombre del producto admite hasta 60 caracteres y la descripción hasta 255; el precio no puede ser negativo y el stock debe ser un entero no negativo.
- Al publicar un producto deben indicarse su categoría y una característica con su valor.
- Un emprendedor solo puede modificar, dar de baja o reactivar productos de su propia tienda.
- Solo se muestran públicamente los productos activos de tiendas activas.
- La imagen utilizada para la sugerencia con IA debe ser PNG, JPG o WEBP y no superar los 5 MB.
- Una tienda no puede tener dos cupones con el mismo código. La comparación no distingue mayúsculas de minúsculas.
- El valor de un cupón porcentual no puede superar 100.
- La fecha de expiración de un cupón no puede ser anterior a la fecha actual.
- No puede aplicarse a una compra un cupón que no pertenezca a la tienda, que esté vencido, que haya alcanzado su cantidad máxima de usos o que no aplique a ninguno de los productos comprados.
- No puede crearse una venta en una tienda inexistente o inactiva, ni con productos inactivos o que no pertenezcan a esa tienda.
- Una venta debe tener al menos un ítem, no puede repetir un producto y la cantidad de cada ítem debe ser un entero positivo.
- Los productos digitales se compran de a una unidad por venta.
- No puede comprarse de un producto físico una cantidad superior a su stock.
- Una venta solo puede ser consultada por su comprador o por la tienda que la realizó.
- Solo puede pagarse una venta en estado `ABIERTA`, y solo puede hacerlo su comprador.
- No puede cobrarse con tarjeta si la tienda no vinculó su cuenta de Mercado Pago, ni por QR si no vinculó el cobro por QR y su caja.
- No se almacena ningún dato de tarjeta; del pago solo se registran el identificador de transacción, el estado, el tipo de medio de pago y el monto.
- Solo se procesan las notificaciones de pago cuya firma es válida.
- Un producto digital solo puede ser descargado por quien lo compró y únicamente si la venta está `CERRADA`.
- El enlace de descarga de un producto digital caduca una hora después de generado.
- Una licencia solo es válida si la clave, el producto y el email del comprador coinciden y la venta está `CERRADA`.
- Una licencia puede utilizarse una única vez.
- Las promociones se envían únicamente a los clientes de la tienda con suscripción activa y cuenta activa. Si no hay ninguno, la promoción no se envía.
- Un emprendedor solo puede consultar las estadísticas de su propia tienda.
- Con excepción de la compra, una misma interacción de una persona sobre un producto se contabiliza una sola vez dentro de un período de 24 horas.
- En el feed por tendencia no se incluyen más de 5 productos de una misma categoría.
- El feed no presenta más de 3 productos de una misma tienda antes de haber dado lugar a las demás tiendas con productos candidatos.
- El feed personalizado no incluye los productos que la persona ya compró.
- El feed de un emprendedor no incluye los productos de su propia tienda.

### Acciones disparadoras

- Cuando una persona da de baja su cuenta, su tienda se da de baja; cuando la reactiva, su tienda se reactiva.
- Cuando una persona modifica una dirección que comparte con otra persona, se le asigna una ubicación nueva en lugar de alterar la compartida.
- Cuando una persona crea o reactiva su tienda se le otorga una sesión con rol Emprendedor; cuando la da de baja, una sesión con rol Usuario.
- Cuando una tienda se da de baja, todos sus productos se retiran del feed; cuando se reactiva, se reincorporan los que estén activos.
- Cuando una persona deja de seguir una tienda, se desactiva su suscripción pero conserva su condición de cliente.
- Cuando la característica indicada no existe en la categoría del producto, se la incorpora a esa categoría. La comparación del nombre no distingue mayúsculas de minúsculas.
- Cuando se cierra una venta que utilizó un cupón, la cantidad de usos del cupón se incrementa en uno.
- Cuando se elimina un cupón, las ventas que lo utilizaron se conservan sin la referencia al cupón.
- Cuando el precio final de una venta es cero, la venta se cierra en el momento, sin intervención de Mercado Pago.
- Cuando el pago de una venta es aprobado, la venta pasa a `CERRADA`, se le asocia el pago, se descuenta del stock la cantidad vendida de cada producto físico, se envía la confirmación al comprador y se registra una interacción de compra por cada producto. Una venta ya cerrada no vuelve a procesarse.
- Cuando a las credenciales de Mercado Pago del emprendedor les quedan menos de 24 horas de vigencia, se renuevan antes de utilizarlas.
- Cuando un emprendedor vincula el cobro por QR, se crean en Mercado Pago una sucursal y una caja con la dirección del local.
- Cuando se vende un producto digital que utiliza licencia, se genera una clave única para esa venta.

### Cálculos

- Total aplicable = suma de (precio × cantidad) de los productos de la compra alcanzados por el cupón. Si el cupón es porcentual, descuento = total aplicable × valor / 100. Si es de monto fijo, descuento = valor, sin superar el total aplicable. El descuento se redondea a dos decimales.
- Subtotal del ítem = precio del producto al momento de crear la venta × cantidad. Ese precio queda registrado como precio unitario del ítem y no se altera por cambios posteriores del producto.
- Precio final de la venta = suma de los subtotales − descuento, redondeado a dos decimales.
- Comisión de la plataforma = monto de la venta × porcentaje de comisión / 100, con dos decimales.
- Ingresos totales = suma del precio final de las ventas `CERRADAS` del período. Cantidad de órdenes = cantidad de esas ventas. Clientes nuevos = clientes de la tienda dados de alta en el período.
- Los ingresos por día, las ventas por día de la semana, las ventas por categoría y los productos más vendidos se calculan sobre las ventas `CERRADAS` del período. Se informan los cuatro productos con más unidades vendidas.
- Cada interacción suma puntos a la afinidad de la persona con el producto, su categoría y su tienda, según la tabla de puntos por tipo de interacción.
- Tendencia de un producto = suma de los puntos de todas las interacciones recibidas en los últimos 7 días.
- Puntaje personalizado = 0,5 × afinidad con la categoría + 0,2 × afinidad con la tienda + 0,3 × tendencia, donde cada término se divide por el valor máximo de ese término entre los productos candidatos.

Puntos por tipo de interacción:

| Interacción | Producto | Categoría | Tienda |
|---|---|---|---|
| Vista de detalle | 2 | 2 | 1 |
| Visita a la tienda | 0 | 1 | 3 |
| Agregado al carrito | 5 | 5 | 3 |
| Compra | 9 | 9 | 9 |

### Inferencias

- Si la persona posee una tienda activa, su rol es Emprendedor; en caso contrario, su rol es Usuario.
- Una persona es cliente de una tienda desde que le compra por primera vez o comienza a seguirla.
- Un cupón está vencido cuando tiene fecha de expiración y esta es anterior a la fecha actual.
- Un pago se considera aprobado cuando Mercado Pago informa la orden en estado `processed`.
- Si quien consulta no está identificado, el feed se ordena por tendencia. Si está identificado y tiene intereses pero no interacciones, se ordena por tendencia dentro de sus categorías de interés. Si tiene interacciones registradas, se ordena por puntaje personalizado.

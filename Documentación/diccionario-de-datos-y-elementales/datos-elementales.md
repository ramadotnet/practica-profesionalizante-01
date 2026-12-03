# Datos elementales

Atributos propios de cada entidad. Los identificadores y las referencias entre entidades figuran en el [Diagrama Entidad-Relación](04-der.md).

| NOMBRE | DESCRIPCION | TIPO DE DATO | LONGITUD | DOMINIO |
|---|---|---|---|---|
| **ubicacion** | | | | |
| direccion | Calle y número. | String | 255 | Continuo. |
| piso | Piso. | String | 10 | Continuo. |
| depto | Departamento. | String | 10 | Continuo. |
| pais | País. | String | 60 | Discreto. {países reconocidos por Google Maps} |
| provincia | Provincia o división equivalente. | String | 60 | Continuo. |
| ciudad | Ciudad o localidad. | String | 60 | Continuo. |
| codigo | Código postal. | String | 60 | Continuo. |
| placeid | Identificador del lugar asignado por Google Maps. | String | - | Continuo. |
| **categoria** | | | | |
| categoria | Nombre de la categoría. | String | 80 | Discreto. {categorías cargadas en la base} |
| **persona** | | | | |
| email | Correo electrónico con el que la persona se identifica. | String | 255 | Continuo. Formato de correo electrónico. |
| psw | Contraseña cifrada. Sin valor en las cuentas de tipo `GOOGLE`. | String | 255 | Continuo. La contraseña original tiene de 6 a 72 caracteres (validación del sistema). |
| tipo_auth | Forma en que la persona se autentica. | String | - | Discreto. {MANUAL, GOOGLE} |
| nombre | Nombre de la persona. | String | 255 | Continuo. |
| apellido | Apellido de la persona. | String | 255 | Continuo. |
| telefono | Teléfono de contacto. | String | 30 | Continuo. |
| fecha_baja | Fecha y hora de baja de la cuenta. Valor por defecto: nulo. | DateTime | - | Continuo. |
| fecha_creacion | Fecha y hora de registro. Valor por defecto: momento de la inserción. | DateTime | - | Continuo. |
| **emprendedor** | | | | |
| cuit | Clave Única de Identificación Tributaria. | String | 20 | Continuo. |
| mp_access_token | Credencial de acceso a Mercado Pago para el cobro con tarjeta. | String | - | Continuo. |
| mp_refresh_token | Credencial para renovar `mp_access_token`. | String | - | Continuo. |
| mp_user_id | Identificador de la cuenta de Mercado Pago del emprendedor. | String | 60 | Continuo. |
| mp_public_key | Clave pública de Mercado Pago, que el comprador usa para generar el token de su tarjeta. | String | 120 | Continuo. |
| mp_token_expires_at | Vencimiento de `mp_access_token`. | DateTime | - | Continuo. |
| mp_qr_access_token | Credencial de acceso a Mercado Pago para el cobro por QR. | String | - | Continuo. |
| mp_qr_refresh_token | Credencial para renovar `mp_qr_access_token`. | String | - | Continuo. |
| mp_qr_user_id | Identificador de la cuenta de Mercado Pago en la aplicación de QR. | String | 60 | Continuo. |
| mp_qr_token_expires_at | Vencimiento de `mp_qr_access_token`. | DateTime | - | Continuo. |
| mp_qr_store_id | Identificador de la sucursal creada en Mercado Pago. | String | 60 | Continuo. |
| mp_qr_pos_id | Identificador de la caja creada en Mercado Pago. | String | 60 | Continuo. |
| **tienda** | | | | |
| nombre_tienda | Nombre de la tienda. | String | 100 | Continuo. |
| logo_tienda | Dirección pública de la imagen del logo. | String | - | Continuo. |
| fecha_creacion | Fecha y hora de creación. Valor por defecto: momento de la inserción. | DateTime | - | Continuo. |
| **cliente** | | | | |
| suscripcion | Indica si la persona sigue a la tienda y acepta recibir sus promociones. | Boolean | - | Discreto. {true, false} |
| resend_contact_id | Identificador del contacto en el servicio de correo. Valor por defecto: nulo. | String | 255 | Continuo. |
| fecha_alta | Fecha y hora en que la persona pasó a ser cliente. Valor por defecto: momento de la inserción. | DateTime | - | Continuo. |
| **cupon_descuento** | | | | |
| codigo | Código que el comprador ingresa para aplicar el cupón. | String | 255 | Continuo. Único dentro de la tienda (validación del sistema). |
| tipo | Forma en que se calcula el descuento. | String | - | Discreto. {MONTOFIJO, PORCENTAJE} |
| valor | Monto o porcentaje del descuento, según el tipo. | Decimal | (18, 2) | Continuo. Mayor que 0; hasta 100 si el tipo es PORCENTAJE (validación del sistema). |
| fecha_expiracion | Último día en que el cupón puede aplicarse. | Date | - | Continuo. Igual o posterior a la fecha de carga (validación del sistema). |
| usos_maximos | Cantidad máxima de ventas en que puede aplicarse. | Integer | - | Continuo. Entero positivo. |
| usos_actuales | Cantidad de ventas cerradas en que se aplicó. | Integer | - | Continuo. Entero desde 0. |
| **producto** | | | | |
| tipo_prod | Modalidad del producto. | String | 7 | Discreto. {FISICO, DIGITAL} (validación del sistema). |
| nombre_prod | Nombre del producto. | String | 60 | Continuo. |
| imagen_prod | Dirección pública de la imagen del producto. | String | - | Continuo. |
| descrip_prod | Descripción del producto. | String | 255 | Continuo. |
| precio | Precio unitario de venta. | Decimal | (18, 2) | Continuo. Desde 0 (validación del sistema). |
| **producto_fisico** | | | | |
| stock | Unidades disponibles para la venta. | Integer | - | Continuo. Entero desde 0 (validación del sistema). |
| **producto_digital** | | | | |
| archivo_prod | Ubicación del archivo en el almacenamiento privado. | String | - | Continuo. |
| usa_licencia | Indica si cada venta del producto genera una clave de licencia. Valor por defecto: falso. | Boolean | - | Discreto. {true, false} |
| **atributo_categoria** | | | | |
| nombre_atributo | Nombre de la característica (por ejemplo, color o talle). | String | 60 | Continuo. |
| **especificacion_producto** | | | | |
| valor | Valor de la característica para el producto. | String | 60 | Continuo. |
| **licencia_venta** | | | | |
| clave_digital | Clave de licencia entregada al comprador. | String | - | Continuo. |
| clave_usada | Indica si la clave ya fue utilizada. | Boolean | - | Discreto. {true, false} |
| **detalle_pago** | | | | |
| id_transaccion | Identificador de la orden en Mercado Pago. | String | 60 | Continuo. |
| estado | Estado de la orden informado por Mercado Pago. | String | 60 | Discreto. {estados de orden de Mercado Pago}; `processed` indica pago aprobado. |
| metodo_pago | Tipo de medio de pago utilizado. | String | 60 | Discreto. {tipos de medio de pago de Mercado Pago} |
| monto | Importe total de la orden. | Decimal | (18, 2) | Continuo. Mayor que 0. |
| fecha_pago | Fecha y hora de registro del pago. Valor por defecto: momento de la inserción. | DateTime | - | Continuo. |
| **venta** | | | | |
| fecha_venta | Fecha en que se creó la venta. | Date | - | Continuo. |
| precio_final | Importe total a pagar, con el descuento aplicado. | Decimal | (18, 2) | Continuo. Desde 0. |
| estado | Estado de la venta. | String | - | Discreto. {ABIERTA, CANCELADA, CERRADA} |
| **detalle_venta** | | | | |
| precio_unitario | Precio del producto al momento de la venta. | Decimal | (18, 2) | Continuo. Desde 0. |
| cantidad | Unidades vendidas. | Integer | - | Continuo. Entero desde 1; exactamente 1 en productos digitales (validación del sistema). |
| subtotal | Precio unitario por cantidad. | Decimal | (18, 2) | Continuo. Desde 0. |
| **compartidos** | | | | |
| activo | Indica si el registro está activo. Se usa en persona, tienda y producto para las bajas lógicas. | Boolean | - | Discreto. {true, false} |

# Requerimientos

### Requerimientos funcionales

- **RF-01.** El sistema debe permitir registrar una cuenta con email, contraseña, nombre, apellido, teléfono, dirección y categorías de interés.
- **RF-02.** El sistema debe permitir iniciar sesión con email y contraseña, y entregar un token de sesión que identifique a la persona y su rol.
- **RF-03.** El sistema debe permitir iniciar sesión con una cuenta de Google, e informar si es necesario completar el registro cuando el email aún no está registrado.
- **RF-04.** El sistema debe permitir completar el registro de una cuenta de Google con teléfono, dirección y categorías de interés, y entregar el token de sesión.
- **RF-05.** El sistema debe permitir consultar el perfil propio, incluida la ubicación.
- **RF-06.** El sistema debe permitir consultar las categorías de interés propias.
- **RF-07.** El sistema debe permitir modificar nombre, apellido, teléfono, dirección y categorías de interés.
- **RF-08.** El sistema debe permitir solicitar un código de recuperación de contraseña, que se envía al email indicado.
- **RF-09.** El sistema debe permitir establecer una nueva contraseña presentando el email y el código de recuperación.
- **RF-10.** El sistema debe permitir dar de baja la cuenta propia.
- **RF-11.** El sistema debe permitir reactivar una cuenta dada de baja y entregar un nuevo token de sesión.
- **RF-12.** El sistema debe proporcionar el listado de países con su código y prefijo telefónico.
- **RF-13.** El sistema debe permitir validar una dirección y devolverla normalizada.
- **RF-14.** El sistema debe proporcionar el listado de categorías de productos.
- **RF-15.** El sistema debe permitir crear una tienda con nombre y, opcionalmente, CUIT y logo, y entregar un token de sesión con el rol de Emprendedor.
- **RF-16.** El sistema debe permitir modificar el nombre y el logo de la tienda propia.
- **RF-17.** El sistema debe permitir dar de baja la tienda propia.
- **RF-18.** El sistema debe permitir reactivar la tienda propia.
- **RF-19.** El sistema debe permitir consultar los datos de la tienda propia e informar si tiene Mercado Pago vinculado.
- **RF-20.** El sistema debe permitir consultar los datos públicos de una tienda junto con sus productos.
- **RF-21.** El sistema debe permitir seguir una tienda.
- **RF-22.** El sistema debe permitir dejar de seguir una tienda.
- **RF-23.** El sistema debe permitir listar las tiendas que la persona sigue.
- **RF-24.** El sistema debe permitir publicar un producto físico con categoría, nombre, descripción, precio, stock e imagen.
- **RF-25.** El sistema debe permitir publicar un producto digital con categoría, nombre, descripción, precio, imagen, archivo y la indicación de si utiliza licencia.
- **RF-26.** El sistema debe permitir modificar los datos de un producto propio y, en los digitales, reemplazar el archivo.
- **RF-27.** El sistema debe permitir dar de baja uno o varios productos propios.
- **RF-28.** El sistema debe permitir reactivar uno o varios productos propios.
- **RF-29.** El sistema debe permitir listar todos los productos de la tienda propia, activos e inactivos.
- **RF-30.** El sistema debe permitir listar los productos de una tienda.
- **RF-31.** El sistema debe permitir consultar el detalle de un producto.
- **RF-32.** El sistema debe sugerir nombre, descripción y una característica con su valor para un producto, a partir de su foto, el nombre ingresado y la categoría.
- **RF-33.** El sistema debe registrar, para cada producto, una característica propia de su categoría con su valor.
- **RF-34.** El sistema debe permitir crear un cupón de descuento de monto fijo o porcentual, aplicable a toda la tienda o a productos determinados, con fecha de expiración y cantidad máxima de usos opcionales.
- **RF-35.** El sistema debe permitir modificar un cupón propio.
- **RF-36.** El sistema debe permitir eliminar un cupón propio.
- **RF-37.** El sistema debe permitir listar los cupones de la tienda propia con sus usos.
- **RF-38.** El sistema debe permitir crear una venta a partir de los ítems del carrito (producto y cantidad) de una tienda, registrar al comprador como cliente de esa tienda e informar el precio final.
- **RF-39.** El sistema debe permitir aplicar un código de cupón al crear la venta e informar el descuento obtenido.
- **RF-40.** El sistema debe permitir listar las compras propias.
- **RF-41.** El sistema debe permitir consultar el detalle de una venta, con sus productos y licencias.
- **RF-42.** El sistema debe permitir consultar el estado de una venta.
- **RF-43.** El sistema debe permitir listar las ventas de un cliente de la tienda.
- **RF-44.** El sistema debe permitir vincular la cuenta de Mercado Pago del emprendedor para el cobro con tarjeta y conservar las credenciales obtenidas.
- **RF-45.** El sistema debe permitir vincular la cuenta de Mercado Pago del emprendedor para el cobro por QR, y dar de alta la sucursal y la caja con la dirección del local.
- **RF-46.** El sistema debe proporcionar la clave pública de Mercado Pago de una tienda.
- **RF-47.** El sistema debe permitir pagar una venta con tarjeta, creando la orden de pago en Mercado Pago, e informar el resultado.
- **RF-48.** El sistema debe permitir pagar una venta con código QR, creando la orden de pago en Mercado Pago y devolviendo los datos del código.
- **RF-49.** El sistema debe recibir las notificaciones de Mercado Pago sobre el estado de las órdenes y registrar el pago con su identificador, estado, medio de pago y monto.
- **RF-50.** El sistema debe cerrar la venta cuando su pago es aprobado: cambiar su estado, asociarle el pago, descontar el stock, contabilizar el uso del cupón y registrar la compra como interacción para el feed.
- **RF-51.** El sistema debe renovar automáticamente las credenciales de Mercado Pago del emprendedor cuando estén próximas a vencer.
- **RF-52.** El sistema debe generar una clave de licencia por cada producto digital vendido que la requiera.
- **RF-53.** El sistema debe permitir descargar un producto digital comprado mediante un enlace temporal.
- **RF-54.** El sistema debe permitir validar una clave de licencia y registrarla como utilizada.
- **RF-55.** El sistema debe enviar al comprador un correo de confirmación de la compra con el detalle, los enlaces de descarga y las claves de licencia.
- **RF-56.** El sistema debe permitir enviar una promoción por correo a los clientes suscriptos de la tienda.
- **RF-57.** El sistema debe proporcionar las estadísticas de la tienda para un período: ingresos totales, cantidad de órdenes, clientes nuevos, ingresos por día, ventas por día de la semana, ventas por categoría, productos más vendidos y órdenes recientes.
- **RF-58.** El sistema debe permitir exportar las estadísticas en un archivo CSV.
- **RF-59.** El sistema debe proporcionar un feed paginado de productos, ordenado según los intereses y la actividad de la persona o, si no está identificada, según la popularidad reciente.
- **RF-60.** El sistema debe permitir buscar productos por texto en el nombre y filtrarlos por categoría.
- **RF-61.** El sistema debe registrar las interacciones de la persona con los productos: vista de detalle, visita a la tienda y agregado al carrito.
- **RF-62.** El sistema debe mantener sincronizado el índice del Servicio de Feed con los productos, las tiendas y los intereses de las personas.

### Requerimientos funcionales futuros / posibles

- El sistema debe integrar el envío de los pedidos de productos físicos con Correo Argentino.
- El sistema debe permitir registrar más de una característica por producto.
- El sistema debe presentar los términos y condiciones de uso y registrar su aceptación.
- El sistema debe permitir ingresar la dirección en forma manual a quienes no puedan validarla con Google Maps.

### Requerimientos no funcionales

- **RNF-01.** La API debe servirse por HTTPS, con TLS 1.2 como versión mínima.
- **RNF-02.** Las contraseñas deben almacenarse cifradas con un algoritmo de hash con sal (bcrypt).
- **RNF-03.** Las operaciones privadas deben requerir un token de sesión firmado, con vigencia de una hora.
- **RNF-04.** Cada operación debe verificar el rol del solicitante y que el recurso sobre el que opera le pertenezca.
- **RNF-05.** Todo dato de entrada debe validarse antes de procesarse; ante datos inválidos se responde con el detalle de los campos rechazados.
- **RNF-06.** El acceso a la base de datos debe realizarse con consultas parametrizadas.
- **RNF-07.** El sistema no debe recibir, procesar ni almacenar datos de tarjetas; solo opera con el token generado por Mercado Pago.
- **RNF-08.** Las notificaciones de pago deben autenticarse mediante la verificación de su firma HMAC.
- **RNF-09.** Los archivos de productos digitales deben almacenarse en forma privada y entregarse mediante enlaces firmados con vigencia de una hora.
- **RNF-10.** La carga de archivos debe limitarse a los tipos permitidos y a un tamaño máximo de 1000 MB; las imágenes para sugerencia con IA, a 5 MB.
- **RNF-11.** Las credenciales y claves de servicios externos deben obtenerse de variables de entorno.
- **RNF-12.** La solicitud de recuperación de contraseña no debe revelar si el email está registrado.
- **RNF-13.** El procesamiento de pagos debe ser idempotente: una orden o notificación repetida no debe duplicar el cobro, el pago registrado ni el cierre de la venta.
- **RNF-14.** La falla de un servicio secundario (mensajería, feed, correo) no debe impedir la operación principal.
- **RNF-15.** El envío del comprobante de compra debe reintentarse hasta tres veces, con espera creciente.
- **RNF-16.** El índice del feed debe reconstruirse por completo al iniciar el servidor.
- **RNF-17.** Toda notificación de pago auténtica debe responderse con éxito, aun ante errores internos, para evitar reenvíos indefinidos.
- **RNF-18.** El registro de interacciones, la sincronización del feed y el envío de comprobantes deben procesarse en forma asincrónica mediante una cola de mensajes.
- **RNF-19.** Los listados del feed y de la búsqueda deben estar paginados: 20 resultados por defecto y 100 como máximo en la búsqueda.
- **RNF-20.** La sugerencia con IA debe resolverse dentro de un tiempo máximo de espera de 90 segundos.
- **RNF-21.** Ante un error, la respuesta debe incluir un mensaje descriptivo en español que indique la causa.
- **RNF-22.** La API debe exponer sus servicios mediante HTTP y JSON, de modo que pueda ser consumida por cualquier cliente, y su configuración debe poder modificarse sin cambiar el código.
- **RNF-23.** El backend debe organizarse en capas con el flujo Routes → Controllers → Services → Models.
- **RNF-24.** La lógica de negocio debe residir en la capa de servicios; no se admiten procedimientos almacenados con lógica de negocio.
- **RNF-25.** Los datos que circulan entre capas deben ser instancias de modelos validados con Zod.
- **RNF-26.** El resultado de cada operación debe comunicarse mediante el código de estado HTTP.
- **RNF-27.** El carrito de compras debe mantenerse en el cliente; el backend no lo persiste.
- **RNF-28.** El sistema debe implementarse con Node.js y Express para la API, PostgreSQL como base de datos principal y Rust con SQLite para el Servicio de Feed.
- **RNF-29.** El sistema debe interoperar con la API de Mercado Pago para la vinculación de cuentas, la creación de órdenes de pago y la recepción de notificaciones.
- **RNF-30.** El sistema debe interoperar con Google para la verificación de identidad y la geocodificación de direcciones.
- **RNF-31.** El sistema debe interoperar con AWS S3 para el almacenamiento de archivos.
- **RNF-32.** El sistema debe interoperar con Resend para el envío de correos.
- **RNF-33.** La API y el Servicio de Feed deben comunicarse mediante el protocolo MCP y mediante tópicos de Kafka.
- **RNF-34.** El Servicio de Feed debe interoperar con la API de Claude para generar las sugerencias de producto.
- **RNF-35.** Los correos promocionales deben enviarse únicamente a las personas que aceptaron recibirlos al seguir la tienda.

### Requerimientos de dominio

- **RD-01.** Los cobros se procesan exclusivamente a través de Mercado Pago. Para poder cobrar, cada emprendedor debe tener vinculada su propia cuenta.
- **RD-02.** El sistema opera bajo el modelo de marketplace: el importe de cada venta se acredita en la cuenta del emprendedor y la plataforma percibe una comisión porcentual.
- **RD-03.** Los datos de las tarjetas de los compradores son tratados únicamente por Mercado Pago.
- **RD-04.** Los productos se comercializan en dos modalidades: físicos, sujetos a disponibilidad de stock, y digitales, que se entregan por descarga y pueden requerir una licencia de uso.
- **RD-05.** Cada venta corresponde a una única tienda, dado que cada tienda cobra con su propia cuenta.
- **RD-06.** Las direcciones de las personas y de los locales deben corresponder a ubicaciones postales reales y verificables.
- **RD-07.** Cada persona debe tener email, nombre, apellido, teléfono, tipo de autenticación, ubicación, categorías de interés e indicador de cuenta activa. Las cuentas de tipo `MANUAL` tienen además contraseña.
- **RD-08.** Cada ubicación debe tener dirección, piso, departamento, país, provincia, ciudad y código postal.
- **RD-09.** Cada tienda debe tener nombre, logo, fecha de creación e indicador de actividad, y pertenece a un emprendedor, que puede informar su CUIT.
- **RD-10.** Cada producto debe tener tipo, nombre, imagen, descripción, precio, categoría e indicador de actividad. Los productos físicos tienen además stock; los digitales, archivo e indicador de uso de licencia.
- **RD-11.** Cada cupón debe tener código, tipo de descuento, valor, fecha de expiración, cantidad máxima de usos y cantidad de usos realizados.
- **RD-12.** Cada venta debe tener fecha, tienda, cliente, estado y precio final y, por cada producto vendido, precio unitario, cantidad y subtotal.
- **RD-13.** Se implementan los siguientes roles:
    - Usuario
    - Emprendedor

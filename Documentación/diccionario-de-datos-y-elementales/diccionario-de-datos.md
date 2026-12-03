# Diccionario de datos

## Estructuras de datos: almacenamientos

```
ubicacion = @id_ubicacion + ( direccion ) + ( piso ) + ( depto ) + ( pais ) + ( provincia )
            + ( ciudad ) + ( codigo ) + ( placeid )

categoria = @id_cat + ( categoria )

persona = @id_persona + email + ( psw ) + tipo_auth + nombre + apellido + ( telefono )
          + ( id_ubicacion ) + activo + ( fecha_baja ) + fecha_creacion

tipo_auth = [ MANUAL | GOOGLE ]

persona_interes = @id_persona + @id_cat

emprendedor = @id_emprendedor + id_persona + ( cuit ) + ( credencialesTarjeta ) + ( credencialesQr )

credencialesTarjeta = mp_access_token + mp_refresh_token + mp_user_id + mp_public_key
                      + mp_token_expires_at

credencialesQr = mp_qr_access_token + mp_qr_refresh_token + mp_qr_user_id + mp_qr_token_expires_at
                 + ( mp_qr_store_id + mp_qr_pos_id )

tienda = @id_tienda + id_emprendedor + nombre_tienda + ( logo_tienda ) + fecha_creacion + activo

cliente = @id_cliente + id_persona + id_tienda + suscripcion + ( resend_contact_id ) + fecha_alta

cupon_descuento = @id_cupon_desc + id_tienda + codigo + tipo + valor + ( fecha_expiracion )
                  + ( usos_maximos ) + usos_actuales

tipo_descuento = [ MONTOFIJO | PORCENTAJE ]

cupon_descuento_producto = @id_cupon_desc + @id_producto

producto = @id_producto + id_tienda + id_cat + tipo_prod + nombre_prod + imagen_prod
           + ( descrip_prod ) + precio + activo

tipo_prod = [ FISICO | DIGITAL ]

producto_fisico = @id_producto_fisico + id_producto + stock

producto_digital = @id_producto_digital + id_producto + archivo_prod + usa_licencia

atributo_categoria = @id_atributo + id_cat + nombre_atributo

especificacion_producto = @id_espec + id_producto + id_atributo + valor

licencia_venta = @id_lic_vta + id_producto + clave_digital + clave_usada

detalle_pago = @id_det_pago + id_transaccion + estado + ( metodo_pago ) + ( monto ) + fecha_pago

pago = @id_pago + id_det_pago

venta = @id_venta + fecha_venta + id_tienda + id_cliente + precio_final + estado + ( id_pago )
        + ( id_cupon_desc ) + 1{ detalle_venta }n

estado_venta = [ ABIERTA | CANCELADA | CERRADA ]

detalle_venta = @id_venta + @id_producto + precio_unitario + cantidad + subtotal + ( id_lic_vta )
```

```
perfil = persona + ( ubicacion ) + 1{ categoria }4

productoCompleto = producto + [ producto_fisico | producto_digital ] + tienda + ( categoria )
                   + 0{ especificacion_producto }n

ventaCompleta = venta + tienda + cliente + 1{ detalle_venta + producto + ( licencia_venta ) }n
```

## Estructuras de datos: flujos

### Cuentas y acceso

```
direccionPostal = direccion + ( piso ) + ( depto ) + pais + provincia + ciudad + ( codigo )

registroManual = email + psw + nombre + apellido + telefono + direccionPostal
                 + 1{ idCategoria }4                                                    (CU-01)

credencialesLogin = email + psw                                                         (CU-02)

loginGoogle = idToken                                                                   (CU-03)

registroGoogle = idToken + telefono + direccionPostal + 1{ idCategoria }4               (CU-04)

solicitudCodigo = email                                                                 (CU-05)

recuperacionContraseña = email + codigo + psw                                           (CU-05)

modificacionCuenta = ( nombre ) + ( apellido ) + ( telefono ) + ( direccion ) + ( piso )
                     + ( depto ) + ( pais ) + ( provincia ) + ( ciudad ) + ( codigo )
                     + ( 1{ idCategoria }4 )                                            (CU-07)

sesion = token

token = idPersona + email + nombre + apellido + telefono + rol + ( id_tienda ) + activo

rol = [ USUARIO | EMPRENDEDOR ]
```

### Tiendas, productos y cupones

```
datosTienda = nombreTienda + ( cuit ) + ( logoTienda )                                  (CU-12)

modificacionTienda = ( nombreTienda ) + ( logoTienda )                                  (CU-13)

caracteristica = nombreAtributo + valor

productoFisico = idCat + nombreProd + ( descripProd ) + precio + ( activo ) + stock
                 + caracteristica + imagenProd                                          (CU-20)

productoDigital = idCat + nombreProd + ( descripProd ) + precio + ( activo ) + ( usaLicencia )
                  + caracteristica + imagenProd + archivoProd                           (CU-20)

modificacionProducto = ( idCat ) + ( nombreProd ) + ( imagenProd ) + ( descripProd ) + ( precio )
                       + ( activo ) + ( [ stock | usaLicencia + ( archivoProd ) ] )
                       + ( caracteristica )                                             (CU-21)

listaProductos = 1{ idProducto }n                                                       (CU-22)

pedidoSugerencia = nombreProd + idCat + [ imagenProd | idProducto ]                     (CU-25)

sugerenciaProducto = nombreProd + descripProd + caracteristica                          (CU-25)

cupon = codigo + tipoDescuento + valor + ( fechaExpiracion ) + ( usosMaximos )
        + [ aplicaTienda | 1{ idProducto }n ]                                           (CU-26)

modificacionCupon = ( codigo ) + ( tipoDescuento + valor ) + ( fechaExpiracion ) + ( usosMaximos )
                    + ( [ aplicaTienda | 1{ idProducto }n ] )                           (CU-27)
```

### Ventas y pagos

```
direccionLocal = direccion + ciudad + provincia                                         (CU-31)

item = idProducto + cantidad

pedidoVenta = idTienda + ( suscripcion ) + ( codigo ) + 1{ item }n                      (CU-32)

ventaCreada = idVenta + precioFinal + descuento                                         (CU-32)

pagoTarjeta = idVenta + ( descripcion ) + token + payment_method_id + payment_type_id
              + installments + email                                                    (CU-33)

pagoQr = idVenta + ( descripcion )                                                      (CU-34)

resultadoPago = status + status_detail + id_pago + ( qrData )                           (CU-33, CU-34)

notificacionPago = firma + idOrden + idUsuarioMercadoPago + idAplicacion                (CU-35)

validacionLicencia = claveDigital + email + idProducto                                  (CU-39)

promocion = subject + html                                                              (CU-40)

periodoEstadisticas = ( desde ) + ( hasta )                                             (CU-41)

estadisticas = resumen + 0{ ingresoPorDia }n + 0{ ventasPorDia }7 + 0{ ventasPorCategoria }n
               + 0{ productoMasVendido }4 + 0{ ordenReciente }5                          (CU-41)

resumen = ingresosTotales + cantidadOrdenes + clientesNuevos
```

### Feed

```
pedidoFeed = ( total ) + ( offset )                                                     (CU-42)

busqueda = ( busqueda ) + ( idCat ) + ( total ) + ( offset )                            (CU-43)

feed = 0{ productoCompleto }n                                                           (CU-42, CU-43)

interaccion = idProducto + tipoEvento                                                   (CU-44)

tipoEvento = [ Detalle | VisitaTienda | Carrito | Compra ]
```

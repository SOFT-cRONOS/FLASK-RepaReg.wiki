# Links de API:

Detalles a tener en cuenta

* _id = id_usuario logeado para verificacion de token_ 

## Facturas de ventas 

### Obtener y registrar facturas

   LINK: `/sell/<int:id>`

   [GET - POST]

   * GET = Devuelve todas las facturas y encabezado

```
[
  {
    "cliente": {
      "apellido_cliente": "testeo",
      "direccion_cliente": "colon 104",
      "nombre_cliente": "persona",
      "telefono_cliente": 123
    },
    "descuento": "1200.00",
    "estado_pago": "pagado",
    "fecha": "Fri, 24 Nov 2023 00:00:00 GMT",
    "fecha_emision": "Fri, 24 Nov 2023 00:00:00 GMT",
    "id_cliente": 2,
    "id_factura": 1,
    "id_responsable": 1,
    "id_transaccion": "0.00",
    "n_factura": 1,
    "responsable": {
      "nombre_responsable": "persona"
    },
    "subtotal": "1200.00",
    "tipo": "c"
  }
]

```

   * POST = Registro de nuevas facturas

### Obtener y actualizar factura por ID

   LINK: `/<int:id>/<int:id_factura>` [GET - PUT]

   * GET = Devuelve los datos de factura por id

   * PUT = Actualiza los campos de factura por id

### Obtener detalle de facturas

   LINK: `/<int:id>/detail/<int:id_factura>` [GET - POST]

   * GET = Devuelve detalle por id de factura     

```
[
  {
    "cantidad": 2,
    "descuento_unit": 2,
    "detalle": null,
    "id_factura": 1,
    "id_producto": 1,
    "id_rep": null,
    "precio_unit": "300.00",
    "producto": {
      "categoria": "insumo",
      "nombre_articulo": "MEMORIA RAM"
    }
  },
  {
    "cantidad": 1,
    "descuento_unit": 0,
    "detalle": "venta",
    "id_factura": 1,
    "id_producto": 1,
    "id_rep": null,
    "precio_unit": "200.00",
    "producto": {
      "categoria": "insumo",
      "nombre_articulo": "MEMORIA RAM"
    }
  }]
```

   * POST = Inserta registro a detalle de factura por id_factura
   

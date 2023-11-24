# Links de API:

Detalles a tener en cuenta

* _id = id_usuario logeado para verificacion de token_ 

## Facturas de ventas 

### Obtener y registrar facturas

   `/sell/<int:id>` [GET - POST]

   * GET = Devuelve todas las facturas y encabezado

   * POST = Registro de nuevas facturas

### Obtener y actualizar factura por ID

   `/<int:id>/<int:id_factura>` [GET - PUT]

   * GET = Devuelve los datos de factura por id

   * PUT = Actualiza los campos de factura por id

### Obtener detalle de facturas

   `/<int:id>/detail/<int:id_factura>` [GET - POST]

   * GET = Devuelve detalle por id de factura

   * POST = Inserta registro a detalle de factura por id_factura

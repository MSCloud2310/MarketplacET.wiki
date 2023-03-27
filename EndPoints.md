Método	Ruta	Descripción
GET	/proveedor	Consulta los proveedores existentes
POST	/proveedor	Crea un nuevo proveedor en el sistema
GET	/proveedor/{id}	Encuentra un proveedor por ID
PUT	/proveedor/{id}	Actualiza un proveedor por ID
DELETE	/proveedor/{id}	Elimina un proveedor por ID
GET	/proveedor/{id}/items	Obtiene todos los items de un proveedor dado su ID
GET	/proveedor/{id}/item/{id}	Obtiene un item por ID de un proveedor dado su ID.
GET	/item	Consulta todos los items existentes
POST	/item	Crea un nuevo item en el sistema
GET	/item/{id}	Encuentra un item por ID
PUT	/item/{id}	Actualiza un item por ID
DELETE	/item/{id}	Elimina un item por ID
GET	/detalle-orden/categoria/{id}	Obtiene todos los items de una categoria según el ID
GET	/cliente	Consulta todos los cliente existentes
POST	/cliente	Crea un nuevo cliente en el sistema
GET	/cliente/{id}	Encuentra un cliente por ID
PUT	/cliente/{id}	Actualiza un cliente por ID
DELETE	/cliente/{id}	Elimina un cliente por ID
GET	/cliente/{id}/ordenes	Obtiene todas las ordenes de un cliente dado su ID
GET	/cliente/{id}/orden/{id}	Obtiene una orden por ID de un cliente dado su ID
GET	/cliente/{id}/orden/{id}/items	Obtiene todos los items de una orden por ID de un cliente dado su ID
GET	/cliente/{id}/orden/{id}/item/{id}	Obtiene un item de una orden de un cliente dado su ID
POST	/orden	Crea una nueva orden en el sistema
GET	/orden/{id}/orden/{id}	Obtiene una orden por ID de un cliente dado su ID
GET	/orden/{id}/orden/{id}/items	Obtiene todos los items de una orden por ID de un cliente dado su ID
GET	/orden/{id}/orden/{id}/item/{id}	Obtiene un item de una orden de un cliente dado su ID
GET	/orden	Consulta todas las ordenes existentes
GET	/orden/{id}	Encuentra una orden por ID
PUT	/orden/{id}	Actualiza una orden por ID
DELETE	/orden/{id}	Elimina una orden por ID
GET	/orden/{id}/ordenes	Obtiene todas las ordenes de un cliente dado su ID
GET	/detalle-orden	Consulta todos el detalle-orden existentes
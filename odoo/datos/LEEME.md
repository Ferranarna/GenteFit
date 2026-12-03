# Datos comunes de GenteFit (Producto 5)

Datos ficticios para que los tres tengamos la misma empresa en Odoo. Probados en Odoo 17 Community con la localización española: se importan sin errores en este orden.

| # | Archivo | Dónde se importa  | Registros |
| --- | --- | --- | --- |
| 1 | 01_departamentos.csv | Empleados → Configuración → Departamentos | 7 |
| 2 | 02_empleados.csv | Empleados → Empleados  | 13 |
| 3 | 03_departamentos_responsables.csv | Empleados → Configuración → Departamentos  | 7 |
| 4 | 04_categorias_contactos.csv | Contactos → Configuración → Etiquetas de contacto | 8 |
| 5 | 05_proveedores.csv | Contactos | 4 |
| 6 | 06_clientes.csv | Contactos  | 6 |
| 7 | 07_categorias_productos.csv | Inventario → Configuración → Categorías de productos | 7 |
| 8 | 08_productos.csv | Inventario → Productos → Productos | 16 |
| 9 | 09_proveedores_de_productos.csv | Compra → Configuración → Listas de precios de proveedor | 16 |
| 10 | 10_stock_inicial.csv | Inventario → Operaciones → Ajustes → Inventario físico | 15 |

- La columna `id` es el identificador externo: permite que un archivo haga referencia a otro (por ejemplo, un empleado a su departamento). Hay que importar en orden.
- El producto **EQU-002 Kettlebell 12 kg** no tiene existencias a propósito.
- Requiere tener instaladas: Empleados, Contactos, Ventas, Compra, Inventario y Punto de venta.

# Requerimientos


## 1. carrito
# Requerimientos Funcionales – Módulo Carrito

| Código  | Requerimiento                    | Descripción                                                                                                      |
|---------|----------------------------------|------------------------------------------------------------------------------------------------------------------|
| RF-001  | Búsqueda de productos            | El sistema debe permitir buscar productos mediante palabras clave y filtros como categoría, precio y disponibilidad. |
| RF-002  | Ver productos disponibles        | El sistema debe mostrar un listado de productos con nombre, precio, imagen y disponibilidad actual.               |
| RF-003  | Agregar producto al carrito      | El sistema debe permitir agregar productos al carrito, iniciando la cantidad mínima en 1.                         |
| RF-004  | Ver productos del carrito        | El sistema debe mostrar los productos agregados al carrito con nombre, precio unitario, cantidad y subtotal.      |
| RF-005  | Modificar cantidad de producto   | El sistema debe permitir modificar la cantidad de un producto desde el carrito mediante un selector de cantidad.  |
| RF-006  | Aumentar cantidad (+1)           | El sistema debe permitir aumentar en +1 la cantidad de un producto del carrito.                                   |
| RF-007  | Disminuir cantidad (−1)          | El sistema debe permitir disminuir en −1 la cantidad de un producto, sin permitir cantidades menores a 1.         |
| RF-008  | Ver total del carrito            | El sistema debe calcular y mostrar el total del carrito sumando subtotales e impuestos si aplica.                 |
| RF-009  | Eliminar producto del carrito    | El sistema debe permitir eliminar un producto específico del carrito previa confirmación del usuario.             |
| RF-010  | Generar factura PDF              | El sistema debe generar una factura en PDF con productos, precios unitarios, impuestos, subtotal, total, fecha y hora. |
| RF-011  | Favoritos                        | El sistema debe permitir que el usuario marque o desmarque productos como favoritos.                              |
| RF-012  | Reseña de producto               | El sistema debe permitir que el usuario deje una reseña y comentario sobre los productos comprados.               |
| RF-013  | Sugerencia de producto           | El sistema debe generar recomendaciones automáticas basadas en el historial de compras del usuario.              |
| RF-014  | Métodos de pago                  | El sistema debe ofrecer al menos dos métodos de pago: PSE y pago contra entrega.                                  |
| RF-015  | Validación de pago               | El sistema debe validar las transacciones con el proveedor de pagos (PSE) y confirmar la compra si es exitosa.    |
| RF-016  | Cancelación de pedido            | El sistema debe permitir al usuario cancelar el pedido mientras no haya sido procesado o enviado.                  |

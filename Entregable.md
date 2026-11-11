# Entregable #2

## 1. Logo del equipo

<img width="500" alt="Logo de Artisan Tech" src="https://github.com/user-attachments/assets/518135ec-ecad-49fb-b59a-ca8407224ac1" />

## 2. Modelo verbal

**Artisan Tech** es una tienda en línea de productos tecnológicos (laptops, celulares, tabletas, consolas y audio). Permite que un cliente explore el catálogo, busque y filtre por categoría y marca, lea reseñas, arme un carrito y haga pedidos, mientras un administrador gestiona el catálogo desde un panel separado.

**Alcance.** Incluye registro e inicio de sesión, catálogo con búsqueda y filtros, detalle del producto con reseñas, carrito de compras, checkout con dos métodos de pago (tarjeta y contra entrega, simulados) y descuento automático del stock, historial de pedidos del cliente, rankings de más vendidos y más comentados, panel de administración con la gestión de productos, categorías y marcas, y la interfaz en español e inglés. Además expone un servicio web JSON con el catálogo (`/api/products`) y consume dos servicios externos: el clima de Medellín (Open-Meteo) y la tienda aliada del equipo 1. No incluye pasarelas de pago reales, envíos ni la gestión de proveedores.

**Actores.**

- **Visitante:** explora el catálogo, busca, filtra y lee reseñas. Puede armar un carrito, pero necesita iniciar sesión para comprar.
- **Cliente:** además compra, consulta sus pedidos y deja o borra sus reseñas.
- **Administrador:** gestiona productos, categorías y marcas, y puede borrar cualquier reseña.

**Beneficio.** El cliente encuentra lo que busca con pocos clics y decide con las opiniones de otros compradores. El negocio mantiene su catálogo y su inventario al día desde un solo lugar, y el descuento automático del stock evita vender más unidades de las que existen.

## 3. Diagrama de clases

<img width="952" height="816" alt="image" src="https://github.com/user-attachments/assets/7b8dd333-47ab-43ea-9870-4088d154f5a2" />

## 4. Diagrama de arquitectura

<img width="1472" height="942" alt="image" src="https://github.com/user-attachments/assets/f7788559-300c-4a1b-8f11-bc47a15ded22" />
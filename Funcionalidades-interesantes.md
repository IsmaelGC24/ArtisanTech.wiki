# Funcionalidades interesantes

Además de crear, editar, borrar y leer, Artisan Tech tiene cuatro funcionalidades. Cada una indica el archivo y la línea donde arranca su implementación.

## 1. Búsqueda de productos por nombre

- **Implementación:** `app/Http/Controllers/ProductController.php`, línea 18 (`->when($request->query('q'), ...)`, dentro del método `index`)
- **Ruta:** `GET /products?q=texto` → `products.index`
- **Vista:** `resources/views/store/products/index.blade.php` (campo de búsqueda del formulario)

Filtra por nombre con `like` solo cuando el visitante escribe algo. Se combina con los filtros de abajo.

## 2. Filtro por categoría y marca

- **Implementación:** `app/Http/Controllers/ProductController.php`, líneas 19 y 20 (un `->when()` por categoría y otro por marca)
- **Ruta:** `GET /products?category_id=1&brand_id=2` → `products.index`
- **Vista:** `resources/views/store/products/index.blade.php` (los dos selects, siempre visibles)

Los filtros se aplican solos o combinados, y se conservan al cambiar de página (`withQueryString()`).

## 3. Productos más comentados

- **Implementación:** `app/Http/Controllers/HomeController.php`, línea 13 (`$viewData['topCommented']`)
- **Modelo de apoyo:** `getReviewsCount()` en `app/Models/Product.php`
- **Ruta:** `GET /` → `home`
- **Vista:** `resources/views/store/home/index.blade.php` y `_ranking.blade.php`

Muestra los 4 productos activos con más reseñas, con `withCount('reviews')`.

## 4. Productos más vendidos

- **Implementación:** `app/Http/Controllers/HomeController.php`, línea 21 (`$viewData['topSelling']`)
- **Modelo de apoyo:** `getUnitsSold()` en `app/Models/Product.php`
- **Ruta:** `GET /` → `home`
- **Vista:** `resources/views/store/home/index.blade.php` y `_ranking.blade.php`

Muestra los 4 productos más vendidos, sumando las cantidades de los pedidos con `withSum('orderItems as units_sold', 'quantity')`.

## Servicios web

### Servicio propio: catálogo en JSON

- **Implementación:** `app/Http/Controllers/Api/ProductApiController.php`, línea 11 (método `index`)
- **Ruta:** `GET /api/products` → `api.products.index` (`routes/api.php`, línea 5)

Devuelve en JSON los productos activos con stock: id, nombre, descripción, precio, stock, marca, categoría y URL. Lo consume el equipo 3.

### Servicios consumidos

- **Tienda aliada (equipo 1):** `app/Util/AlliedStore.php`, línea 46 (`Http::timeout(3)`). Se muestra en `GET /allied-products` → `allies.index`. Guarda el resultado 60 segundos y conserva una última copia buena, para que la página siga funcionando si el servicio del equipo 1 no responde.
- **Clima de Medellín (Open-Meteo):** `app/Util/MedellinWeather.php`, línea 27. Se muestra en la barra superior de todas las páginas y, si el servicio falla, simplemente no aparece.

## Otras funcionalidades

- **Carrito de compras** en sesión (`CartController`) y **checkout** con descuento de stock dentro de una transacción (`Order::placeFromCart()`).
- **Reseñas** que el autor o un administrador pueden borrar (`Review::canBeDeletedBy()`).
- **Cambio de idioma** español e inglés (`LanguageController` y el middleware `SetLocale`).

- **Métodos de pago con inversión de dependencias:** el pedido depende de la interfaz `PaymentMethod` (`CardPayment` deja el pedido como `paid` y `CashOnDeliveryPayment` como `pending`). El controlador la obtiene en `OrderController`, línea 46.
# Reglas de programación

Reglas de cumplimiento obligatorio (la "dictadura" del curso). Si un Pull Request no las sigue, se remite a esta página antes de aprobarlo.

## Rutas

1. Formato **string-based**:
   ```php
   Route::get('/products', 'App\Http\Controllers\ProductController@index')->name('products.index');
   ```
   No se usa `Route::resource()` ni el formato de arreglo `[Controller::class, 'method']`.
2. Toda ruta apunta a un método de un controlador, nunca a una función anónima con lógica.
3. Toda ruta lleva nombre (`->name(...)`).
4. Las rutas de `/admin/*` van en un grupo con los middleware `auth` y `admin`. Las que exigen sesión (reseñas, checkout, pedidos) van en un grupo con `auth`.
5. Los comentarios van en inglés.

## Controladores

6. Nunca se usa `echo`, `dd()` ni `die()`. Si se hacen, no se suben a producción.
7. El controlador no tiene lógica de negocio. Las reglas viven en el modelo (`checkAvailability()`, `canBeDeletedBy()`, `placeFromCart()`) y el controlador solo las llama.
8. **El controlador habla directo con el modelo.** No hay repositorios ni constructores. La única interfaz es `PaymentMethod` (inversión de dependencias de los métodos de pago): el controlador la pide al contenedor con `app(PaymentMethod::class)` y `AppServiceProvider` decide qué clase entrega, según el método elegido en el checkout.
9. **Cero Route Model Binding.** Los métodos reciben `string $id` y buscan manualmente:
   ```php
   public function edit(string $id): View
   {
       $viewData = [];
       $viewData['category'] = Category::findOrFail($id);

       return view('admin.categories.edit')->with('viewData', $viewData);
   }
   ```
10. Los datos hacia la vista van en un arreglo llamado exactamente `$viewData`, y se pasan con `->with('viewData', $viewData)`. Nunca `compact()`. Los métodos sin datos también lo construyen, vacío, para que todos tengan la misma forma.
11. Toda validación se hace con un **Form Request**, nunca con `validate()` ni condiciones sueltas dentro del controlador.
12. Tipado obligatorio en parámetros y retorno de cada método.
13. Los `redirect` usan `redirect()->route('nombre')`. La única excepción es el cambio de idioma, que vuelve a la página anterior con `back()`.
14. Código en inglés: variables, métodos y comentarios.

## Modelos

15. DocBlock inicial con todos los atributos, incluidos `created_at` y `updated_at`, y con las relaciones (los atributos no primitivos):
    ```php
    /**
     * PRODUCT ATTRIBUTES
     * $this->attributes['id'] - int - primary key
     * $this->attributes['name'] - string - name of the product
     * $this->brand - Brand - brand of the product
     * $this->reviews - Review[] - reviews written about the product
     */
    ```
16. **Encapsulamiento estricto.** Nunca se accede a un atributo directo (`$product->name`), ni en el controlador ni en la vista. Siempre se usan getters y setters, que leen y escriben en `$this->attributes[...]`.
17. **El `id` y las fechas (`created_at`, `updated_at`) solo tienen getter.** No existe `setId()`: el id lo genera la base de datos y las fechas las maneja Laravel.
18. **Cada relación tiene su getter y su setter** (`getBrand()`, `setBrand()`, `getReviews()`, `setReviews()`).
19. Orden dentro de la clase: `$fillable`, setters, getters, y métodos no primitivos y relaciones.
20. `$fillable` explícito, nunca `$guarded = []`. El campo `role` no está en `$fillable`, para que nadie se registre como administrador.
21. Si el modelo usa `HasFactory`, existe su Factory real.
22. Los métodos de negocio no reciben parámetros innecesarios. `checkAvailability()` no recibe cantidad.
23. Las relaciones se cargan por adelantado (`with()`, `withCount()`, `withSum()`) para evitar consultas repetidas.
24. Los valores calculados (por ejemplo ventas o reseñas) se exponen con un getter en la sección de métodos no primitivos, como `getUnitsSold()`

## Vistas

25. Todas las vistas son **Blade** y extienden un layout (`layouts.app` o `layouts.admin`). Nunca llevan `<?php ?>`.
26. Las vistas del panel de administración (`resources/views/admin`) y las de la tienda (`resources/views/store`) están separadas y no se comparten. Los layouts y el login son lo único común.
27. Las vistas no acceden a atributos directos: `{{ $product->getName() }}`, no `{{ $product->name }}`. Si el objeto puede ser `null` (formularios de creación), se usa el operador `?->`.
28. Los datos llegan por `$viewData`, y las vistas no hacen consultas.
29. Nada de estilos en línea (`style="..."`).

## Textos (lang)

30. **Todos los textos de la interfaz van en `lang/es` y `lang/en`**, con las mismas claves en los dos idiomas. Nunca un texto fijo en el Blade:
    ```blade
    {{ __('categories.title_index') }}
    ```
31. La carpeta es `lang/` en la raíz del proyecto. En Laravel 13 ya no es `resources/lang/`.
32. Los nombres de los campos en los mensajes de validación se traducen en `validation.php`, dentro de `attributes`.
33. Los datos de la base (nombres de categorías, marcas y productos) no se traducen. Solo la interfaz.

## Base de datos

34. Todo cambio de esquema es una **migración nueva**, nunca se edita una ya ejecutada.
35. Tablas en plural, columnas en `snake_case`, y `$table->timestamps()` en lugar de declarar las fechas a mano.
36. Las consultas usan Eloquent. Nunca SQL crudo con datos del usuario.
37. Los datos de prueba se cargan con seeders (`php artisan migrate:fresh --seed`).

## Excepciones y decisiones de diseño

Estas son las únicas partes del proyecto que no siguen al pie de la letra las reglas de arriba, con su motivo.

1. **Autenticación (reglas 1, 8 y 11).** El login, el registro y la recuperación de contraseña son el scaffold de `laravel/ui` y se dejan como vienen: las rutas salen de `Auth::routes()`, los controladores de `app/Http/Controllers/Auth/*` tienen constructores y `RegisterController` valida con `Validator::make`.
2. **Interfaz de pagos (regla 8).** `App\Interfaces\PaymentMethod` es la única interfaz del proyecto. Implementa la inversión de dependencias de la Entrega 2: `OrderController` la pide al contenedor con `app(PaymentMethod::class)`, y `AppServiceProvider` entrega `CardPayment` o `CashOnDeliveryPayment` según el campo `payment_method` del checkout.
3. **Carrito (regla 7).** El carrito no es un modelo: vive en la sesión. Por eso `CartController` arma los renglones, los subtotales y el total a partir de la sesión y de los productos.
4. **Cambio de idioma (regla 11).** `LanguageController` no usa Form Request: comprueba que el idioma esté en `config('app.available_locales')` y responde 404 si no.
5. **Servicio web propio (regla 10).** `Api/ProductApiController` devuelve JSON y no usa `$viewData`, porque no renderiza ninguna vista.
6. **Migración de `orders` (regla 34).** La columna `payment_method` se agregó dentro de la migración original `create_orders_table` durante la Entrega 2, en vez de crear una migración nueva. Quien tenga una base de datos creada antes de ese cambio debe reconstruirla con `php artisan migrate:fresh --seed`, como indica el `README.md`. De aquí en adelante, todo cambio de esquema va en una migración nueva.
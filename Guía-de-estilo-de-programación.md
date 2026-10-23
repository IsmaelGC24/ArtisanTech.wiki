# Reglas de estilo

Este proyecto usa **[Laravel Pint](https://laravel.com/docs/pint)** para
el formato automático del código PHP, en vez de una guía de estilo manual.
Pint ya viene instalado con el proyecto (es una dependencia de desarrollo
de Laravel) y aplica el preset por defecto de Laravel: PSR-12 más
convenciones propias del framework (orden de imports, espaciado,
llaves, tipado, etc.).

## Cuándo correrlo

**Antes de cada commit**, en la raíz del proyecto:

```bash
./vendor/bin/pint
```

Esto reformatea automáticamente todos los archivos PHP modificados según
el estándar del proyecto — no hay que memorizar reglas de espaciado o
indentación, Pint las aplica solo.

## Qué corrige automáticamente

- Indentación y espaciado consistentes
- Orden alfabético de los `use` (imports)
- Comillas simples vs dobles
- Espacio antes/después de operadores (ej. `'$' . $var` → `'$'.$var`)
- Líneas en blanco entre métodos

## Qué NO cubre Pint

Pint solo formatea, no impone convenciones de nombres ni de arquitectura
— esas reglas están en la página de **[Reglas de programación](Reglas-de-programacion)**:
nombres de variables, encapsulamiento de modelos, formato de rutas, uso
obligatorio de Form Requests, etc.

## Verificar sin modificar (opcional)

Si quieres ver qué archivos tiene mal formateados sin que Pint los
modifique todavía (por ejemplo, para revisar un PR antes de aprobarlo):

```bash
./vendor/bin/pint --test
```
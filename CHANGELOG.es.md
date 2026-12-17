# Laravel Print Kit — Historial de cambios

[English](CHANGELOG.md) | [Español](CHANGELOG.es.md)

## 1.1.0 - 2026-12-17

### Novedades

- Se incorporó la compatibilidad con Laravel 13 para PHP 8.3 o superior, Testbench 11 y PHPUnit `^12.5.8`.

### Cambios

- La CI incorporó PHP 8.5 en Laravel 12 y 13 y las pruebas de ambas ramas de BaconQrCode en estos frameworks.
- Se mantuvo la compatibilidad con Laravel 10.48+, 11 y 12, PHP desde 8.1 dentro de la rama 8 según el framework y BaconQrCode 2 y 3.

## 1.0.0 - 2026-10-10

### Novedades

- Diseño y validación de etiquetas con campos y textos literales.
- Catálogos configurables de formatos, tamaños de papel y campos.
- Resolución desde valores finales, registros proporcionados y bases de datos, con transformers y procesamiento por lotes.
- Renderizado HTML para vista previa e impresión desde el navegador.
- Representación QR de campos mediante SVG.
- API HTTP opcional para formatos, catálogos, validación y vista previa.

#### Compatibilidad

- PHP 8.1 o superior dentro de la rama 8, según los requisitos de cada versión compatible del framework.
- Laravel 10.48+, 11 y 12.
- BaconQrCode 2 y 3.

#### Notas de uso

- Geometría en centímetros y tipografía en puntos.
- API deshabilitada por defecto.
- Autenticación y autorización administradas por el consumidor.
- El renderer no expande las copias automáticamente.
- El paquete no incluye interfaz visual, PDF ni impresión directa.

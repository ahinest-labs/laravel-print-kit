# Laravel Print Kit — Changelog

[English](CHANGELOG.md) | [Español](CHANGELOG.es.md)

## 1.1.0 - 2026-12-17

### Added

- Added Laravel 13 support with PHP 8.3 or later, Testbench 11 and PHPUnit `^12.5.8`.

### Changed

- Extended CI to PHP 8.5 on Laravel 12 and 13 and tested both BaconQrCode branches on these frameworks.
- Retained support for Laravel 10.48+, 11 and 12, PHP 8.1 or later within PHP 8 according to framework requirements, and BaconQrCode 2 and 3.

## 1.0.0 - 2026-10-10

### Added

- Introduced label design and validation with fields and literal text.
- Added configurable catalogs for formats, paper sizes and fields.
- Added data resolution from final values, supplied records and databases, with transformers and batch processing.
- Added HTML rendering for browser previews and printing.
- Added SVG QR codes as a field representation.
- Added an optional HTTP API for formats, catalogs, validation and previews.

#### Compatibility

- PHP 8.1 or later within PHP 8, subject to the requirements of each supported framework version.
- Laravel 10.48+, 11 and 12.
- BaconQrCode 2 and 3.

#### Usage notes

- Geometry uses centimeters and typography uses points.
- The API is disabled by default.
- The application manages authentication and authorization.
- The renderer does not expand copies automatically.
- The package does not include a visual interface, PDF generation or direct printing.

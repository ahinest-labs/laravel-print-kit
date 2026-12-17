# Laravel Print Kit

[![Laravel 10.x](https://img.shields.io/badge/Laravel-10.x-red.svg)](https://laravel.com/docs/10.x)
[![Laravel 11.x](https://img.shields.io/badge/Laravel-11.x-red.svg)](https://laravel.com/docs/11.x)
[![Laravel 12.x](https://img.shields.io/badge/Laravel-12.x-red.svg)](https://laravel.com/docs/12.x)
[![Laravel 13.x](https://img.shields.io/badge/Laravel-13.x-red.svg)](https://laravel.com/docs/13.x)

[![CI](https://github.com/ahinest-labs/laravel-print-kit/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/ahinest-labs/laravel-print-kit/actions/workflows/tests.yml)
[![Latest stable version](https://img.shields.io/packagist/v/ahinest/laravel-print-kit)](https://packagist.org/packages/ahinest/laravel-print-kit)
[![Total downloads](https://img.shields.io/packagist/dt/ahinest/laravel-print-kit)](https://packagist.org/packages/ahinest/laravel-print-kit)
[![License](https://img.shields.io/github/license/ahinest-labs/laravel-print-kit)](https://github.com/ahinest-labs/laravel-print-kit/blob/main/LICENSE)

## User guide

[![English](https://img.shields.io/badge/lang-en-red.svg)](README.md)
[![Español](https://img.shields.io/badge/lang-es-yellow.svg)](README.es.md)

Laravel Print Kit (`ahinest/laravel-print-kit`, MIT) lets you design labels with physical dimensions and generate HTML for browser previews and printing. Package classes use the `Ahinest\LaravelPrintKit` namespace.

## Features

- [Configure storage](#configuration) for formats, paper sizes and fields.
- [Design and validate labels](#usage-and-examples) with literal text and dynamic fields.
- [Resolve data](#data-resolution) from final values, records or batch queries.
- [Generate HTML](#html-rendering-and-preview) with escaped text and [QR codes](#qr-code-fields).
- [Customize models, columns and transformations](#customization).
- [Integrate a designer through the optional HTTP API](#designer-http-api).

The package does not include a visual interface, PDF generation or direct printing.

## Requirements and compatibility

Composer requires PHP `^8.1` and Illuminate `^10.48 || ^11.0 || ^12.0 || ^13.0`.
Laravel 11 and 12 require at least PHP 8.2. Laravel 13 requires PHP 8.3 or later.
The package leaves `config.platform.php` unset. The formatter depends directly on
`brick/math ^0.12 || ^0.13 || ^0.14` to preserve decimal string precision.
Laravel 13 and this package both support Brick Math `^0.14.2`.

Laravel 10.48 is the minimum for the JSON queries used with SQLite.

The package requires `ext-xmlwriter`. BaconQrCode requires `iconv`. Supported BaconQrCode versions are `^2.0.8 || ^3.0.3`.

| Laravel | Minimum PHP | PHP in GitHub Actions | Testbench | PHPUnit in CI |
| --- | --- | --- | --- | --- |
| 10.x (from 10.48) | 8.1 | 8.1, 8.2, 8.3 | 8 | 10.5 |
| 11.x | 8.2 | 8.2, 8.3, 8.4 | 9 | 11.5 |
| 12.x | 8.2 | 8.2, 8.3, 8.4, 8.5 | 10 | 11.5 |
| 13.x | 8.3 | 8.3, 8.4, 8.5 | 11 | `^12.5.8` |

The PHP ranges were checked against the [Laravel release notes](https://laravel.com/docs/13.x/releases)
and the [Testbench compatibility table](https://packages.tools/testbench#version-compatibility).
Package compatibility does not extend framework maintenance. Applications should
install the latest security patches available for their framework branch.
Unmaintained branches have no guarantee of further patches.

## Installation

Laravel automatically discovers `PrintKitServiceProvider`. Migrations are published
on request. The provider never loads or runs them automatically. For existing tables,
publish only the configuration and manage the schema yourself.

For a new installation with the default tables, run these commands from your Laravel application.

```bash
composer require ahinest/laravel-print-kit
php artisan vendor:publish --tag=print-kit-config
php artisan vendor:publish --tag=print-kit-migrations
php artisan migrate
```

### Local installation

To install from a local checkout, add this `path` repository to the application's `composer.json`.

```json
{
  "repositories": [
    {"type": "path", "url": "../laravel-print-kit", "options": {"symlink": true}}
  ],
  "require": {"ahinest/laravel-print-kit": "@dev"}
}
```

Then run `composer update ahinest/laravel-print-kit` in that application.

## Configuration

After migrating, configure the application's registries. The published configuration
starts with `drivers => []`, `systems => []` and `categories => []`.
The provider boots with empty registries. Register a source before resolving data from it.

Add these entries to the array in `config/print-kit.php` to follow the examples in this guide. The names and values are specific to the example application.

```php
'drivers' => [
    'inventory' => ['label' => 'Inventario', 'description' => 'Origen de ejemplo.'],
],
'systems' => [
    'INV' => [
        'label' => 'Inventario', 'description' => 'Sistema de ejemplo.',
        'table' => 'products', 'key' => 'sku', 'categories' => ['ET'],
    ],
],
'categories' => [
    'ET' => ['label' => 'Etiquetas', 'description' => 'Formatos de etiquetas.'],
],
'defaults' => [
    'fields' => ['driver' => 'inventory', 'system' => 'INV'],
    'formats' => ['system' => 'INV'],
],
```

These application defaults are optional. You can also specify `driver` and `system`
when creating models. The `inventory` connection must exist in `config/database.php`
when using DatabaseDataResolver. ProvidedValues needs no registries and ProvidedRecord
does not open the source. `ET` identifies the label category independently of the business system.

### Connection, system and category registries

This example for `config/print-kit.php` uses application-specific connection, system,
table and key names. You can choose your own. ET identifies the currently supported label type.

```php
'drivers' => [
    'warehouse' => ['label' => 'Almacén', 'description' => 'Origen secundario de ejemplo.'],
    'inventory' => ['label' => 'Inventario', 'description' => 'Origen principal de ejemplo.'],
],
'systems' => [
    'INV' => [
        'label' => 'Inventario',
        'description' => 'Productos y existencias.',
        'table' => 'products',
        'key' => 'sku',
        'categories' => ['ET'],
    ],
],
'categories' => [
    'ET' => ['label' => 'Etiquetas', 'description' => 'Impresión de etiquetas.'],
],
```

Driver identifiers are Laravel connection names chosen by the application. A SQL Server
connection can be called `sqlsrv`, `inventory` or any other configured name.
Database mode requires these connections in `config/database.php`.
ProvidedRecord only requires DriverRegistry to allow them and never opens them.
SystemRegistry never contains a driver. INV uses the same table and key with
both warehouse and inventory. Set the catalog connection independently using
`print-kit.database.connection`.

Explicit drivers, systems, categories and transformers sections replace their
entire defaults, even when empty. Column maps and model defaults still merge partially.

```php
use Ahinest\LaravelPrintKit\Data\Registries\DriverRegistry;
use Ahinest\LaravelPrintKit\Data\Registries\SystemRegistry;
use Ahinest\LaravelPrintKit\Data\Registries\CategoryRegistry;

$drivers = app(DriverRegistry::class)->all(); // Map keyed by code.
$option = $drivers['warehouse']->toArray();       // value, label, description.
$system = app(SystemRegistry::class)->get('INV');
$table = $system->table;
$key = $system->key;
$categories = app(CategoryRegistry::class)->all();
```

All three registries validate their entire configuration. System codes contain
three uppercase ASCII letters or digits and start with a letter. Category codes
use the same rule with two characters. Drivers accept 1 to 100 letters, digits,
hyphens or underscores. Both a nonempty label and a string description are required.
Table and key names must be simple identifiers of up to 128 characters, without
schema qualifiers, dots, expressions or SQL. Register every category used by a system.
Registries allow additional categories, although the label service currently resolves only ET.

### Persistence and defaults

All default tables have an auto-incrementing BIGINT `id` and nullable
`created_at` / `updated_at` timestamps managed by Eloquent.

| Table | Fields and defaults |
| --- | --- |
| print_fields | Model requires driver and system, category=ET or `*`, required placeholder (100), required display_name (255), nullable description, data_type=C (32), usable_in_detail=false, required associated_field (128) |
| print_paper_sizes | Required name (255), nullable description, positive width and height in cm as DECIMAL(10,4), is_active=true |
| print_formats | Required UNIQUE code (100), required name (255), copies=1, preview=true, nullable printer (255), required paper_size_id FK, orientation=V, model requires system, category=ET, version=1, empty schema 1 design in detail, four zeros in margins, use_default_printer=false, disabled=false, nullable parameters |

`system` is CHAR(3), `orientation` is CHAR(1) and `category` is CHAR(2) on formats.
PrintField uses VARCHAR(2) for category to store `*` without padding.
`driver` is VARCHAR(100). Descriptions are nullable TEXT.
Copies and version are integers from 1 to 2147483647.
Paper dimensions range from 0.0001 to 999999.9999 cm.
The JSON columns are `detail`, `margins` and `parameters`.

Indexes include UNIQUE `print_fields(driver, system, category, placeholder)`,
`print_fields(system, category)` and `print_formats(system, category, disabled)`.
The paper size foreign key prevents deletion while formats reference the size.
The catalog accepts custom sizes and requires no seed data.

Eloquent applies the following casts.

- PrintField casts usable_in_detail to boolean.
- PaperSize returns width/height as decimal:4 strings and casts is_active to boolean.
- PrintFormat casts copies/version to integers, preview/use_default_printer/disabled
  to booleans and detail/margins/parameters to arrays. NULL in parameters stays NULL.

`preview` and `copies` are format metadata. The application decides how to use them
and when to expand copies. The renderer never multiplies labels. Saving a printer
or setting preview=false does not trigger printing.
Models supply JSON defaults without database-specific SQL defaults.
Low-level SQL writes must supply all non-nullable JSON columns.

## Usage and examples

### Create and save a label

Run this code in a bootstrapped Laravel application after migrating and setting the `inventory` and `INV` defaults from the configuration example. Start with a catalog that does not yet contain the format code or field definition.

```php
use Ahinest\LaravelPrintKit\Design\LabelDesign;
use Ahinest\LaravelPrintKit\Models\PaperSize;
use Ahinest\LaravelPrintKit\Models\PrintField;
use Ahinest\LaravelPrintKit\Models\PrintFormat;

$paper = PaperSize::create([
    'name' => 'Etiqueta 5x3', 'width' => '5.00', 'height' => '3.00',
]);

PrintField::create([
    'placeholder' => 'DESCRIPTION',
    'display_name' => 'Descripción',
    'associated_field' => 'description',
    'usable_in_detail' => true,
]);

$format = PrintFormat::create([
    'code' => 'INVETQ00', 'name' => 'Etiqueta pequeña', 'paper_size_id' => $paper->id,
]);

$design = LabelDesign::fromArray([
    'schema_version' => 1,
    'elements' => [[
        'id' => 'description-1', 'type' => 'field', 'field' => 'DESCRIPTION',
        'x' => '0.25', 'y' => '0.30', 'width' => '4.00', 'height' => '0.50',
        'style' => ['font_size' => 10, 'font_weight' => 'normal', 'text_align' => 'left'],
    ]],
]);

$format->setDesign($design)->save();
$format->paperSize;
$paper->formats;
```

This saves format `INVETQ00` with a 5 × 3 cm label and a `DESCRIPTION` field. The last two expressions access the format's paper size and the formats that use that size.

### Free-form label area

Category ET uses the whole sheet as a free-form area bounded by its margins.
There are no sections, headers, footers or repeating detail rows.
The origin (0, 0) is the top-left corner. The x coordinate increases to the right
and y increases downward.

`PrintFormat.detail` holds the complete design definition.

### JSON schema 1

```json
{
  "schema_version": 1,
  "elements": [
    {
      "id": "field-description",
      "type": "field",
      "field": "DESCRIPTION",
      "x": "0.2500",
      "y": "0.3000",
      "width": "4.0000",
      "height": "0.5000",
      "style": {
        "font_size": 10,
        "font_weight": "normal",
        "text_align": "left"
      }
    },
    {
      "id": "text-price",
      "type": "text",
      "text": "Precio Bs.",
      "x": "0.2500",
      "y": "1.2000",
      "width": "1.5000",
      "height": "0.4000"
    }
  ]
}
```

The following rules define the structure.

- `schema_version` must be the integer 1. `elements` is an ordered list that may
  be empty. The last element appears on top. There is no z_index.
- Every element requires id, type, x, y, width, height and its type-specific content.
- Each id must be a nonempty UTF-8 string of up to 128 bytes, unique within the design.
  UUIDs are valid and optional.
- type=field requires `field`, a canonical placeholder of up to 100 characters
  with identifier syntax. It never refers to associated_field.
- type=text requires `text`, a literal UTF-8 string that may be empty.
  The renderer escapes the text and never interprets its contents as HTML.
- `style` and all its properties are optional. Only font_size, font_weight and
  text_align are allowed. Normalization omits an empty style.
- font_weight accepts normal or bold. text_align accepts left, center or right.
- The parser rejects unknown properties to prevent silent data loss. Schema 1
  may gain optional properties as the parser evolves. Older consumers will
  need updates to use them.

#### Units and precision

Paper dimensions, x, y, width, height and margins use **centimeters**.
The typographic property **style.font_size uses points (pt)**.
It requires a finite JSON number strictly greater than zero, such as 10 or 10.5.
Strings, booleans and NULL are invalid.

Geometric measurements accept nonnegative integers, finite numbers or decimal
strings with up to four decimal places. Prefer strings such as `"0.25"`.
The canonical serialized form is `"0.2500"`.
The parser rejects scientific notation in strings, signs, decimal commas and
excess precision without rounding. Each measurement has a maximum of 999999.9999.
x and y may be zero. Width and height must be strictly positive.

Decimal uses a fixed scale and adds decimal strings to avoid errors such as
`0.1 + 0.2 > 0.3` without requiring numeric extensions or 64-bit integers.
Measurements are never converted to pixels, points, dots or printer units.

#### Two independent versions

- `PrintFormat.version` tracks the stored format revision and starts at 1.
- `detail.schema_version` identifies the JSON contract version and starts at 1.

Revision 7 can use schema 1. Revisions do not increment automatically.
There is no automatic migration between schema versions.

### Domain classes and API

The `Ahinest\LaravelPrintKit\Design` namespace contains these classes.

| Class | Responsibility |
| --- | --- |
| LabelDesign | Immutable document and element order |
| DesignElement | Factory and shared box properties |
| FieldElement | Placeholder reference |
| TextElement | Literal text |
| ElementStyle | Optional typography settings |
| Decimal | Four-decimal measurements and exact sums |
| LabelDesignValidator | Format, paper and catalog rules |
| InvalidDesign | Error with a property path and an errors() method |

Use the `$format` model from the previous example to add a caption to the design.

```php
use Ahinest\LaravelPrintKit\Design\LabelDesign;
use Ahinest\LaravelPrintKit\Design\TextElement;

$design = LabelDesign::fromArray($format->detail);
$design->elements();
$design->toArray();
$design->validateFor($format);

$text = TextElement::fromArray([
    'id' => 'price-caption',
    'type' => 'text',
    'text' => 'Precio Bs.',
    'x' => '0.25', 'y' => '1.20',
    'width' => '1.50', 'height' => '0.40',
    'style' => ['font_size' => 10],
]);

$changed = $design->withElement($text);
$format->setDesign($changed)->save();
```

`LabelDesign::empty()` creates a valid empty design.
`withElement()` appends an element and rejects duplicate IDs.
`replaceElement()` replaces an existing ID in place.
`withoutElement()` removes an existing ID.
`reorder()` requires the complete list of IDs without duplicates.
Each operation returns a new instance, leaving the original design unchanged.
None saves to the database automatically.

Factories ensure a valid structure without querying the database.
`validateFor()` requires a bootstrapped Laravel application. You can also
inject `LabelDesignValidator` and call `validate($design, $format)`.

### Contextual validation and saving

The validator checks the following conditions.

1. An ET format, a three-character system, V/H orientation and an existing paper size.
2. V keeps width and height. H swaps the effective dimensions.
3. All four margins are nonnegative and leave a positive printable area.
   They apply along the effective axes after orientation.
4. x ≥ left, y ≥ top, x + width + right ≤ effective width and
   y + height + bottom ≤ effective height. Exact boundaries are valid.
5. Each field has an effective definition with usable_in_detail=true for the
   same system. Within each driver, ET takes precedence over `*`. One available
   driver suffices to validate the template, which does not specify a connection.
   Data resolution later requires availability on the selected driver.
   Several boxes with different IDs may reuse a placeholder.

The validator queries the paper size once. For designs with fields, it queries
the set of enabled placeholders. It respects configured classes, tables, aliases,
scopes and connections. It never relies on a previously loaded paperSize relation
or opens the connection in PrintField.driver.

`PrintFormat::setDesign()` validates before assignment.
`PrintFormat::save()` revalidates the entire design and its context.
Direct assignment to detail also invokes the structural parser.
Load the full model before editing. A projection missing detail cannot be saved as a valid format.

Query-level bulk updates to detail, paper_size_id, orientation, margins, system
or category are rejected, including JSON paths and physical column names.
Use `$format->update([...])` or `setDesign()->save()` on an instance.
Bulk updates to other attributes retain casts and validation.

Validation checks a snapshot of the catalog. Later changes to a paper size or
field can invalidate existing designs. Revalidate them before rendering.
There is no global locking or automatic propagation. As in Eloquent, raw SQL,
toBase(), getQuery() and bulk INSERT operations bypass validation and events.
Avoid using them as domain write APIs.

### Data resolution

The `LabelDesign` template stores only geometry, style and declarative content.
`ResolvedLabel` represents one immutable result. Serialization adds `value` only
to field elements. The result is never saved in Eloquent and leaves `PrintFormat.detail`
unchanged. Element order, literal text and boxes remain intact.

Geometry still uses centimeters. The typographic exception, `style.font_size`,
is a strictly positive finite number in points (pt).

#### PrintField catalog

```php
use Ahinest\LaravelPrintKit\Models\PrintField;

PrintField::create([
    'driver' => 'inventory',
    'system' => 'INV',
    'category' => '*',
    'placeholder' => 'DESCRIPTION',
    'display_name' => 'Descripción',
    'associated_field' => 'description',
    'data_type' => 'C',
    'usable_in_detail' => true,
]);
PrintField::create([
    'driver' => 'inventory',
    'system' => 'INV',
    'category' => 'ET',
    'placeholder' => 'PRICE',
    'display_name' => 'Precio',
    'associated_field' => 'price',
    'data_type' => 'D,2',
    'usable_in_detail' => true,
]);
```

The initial migration adds UNIQUE(driver, system, category, placeholder)
under the name `print_fields_identity_unique`. Category uses VARCHAR(2) to
avoid CHAR padding on `*`.

Within a driver and system, the exact category always takes precedence over `*`.
A disabled exact definition prevents fallback to the wildcard.
Neither driver nor system accepts `*`. Different drivers may define the same
placeholder. Resolution uses exact comparisons even with a case-insensitive
catalog collation. The database index may impose additional uniqueness rules
depending on its collation.

```php
use Ahinest\LaravelPrintKit\Data\PrintFieldResolver;

$catalog = app(PrintFieldResolver::class);
$field = $catalog->resolve('inventory', 'INV', 'ET', 'DESCRIPTION');
$fields = $catalog->resolveMany('inventory', 'INV', 'ET', ['DESCRIPTION', 'PRICE']);
$options = $catalog->fieldsFor('inventory', 'INV', 'ET');
```

The plural methods return maps keyed by placeholder. fieldsFor removes duplicates
by precedence and retains the usable_in_detail flag for selectors.
Label resolution requires that flag to be true.
ModelResolver respects configured models, tables, aliases, scopes and the storage
connection. A catalog model without an explicit connection inherits the format's
connection. For direct use, resolveMany accepts an optional storageConnection.
Duplicate identities in external tables without a UNIQUE constraint raise a domain
exception. The index is still necessary to protect concurrent writes.

#### Types, NULL and decimals

`DataType::parse($code)` exposes kind and nullable decimalPlaces.
The model, configuration and migration all default to C.

| Code | Behavior |
| --- | --- |
| C | Converts a scalar to text. NULL becomes an empty string, true becomes "1" and false becomes "". |
| N | Returns a normalized decimal string without trailing fractional zeros. |
| D | Returns a decimal string without imposing a scale, preserving fractional zeros from the input. |
| D,n | Returns exactly n decimal places, where n is an integer from 0 through 18. |
| T | Requires a transformer. Its final result bypasses the formatter. |

N, D and D,n reject NULL, booleans, arrays and objects. Numeric strings may have
a sign and decimal point, with up to 1024 characters. Locale-specific separators
and exponential notation are invalid. C rejects objects and arrays and does not
invoke Stringable conversions. Final values, including T and ProvidedValues, must
be finite scalars, UTF-8 text or NULL. A missing key differs from a key set to NULL.

D,n uses HALF_UP, rounding ties away from zero. With D,2, 125.555 becomes "125.56",
-125.555 becomes "-125.56" and 125 becomes "125.00". The formatter adds no currency
or thousands separators. Arithmetic uses brick/math without converting decimal
strings to float. Finite floats are accepted for convenience but may already have
lost precision. Use strings for exact amounts. The design's Decimal class handles
geometry independently.

#### Three resolution modes

These examples assume a `PRODUCT_LABEL` format with `DESCRIPTION` and `PRICE`, the preceding catalog and, for source queries, an `inventory` connection containing the listed products. These examples are independent of the `INVETQ00` format.

```php
use Ahinest\LaravelPrintKit\Data\LabelResolver;
use Ahinest\LaravelPrintKit\Models\PrintFormat;

$format = PrintFormat::where('code', 'PRODUCT_LABEL')->firstOrFail();
$resolver = app(LabelResolver::class);

// Final canonical values require no queries after loading the format.
$fromValues = $resolver->resolveWithValues(
    format: $format,
    values: ['DESCRIPTION' => 'Martillo profesional', 'PRICE' => 'Bs. 125,50'],
);

// A supplied record needs one catalog query and no source queries.
$product = ['sku' => 'P001', 'description' => 'Martillo profesional', 'price' => '125.5'];
$fromRecord = $resolver->resolveWithRecord(
    format: $format,
    driver: 'inventory',
    record: $product,
);
// PRICE => "125.50"

// Fetch the full record from inventory.products by sku = P001.
$fromDatabase = $resolver->resolveByKey(
    format: $format,
    driver: 'inventory',
    key: 'P001',
);

// Query unique keys and restore the original order, including duplicates.
$labels = $resolver->resolveByKeys(
    format: $format,
    driver: 'inventory',
    keys: ['P003', 'P001', 'P003'],
);
foreach ($labels as $label) {
    $payload = $label->toArray();
    $requestedKey = $label->context->key;
}
```

ProvidedValuesResolver checks presence and final values without using configuration
registries, the catalog, associated_field, transformers or the formatter.
It ignores extra keys the design does not use. Explicit NULL values are preserved.
A missing placeholder raises MissingProvidedValue.

ProvidedRecordResolver uses RecordAccessor for arrays, public object properties,
ArrayAccess and Eloquent attributes. It preserves NULL when the attribute exists.
ArrayAccess must distinguish presence through offsetExists. If it uses isset and
hides NULL, wrap the record in an array or ArrayObject.
Eloquent does not load relationships. Application accessors, scopes and transformers
are trusted code and may run their own queries.

DatabaseDataResolver validates the driver before opening a connection.
It fetches complete records with `SELECT *` because transformers may need other
columns. Keys must form a list of nonempty strings or integers. An integer and
its canonical decimal string are equivalent, such as 0 and "0".
Database keys must match the requested keys exactly. Resolution does not normalize
case, spaces or leading zeros according to collation. The configured key must
identify a unique record.

A missing key prevents partial results. RecordNotFound exposes system, driver,
keyField and keyValue. Its message omits keyValue to reduce accidental disclosure
in logs. A nonunique source key raises InvalidResolvedValue.

| Mode | Catalog queries | Source queries |
| --- | --- | --- |
| ProvidedValues | 0 | 0 |
| ProvidedRecord | 1 for all placeholders | 0 |
| Database, single key | 1 | 1 |
| Database, list | 1 | ceil(unique keys / 500) |
| Database, empty list | 0 | 0 |

Designs without dynamic fields skip the catalog query. Batches use whereIn with
up to 500 keys per chunk to limit parameters. There is no global cache.
Metadata is prepared once per call or batch. Counts exclude loading the format
and queries added by application code.

Resolution checks the design structure without fetching paper or margins again.
Full geometric validation takes place in `design()->validateFor($format)` and on
format save. Explicitly revalidate designs after paper changes. Resolvers accept
`Model & Contracts\PrintKitModel`, including custom implementations.

#### Exceptions and current limitations

`Data\Exceptions` distinguishes UnknownDriver, UnknownSystem, UnknownCategory,
InvalidRegistryConfiguration, PrintFieldNotFound, DuplicatePrintFieldDefinition,
InvalidDataType, RecordNotFound, MissingProvidedValue, AssociatedFieldNotFound,
TransformerNotFound and InvalidResolvedValue. Connection and SQL engine errors
retain their Laravel exceptions. Transformer errors propagate to the caller.

The package does not implement tenant filters, JOINs, SQL formulas, HTTP
authorization, persistent caching or distributed transactions between catalog
and source. Rendering is a separate step. Batch results stay in memory.
Transformers should be deterministic and leave records unchanged. The package
cannot prevent side effects in application-supplied code.

### HTML rendering and preview

The pipeline separates `resolve → ResolvedLabel → render → RenderedDocument`.
Renderers never query PrintField, drivers or records, or run transformers or
DataTypeFormatter. The package publishes no Blade views.

#### Using one format and one label

This example uses the `PRODUCT_LABEL` format and product `P001` from the resolution section.

```php
use Ahinest\LaravelPrintKit\Data\LabelResolver;
use Ahinest\LaravelPrintKit\Rendering\LabelRenderService;
use Ahinest\LaravelPrintKit\Models\PrintFormat;

$format = PrintFormat::with('paperSize')
    ->where('code', 'PRODUCT_LABEL')
    ->firstOrFail();

$resolved = app(LabelResolver::class)->resolveByKey(
    format: $format,
    driver: 'inventory',
    key: 'P001',
);

$service = app(LabelRenderService::class);
$fragment = $service->render(format: $format, label: $resolved);
$document = $service->renderDocument(format: $format, label: $resolved);

$html = $document->html();
$metadata = $document->toArray();
// html, count, width, height, unit=cm, mediaType=text/html, charset=utf-8.
```

You can also resolve from final values or a supplied record.
RenderedLabel provides html(), effective width and height, orientation and margins.
RenderedLabel and RenderedDocument are immutable and JSON-serializable.
They accept package objects as input and reject raw HTML.
Rendering neither modifies nor persists ResolvedLabel or PrintFormat.

#### Collections

```php
$resolved = app(LabelResolver::class)->resolveByKeys(
    format: $format,
    driver: 'inventory',
    keys: ['P003', 'P001', 'P002', 'P001'],
);
$document = $service->renderCollection(format: $format, labels: $resolved);
$html = $document->html(); // Four labels in the same order.
```

The service prepares a single physical context for the entire collection.
Each input produces one label without automatically expanding PrintFormat.copies.
An empty collection produces an empty body with count=0 and retains the context's
dimensions. A browser might still print a sheet if asked to print an empty
document. The package never initiates printing automatically.

#### Explicit context and standalone rendering

LabelRenderContext contains the expected design, system, category, effective
Decimal dimensions, orientation and canonical margins in cm. It holds no Eloquent objects.

Here `$resolvedLabel` is one resolved label and `$resolvedLabels` is a collection compatible with `$format`. The Eloquent alternative requires Laravel.

```php
use Ahinest\LaravelPrintKit\Rendering\LabelRenderContext;
use Ahinest\LaravelPrintKit\Rendering\LabelRenderContextFactory;
use Ahinest\LaravelPrintKit\Rendering\LabelHtmlRenderer;
use Ahinest\LaravelPrintKit\Rendering\HtmlDocumentRenderer;

// Explicit dimensions require no queries or Laravel bootstrap.
$context = new LabelRenderContext(
    design: $resolvedLabel->design,
    paperWidth: '5',
    paperHeight: '3',
    orientation: 'V',
    margins: ['top' => '0.2', 'right' => '0.2', 'bottom' => '0.2', 'left' => '0.2'],
    system: 'INV',
    category: 'ET',
);
$fragment = (new LabelHtmlRenderer)->render($context, $resolvedLabel);
$document = (new HtmlDocumentRenderer)->render($fragment);

// With Eloquent, the factory prepares the context once.
$context = app(LabelRenderContextFactory::class)->create($format);
// If the paper size model is already available, pass it explicitly.
// $context = app(LabelRenderContextFactory::class)->create($format, $paper);

$renderer = new LabelHtmlRenderer;
$fragments = [];
foreach ($resolvedLabels as $label) {
    $fragments[] = $renderer->render($context, $label);
}
$document = (new HtmlDocumentRenderer)->render($fragments, $context);
```

The factory uses ModelResolver, replaceable models, aliases, scopes and the
package connection. A paper size with no explicit connection inherits the format's.
The factory reuses a loaded paperSize relation or a supplied paper size after
checking the configured class, contract, ID and connection. If neither is available,
it queries the paper size once. It never writes to the supplied format or implicitly
loads relations onto it. A loaded null or incompatible relation raises an error.
Reload it explicitly. The factory trusts a loaded paper size as a snapshot.
Refresh the model if the database or scopes change.

LabelGeometry shares physical rules with LabelDesignValidator, including positive
dimensions, valid margins and boxes within the printable area. It avoids repeating
catalog validation. The context validates geometry. The renderer checks that the
canonical design, system and category match the resolved label. This detects design
changes since resolution. ResolvedLabel does not retain the original format or paper
ID, so two formats with identical designs and logical contexts are indistinguishable.
The explicit physical context governs rendering.

#### Measurements, orientation and margins

Geometry uses **cm** without conversion to px, mm, dots or PDF points. Decimal
retains four decimal places, as in `left:0.2000cm`. Only font_size uses **pt**
and requires a positive number. V preserves the paper dimensions and H swaps
width and height. Elements do not rotate.

Margins act as constraints and metadata. Coordinates already start at the paper
corner, so `left:0.2000cm` stays at 0.2 cm even when margin.left is 0.2.
Margins add no padding or offset. The container uses `position:relative`, the
effective physical size and `overflow:hidden`. Each element is a
`position:absolute` box with `box-sizing:border-box`.

#### Visual defaults and content

| Rendering property | Default |
| --- | --- |
| font-size | 10pt |
| font-weight | normal |
| text-align | left |
| font-family | sans-serif |
| line-height | 1.2 |
| Vertical alignment | Top, normal flow inside the box |
| white-space | normal |
| overflow-wrap / word-break | break-word / normal |
| overflow | hidden |

Supported design styles override size, weight and alignment. Defaults apply only
to the HTML and leave stored JSON unchanged. There are no borders, backgrounds,
grids, shadows or debugging decorations. Content beyond the box height is clipped
and long words may wrap. Scrolling, shrink-to-fit, automatic font sizing, ellipses
and configurable vertical alignment are unavailable.

The renderer preserves text and numeric formatting, normalizing only for HTML.
NULL leaves the box empty. Final booleans true and false produce "1" and "0".
If the C formatter already returned "", the string stays empty.
Rendering applies no business logic.

HtmlEscaper centrally escapes all dynamic text and attributes, including
TextElement.text, final values and IDs. Entities such as `"&lt;b&gt;"` remain
literal text and receive no special trust. Data values cannot supply arbitrary
styles or attributes. UTF-8 is preserved. HTML keeps spaces and line breaks
in the text. The browser visually collapses them under `white-space:normal`
without changing the stored or resolved value.

#### Document, print CSS and pages

Fragments use the structural classes print-kit-label and print-kit-element.
All required styles, including geometry, are inline. No external CSS, JavaScript,
Blade or HTTP response is required. The document adds a DOCTYPE, html/head/body
and a UTF-8 meta charset.

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <style>
    @page { size: 5.0000cm 3.0000cm; margin: 0; }
    html, body { margin: 0; padding: 0; }
    @media print {
      .print-kit-label { break-after: page; page-break-after: always; }
      .print-kit-label:last-child { break-after: auto; page-break-after: auto; }
    }
  </style>
</head>
<body>
  <div class="print-kit-label"
       style="position:relative;box-sizing:border-box;width:5.0000cm;height:3.0000cm;overflow:hidden;">
    <div class="print-kit-element"
         style="position:absolute;left:0.2000cm;top:0.3000cm;width:4.6000cm;height:0.8000cm;font-size:10pt;">
      Martillo profesional
    </div>
  </div>
</body>
</html>
```

This example is simplified. Actual output includes resets and defaults.
`@page` uses the effective dimensions independently of portrait or landscape
settings, with `margin:0` to avoid double margins. The break-inside and
page-break-inside rules keep each label together. Page breaks apply during
printing. The last label disables them to avoid forcing an extra sheet.
On screen, labels stack at their physical CSS sizes without additional UI.

HtmlDocumentRenderer accepts a RenderedLabel or an ordered list of those objects.
It rejects different effective dimensions, raw HTML and unordered maps.
An empty list requires an explicit LabelRenderContext. Mixed paper sizes are
unsupported. The specific exceptions are InvalidRenderContext,
UnsupportedRenderCategory and IncompatibleRenderedLabels under `Rendering\Exceptions`.

#### Query counts and scope

| Call | Paper queries | Field catalog / source / transformers |
| --- | --- | --- |
| Standalone renderers with context | 0 | 0 |
| Service with paperSize loaded | 0 | 0 |
| Service without loaded paper size | 1 per call, including a full collection | 0 |
| Factory with explicit paper size | 0 | 0 |

Counts exclude prior model loading and queries from custom accessors or scopes.
There is no global cache. You can use the renderer in commands, jobs, tests and controllers.

Inline resets protect the fragment's geometry and primary typography without
resetting the entire site. External CSS with `!important` or other application
rules can still override them. For full document control, use HtmlDocumentRenderer
output without additional CSS. The application's CSP must allow inline renderer styles.

Requested CSS sizes cannot guarantee physical calibration across browsers and
printers. Print on matching paper at 100% scale, with browser headers, footers
and automatic adjustments disabled. The package does not automate the print dialog
or check hardware or drivers. It has no designer, UI iframe or modal, PDF support,
headless Chrome, direct printing, barcodes, configurable fonts or graphics.

The reproducible [examples/render-label.php](examples/render-label.php) script
generates a three-label document without Laravel or a database.

```bash
php examples/render-label.php examples/label-preview.html
```

The [examples/label-preview.html](examples/label-preview.html) output shows plain
text, escaped HTML and Unicode. It runs no scripts and never calls print().

### QR code fields

Each field occurrence selects its representation through `render_as`.
The `PrintField` catalog, `DataType` and resolvers remain responsible for
producing the final value. One placeholder can appear as both text and a QR code.

```json
{
  "schema_version": 1,
  "elements": [
    {"id":"product-text","type":"field","field":"PRODUCT","x":0,"y":0,"width":4,"height":1},
    {"id":"product-qr","type":"field","field":"PRODUCT","render_as":"qr","x":0,"y":1,"width":4,"height":2}
  ]
}
```

Only lowercase `text` and `qr` are valid. Omitting the property selects text.
Canonical serialization omits `render_as: text` and retains `render_as: qr`.
Existing designs need no migration. `TextElement` rejects this property.
The immutable API supports `$qr = $field->withRenderAs('qr')` and
`$text = $qr->withRenderAs('text')`. Inspect the representation with `renderAs()`.
The `schema_version` stays unchanged.

The renderer generates SVG in memory with BaconQrCode (`^2.0.8 || ^3.0.3`) and
uses an `img` with `data:image/svg+xml;base64,...` and `alt=""`.
It needs XMLWriter and iconv (required by BaconQrCode), without GD, Imagick,
temporary files or external services. The package retains PHP `^8.1`.
Version 2 support allows integration with applications that already require it.

The code uses black on white, UTF-8, error correction level M and a four-module
white quiet zone. It fits a centered square with side `min(width, height)`
without stretching. Coordinates and dimensions remain in centimeters.
Changing representation retains `style`. QR codes ignore typography.
`style.font_size` remains a positive number in points (pt).

Encoding uses the final `ResolvedLabel` value without `trim`, numeric coercion
or a second transformation. It preserves `001-012`, `001234` and whitespace.
For example, `D,2` encodes `125.50` after resolution.
`null` and `''` leave the box empty. Zero generates a QR code.
Booleans follow the text renderer's conversions, `true` → `1` and `false` → `0`.

The SVG contains only library-generated geometry. Field content never enters
the document as raw HTML or SVG. Values exceeding QR capacity or invalid UTF-8
raise `QrCodeGenerationFailed` with the ID and placeholder, excluding the content
and underlying exception. Previews return 422 with a safe message in
`errors["format.fields"]`.

Draft and saved previews use the same renderer as Database mode. QR codes add
no queries. Manual values never query the source and repeated placeholders
resolve once per record. `ProvidedValuesResolver` runs zero queries.
`ProvidedRecordResolver` may read the internal catalog without querying the record source.

Physical readability depends on size, data density, printer and scanner.
Very small codes may be unreadable.

Under a restrictive CSP, `img-src` must allow `data:` to display QR codes.
Adjust that directive where the document is rendered and keep the global policy enabled.

## Customization

### Configurable tables, models and columns

The configuration contains `models`, `tables`, `columns`, `defaults` and
`database.connection`. The provider merges partial maps recursively.

```php
return [
    'database' => ['connection' => null],
    'tables' => ['fields' => 'campos_impresion'],
    'columns' => [
        'fields' => [
            'placeholder' => 'comodin',
            'display_name' => 'nombre',
            'description' => 'descripcion',
            'usable_in_detail' => 'en_detalle',
        ],
    ],
];
```

The entities are fields/formats/paper_sizes. Their class keys are field/format/paper_size.
Set configuration before creating models and keep the map unchanged for the
lifetime of an instance.

Set the storage connection globally or through `on()` / `setConnection()`.
The data source driver is independent of this connection.
Changing defaults affects models and leaves installed SQL defaults unchanged.
The initial migrations retain their compatibility SQL defaults (`mysql`, `INV`, `ET`).
These values register neither connections nor systems. Direct SQL writes should
provide driver and system explicitly. Models have no built-in application source
or system. The three original migrations always create the default schema.
Legacy tables must provide compatible columns, types, indexes and constraints.

### Canonical builders

`ColumnResolver` translates identifiers, `HasCanonicalColumns` hydrates canonical
attributes and `CanonicalQueryBuilder` translates queries and writes.
`CanonicalBuilder` applies casts to permitted bulk updates.
Casts, fillable, hidden, accessors, dirty/original state and serialization remain canonical.

Tests cover create/read/select/where/update/delete, get/first/value/pluck/cursor,
nested filters, whereIn/whereNull/whereBetween/whereColumn/whereDate, ordering,
aggregation, JSON, pagination and updateOrCreate. Renamed keys and timestamps,
lazy and eager loading, association, whereHas and withCount are also supported.

This example uses `PrintField` from `Ahinest\LaravelPrintKit\Models` and an existing catalog instance `$field` with the preceding aliases.

```php
PrintField::where('placeholder', 'DESCRIPTION')
    ->update(['description' => 'Descripción ampliada']);

$field->column('description'); // descripcion
$field->toArray();             // description, using the canonical name
```

Configured names must be simple identifiers. SQL, duplicate mappings and collisions
are rejected. Raw SQL, manual joins and table aliases require developer-supplied
physical identifiers and bound values. The adapter does not parse arbitrary SQL
or guarantee support for future macros.

For portable LIKE queries across all branches, use `where('campo', 'like', $pattern)`.
`whereLike()` uses the native API on Laravel 11, 12 and 13. On Laravel 10 it uses
LIKE according to the collation and rejects caseSensitive=true. A single capability
check prevents calling an unavailable method without branching on version numbers.

The Eloquent builder rejects `increment`, `decrement`, their Each variants and
`upsert`. Assign attributes and save, or use updateOrCreate. For concurrent writes,
add transactions and locks in your application where appropriate.

### Replacing models

The default models are extensible. Subclasses inherit defaults and validation.
The protected `$casts` property supports casts across all compatible branches,
including Laravel 10.

Resolve the configured class before querying it.

```php
$resolver = app(\Ahinest\LaravelPrintKit\Support\ModelResolver::class);
$query = $resolver->make('field')->newQuery();
```

Changing configuration does not redirect direct PHP calls such as PrintField::create().
Relationships and the validator use the resolver.

A complete replacement must extend Eloquent Model and implement
`Ahinest\LaravelPrintKit\Contracts\PrintKitModel` with printKitEntity() and column().
The `HasCanonicalColumns` trait provides a reusable adapter.
The replacement supplies casts, defaults, rules and save hooks. It can invoke
LabelDesignValidator explicitly without extending PrintFormat.

### Transformers

The contract is `Contracts\FieldTransformer`. Register classes in configuration
or code. Never store them in PrintField or the database.

For this example, load `FullNameTransformer` through the application's autoloader and include the `marca` attribute in the source record.

```php
use Ahinest\LaravelPrintKit\Contracts\FieldTransformer;
use Ahinest\LaravelPrintKit\Contracts\PrintKitModel;
use Ahinest\LaravelPrintKit\Data\ResolutionContext;
use Illuminate\Database\Eloquent\Model;

final class FullNameTransformer implements FieldTransformer
{
    public function transform(
        mixed $value,
        mixed $record,
        Model&PrintKitModel $field,
        ResolutionContext $context,
    ): mixed {
        $accessor = app(\Ahinest\LaravelPrintKit\Data\RecordAccessor::class);
        return $value.' - '.$accessor->get($record, 'marca');
    }
}
```

A transformer receives the associated_field value, the entire original record,
a copy of the definition and an immutable ResolutionContext with driver, system,
category, mode and a nullable key. ResolutionMode distinguishes the three modes.
ProvidedValues never invokes transformers. For C, N, D and D,n, transformers are
optional and run before formatting. T requires a transformer, which may receive
and return NULL.

```php
// Use class names in config/print-kit.php for config:cache compatibility.
'transformers' => [
    'drivers' => [
        'inventory' => ['INV' => ['ET' => ['DESCRIPTION' => FullNameTransformer::class]]],
    ],
    'systems' => [
        'INV' => ['*' => ['DESCRIPTION' => FullNameTransformer::class]],
    ],
],
```

```php
use Ahinest\LaravelPrintKit\Data\FieldTransformerRegistry;

app(FieldTransformerRegistry::class)->register(
    system: 'INV',
    category: 'ET',
    placeholder: 'DESCRIPTION',
    transformer: FullNameTransformer::class,
    driver: 'inventory', // Omit or pass NULL for a generic transformer.
);
```

Programmatic registration also accepts contract instances. The container resolves
classes, allowing dependency injection. Register them at application startup.
The registry is a singleton.

Lookup proceeds from (1) driver + system + exact category to (2) driver + system + `*`, (3) system + exact category and (4) system + `*`. Each level requires an exact
placeholder. Programmatic registration overrides configuration at the same level
and leaves precedence between levels unchanged. Neither driver nor system accepts `*`.

## Designer HTTP API

The API is disabled by default. Publish or update `config/print-kit.php`.
Choose the application's middleware before explicitly enabling the API.

```php
'api' => [
    'enabled' => true,
    'prefix' => 'print-kit',
    'middleware' => ['api'], // Add application authentication, authorization and rate limiting here.
    'per_page' => 25,
    'max_per_page' => 100,
],
```

The `api` middleware does not provide authentication by itself. Sanctum, Spatie
and sessions are optional. A prefix such as `internal/labels` is valid. You can
replace the entire middleware list, even with `[]`. The prefix never adds `/api`
automatically. The application controls permissions, CORS, CSRF, rate limits and CSP.
Session/web middleware enforces its own CSRF requirements.
Rebuild the application's configuration and route caches after configuration changes.
Turning off `enabled` prevents route registration. A runtime check also returns
404 if an old route cache still contains the enabled API.
The package neither publishes controllers nor runs migrations automatically.

### Routes and responses

Routes use the configured prefix. Add `print-kit.` to each name below.

| Method | Default route | Name | Success |
| --- | --- | --- | --- |
| GET | `/print-kit/formats` | `formats.index` | 200 paginated JSON |
| POST | `/print-kit/formats` | `formats.store` | 201 JSON detail |
| GET | `/print-kit/formats/{format}` | `formats.show` | 200 JSON detail |
| PUT | `/print-kit/formats/{format}` | `formats.update` | 200 JSON detail |
| DELETE | `/print-kit/formats/{format}` | `formats.destroy` | 204 empty body |
| GET | `/print-kit/options/drivers` | `options.drivers` | 200 JSON |
| GET | `/print-kit/options/systems` | `options.systems` | 200 JSON |
| GET | `/print-kit/options/categories` | `options.categories` | 200 JSON |
| GET | `/print-kit/options/paper-sizes` | `options.paper-sizes` | 200 JSON |
| GET | `/print-kit/options/fields` | `options.fields` | 200 JSON |
| POST | `/print-kit/design/validate` | `design.validate` | 200 `{"valid":true}` |
| POST | `/print-kit/preview` | `preview` | 200 full HTML |
| POST | `/print-kit/formats/{format}/preview` | `formats.preview` | 200 full HTML |

POST and PUT require `Content-Type: application/json` and a JSON object.
Resources and options use `{"data": ...}`. Paginated lists include Laravel's
`data`, `links` and `meta`. The curl examples assume that application access is
configured. Add the appropriate authentication headers.

### CRUD, filters and pagination

The list accepts `system`, `category=ET`, `disabled=0|1`, `search`, `page` and
`per_page` (1–100 by default). It includes disabled formats unless filtered.
Results are ordered by ascending ID. `search` matches code/name with LIKE and
bound parameters. The `%` and `_` characters retain their SQL wildcard meanings.
There is no generic query language. Unknown GET parameters are ignored.
The configured maximum caps the default page size.

```bash
curl --get 'https://app.example/print-kit/formats' \
  -H 'Accept: application/json' \
  --data-urlencode 'system=INV' --data-urlencode 'category=ET' \
  --data-urlencode 'disabled=0' --data-urlencode 'search=Etiqueta' \
  --data-urlencode 'per_page=25' --data-urlencode 'page=1'
```

Each summary returns id, code, name, copies, preview, printer, paper_size_id,
orientation, system, category, version, margins, use_default_printer, disabled,
parameters, created_at and updated_at. Listing formats skips `detail` and paper loading.
Show, create and update add `detail`, `paper_size` (id, name, description, width,
height) and `designer` (`schema_version: 1`, `geometry_unit: cm`, `font_size_unit: pt`).
`version` tracks the format independently of `detail.schema_version`.
The API disallows writes to id, version and timestamps. Editing leaves version unchanged.

Save this example as `format.json`, replacing paper_size_id with an existing paper
size of 5 × 3 cm or larger. The catalog must enable DESCRIPTION for INV/ET
(or the wildcard) on at least one driver.

```json
{
  "code": "INVETQ00",
  "name": "Etiqueta 5x3",
  "copies": 5,
  "preview": true,
  "printer": null,
  "paper_size_id": 1,
  "orientation": "V",
  "system": "INV",
  "category": "ET",
  "margins": {"top":"0.2","right":"0.2","bottom":"0.2","left":"0.2"},
  "use_default_printer": false,
  "disabled": false,
  "parameters": null,
  "detail": {
    "schema_version": 1,
    "elements": [{
      "id": "description", "type": "field", "field": "DESCRIPTION",
      "x": "0.2", "y": "0.3", "width": "4", "height": "0.6",
      "style": {"font_size": 10, "font_weight": "bold", "text_align": "left"}
    }]
  }
}
```

Use a test application and an unused code. Replace `1` in the routes with the ID returned on creation. Run DELETE only after previewing the saved format.

```bash
curl -X POST 'https://app.example/print-kit/formats' \
  -H 'Content-Type: application/json' -H 'Accept: application/json' \
  --data-binary @format.json
curl 'https://app.example/print-kit/formats/1' -H 'Accept: application/json'
curl -X PUT 'https://app.example/print-kit/formats/1' \
  -H 'Content-Type: application/json' -H 'Accept: application/json' \
  --data '{"name":"Etiqueta revisada","disabled":true,"parameters":{"note":"demo"}}'
curl -X DELETE 'https://app.example/print-kit/formats/1' -H 'Accept: application/json'
```

Creation requires nonempty code and name plus paper_size_id. Other attributes
use configured defaults. Omit detail on creation to use the initial empty design.
PUT accepts partial updates to the same editable attributes. Supplying an object for
detail, margins or parameters replaces the entire attribute. JSON Patch is unsupported.
The final design is always validated and saved through the Eloquent instance.
Deletion keeps the paper size regardless of disabled. The package adds no soft deletes.
Code must be unique in the configured table, excluding the current ID during updates.
Uniqueness checks bypass scopes to match the global index. Reads, options and
lookups for editing or deletion respect scopes. Keep the unique index in existing
schemas to protect concurrent writes.

`parameters` accepts a JSON object, array or null without interpreting the contents.
The API manages printer and use_default_printer without querying installed printers.
Normal options hide inactive paper sizes. Existing formats and explicit selections
may still use them. Only category=ET is supported. Dimensions, positions and margins
use cm. The typographic exception `style.font_size` is a finite positive number in **pt**.

### Designer catalogs

```bash
curl 'https://app.example/print-kit/options/drivers'
curl 'https://app.example/print-kit/options/systems'
curl 'https://app.example/print-kit/options/categories'
curl 'https://app.example/print-kit/options/paper-sizes?include_inactive=1'
curl 'https://app.example/print-kit/options/fields?driver=inventory&system=INV&category=ET'
```

Drivers and categories return value, label and description. Systems also return
categories. Physical table and key names stay private. Categories exclude `*` and
may include application-defined categories, although the designer currently supports
only ET. Paper sizes return value, label, description, width and height (four-decimal
strings). Only active sizes appear by default. Use `include_inactive=1` to include the rest.
Fields require driver/system/category and return value=placeholder, label=display_name,
description and data_type. Exact categories take precedence over `*` before unusable
fields are filtered out. An unusable exact match hides a usable wildcard.
The response omits associated_field and never repeats placeholders.

All options appear under `data`, sorted by Unicode-lowercased label and then by
value converted to a string. This stable binary order is independent of insertion
order and browser locale. Catalogs are never cached.

### Draft validation and preview

`POST /design/validate` takes the format attributes from the example directly.
Code and name are optional. Detail is required. The action builds a temporary
instance of the configured model, applies defaults and reuses LabelDesign and
LabelDesignValidator without saving.

```bash
curl -X POST 'https://app.example/print-kit/design/validate' \
  -H 'Content-Type: application/json' -H 'Accept: application/json' \
  --data-binary @format.json
```

A valid design returns `{"valid":true}`. For a preview, save the following object
as `preview.json`. The format property contains the complete draft design.

```json
{
  "format": {
    "paper_size_id": 1,
    "orientation": "V",
    "system": "INV",
    "category": "ET",
    "margins": {"top":"0.2","right":"0.2","bottom":"0.2","left":"0.2"},
    "detail": {
      "schema_version": 1,
      "elements": [{
        "id":"description", "type":"field", "field":"DESCRIPTION",
        "x":"0.2", "y":"0.3", "width":"4", "height":"0.6"
      }]
    }
  },
  "values": {"DESCRIPTION":"Martillo profesional"}
}
```

```bash
curl -X POST 'https://app.example/print-kit/preview' \
  -H 'Content-Type: application/json' -H 'Accept: text/html' \
  --data-binary @preview.json --output preview.html
curl -X POST 'https://app.example/print-kit/formats/1/preview' \
  -H 'Content-Type: application/json' -H 'Accept: text/html' \
  --data '{"values":{"DESCRIPTION":"Martillo profesional"}}' --output saved-preview.html
```

Both previews follow the same sequence, from paper size through design and catalog
validation, ProvidedValuesResolver, context, LabelHtmlRenderer and HtmlDocumentRenderer.
They return a full inline document with `Content-Type: text/html; charset=UTF-8`
and no attachment Content-Disposition. Drafts are never persisted and saved formats
remain unchanged. Even copies=5 produces one representation.

Values are **final** finite scalars, UTF-8 text or null. The preview skips formatters,
transformers and source queries. A missing placeholder returns 422 at `values.PLACEHOLDER`.
Null is valid and produces empty text. The validator reads the original JSON to
preserve spaces, empty strings and decimal strings despite global TrimStrings and
ConvertEmptyStringsToNull middleware. Preview rejects driver/key/record and generates
no automatic sample values. The values field is required. Use `{}` or `[]` for text-only designs.

A frontend can send JSON with fetch, check the HTTP status and use the returned HTML
as srcdoc or a Blob in its own iframe. Errors remain JSON even when requesting HTML.
The package provides neither that iframe nor a user interface. HTML uses inline styles,
escapes text and values and contains no scripts or print() calls.
The application sets a compatible CSP. The package adds no CSP headers.

### Errors, extensibility and query counts

| Status | Condition |
| --- | --- |
| 404 | Missing or incompatible format or paper size |
| 422 | Invalid data, filters, design, uniqueness or values |
| 415 | POST/PUT without a JSON Content-Type |
| 500 | Unexpected action failure, logged and returned with a generic public message |

A geometric validation failure can produce the following response.

```json
{
  "message": "Los datos proporcionados no son válidos.",
  "errors": {"detail.elements.0.x": ["El elemento queda fuera del área permitida."]}
}
```

Draft preview prefixes design paths with `format.`, as in `format.detail.elements.0.x`.
Actions hide stack traces and SQL even when debugging is enabled.
ApiController limits error translation to the package without modifying the global
exception handler or other routes' responses. The application retains control over
its authentication and authorization middleware.

FormatManager obtains models through ModelResolver. Controllers have no route binding
to PrintFormat and contain no physical table or column names. Independent contract
implementations, canonical builders, aliases, scopes and the storage connection are
respected. Replacements must retain contract casts, including arrays for detail,
margins and parameters. PaperSizeResolver verifies model, key and connection and
shares the retrieved paper size between validation and rendering.
Changing paper_size_id invalidates a previously loaded relation.

The following counts were measured with the default models on SQLite without custom middleware.

| Operation | Queries |
| --- | --- |
| Driver, system or category options | 0 |
| Paper size options | 1 |
| Field options | 1 catalog query |
| Nonempty list | 2 (count + page, without detail or paper sizes) |
| Format detail | 2 (format + paper size) |
| Validate or preview a draft with fields | 2 (paper size + catalog) |
| Text-only draft preview | 1 (paper size) |
| Saved preview with fields | 3 (format + paper size + catalog) |
| FormatManager.preview with loaded paper size and fields | 1 (catalog) |

**All HTTP previews run zero source queries.** ProvidedValuesResolver adds zero
queries. Create and update retain model validation on save, which may reread the
paper size or catalog. Application models and middleware may add their own queries.

### HTTP catalog management

When the API is enabled, these routes share the configured prefix and middleware.
The application must protect them with authentication and authorization.
Examples use the default `/print-kit` prefix.

| Method | Route | Name (`print-kit.` prefix) |
| --- | --- | --- |
| GET / POST | `/paper-sizes` | `paper-sizes.index` / `paper-sizes.store` |
| GET / PUT / DELETE | `/paper-sizes/{paperSize}` | `paper-sizes.show` / `paper-sizes.update` / `paper-sizes.destroy` |
| GET / POST | `/fields` | `fields.index` / `fields.store` |
| GET / PUT | `/fields/{field}` | `fields.show` / `fields.update` |

POST and PUT take a JSON object (`Content-Type: application/json`).
Unknown fields return 422. PUT allows partial changes and validates the complete
resulting state. POST applies configured defaults for omitted values.
Single resources use `data`. Creation returns 201, updates return 200 and successful
deletions return 204. Lists use `data`, `links` and `meta`.

#### Paper sizes

Use the following body for POST `/print-kit/paper-sizes`.

```json
{
  "name": "Etiqueta 5 × 3",
  "description": "Etiqueta de inventario",
  "width": "5.0000",
  "height": "3.0000",
  "is_active": true
}
```

`name` is required (maximum 255 characters) and `description` accepts null.
Width and height range from 0.0001 to 999999.9999 centimeters with up to four
decimal places. They serialize as four-decimal strings. `is_active` is boolean.
The typographic exception `style.font_size` remains a positive number in points (pt).

GET `/paper-sizes?search=Etiqueta&is_active=1&page=1&per_page=25` searches names
and descriptions. Results are stably sorted by name and ID. Management includes
active and inactive sizes. `/options/paper-sizes` returns only active sizes unless
explicitly asked to include inactive ones. Deactivation leaves existing formats valid.

DELETE checks references from **all** formats, including those hidden by scopes.
A referenced size returns 409 with a visible message and remains in the catalog.
The check uses configured models and aliases, a transaction and a lock on the paper
size. Concurrent foreign key violations also map to 409. Preserve the schema's
foreign key for concurrent integrity, especially with custom models.

#### Print fields

Use this body for POST `/print-kit/fields` after registering the codes.

```json
{
  "driver": "sqlsrv",
  "system": "INV",
  "category": "ET",
  "placeholder": "PRICE",
  "display_name": "Precio",
  "description": null,
  "associated_field": "precio",
  "data_type": "D,2",
  "usable_in_detail": true
}
```

Both driver and system must be registered. The category must be registered and
enabled for the system, or `*`. The driver/system/category/placeholder combination
must be unique. Duplicates return 422. The check excludes the current ID on updates
and includes hidden records. Placeholder case is preserved exactly. A case-insensitive
index may reject variants differing only in case. The application controls the
physical collation.

`placeholder` accepts an identifier up to 100 characters. `associated_field` takes
a simple identifier up to 128 characters, starting with a letter or `_`.
SQL, dots, spaces and expressions are invalid. `display_name` is required with a
255-character limit. `description` accepts null. `usable_in_detail` is boolean.
`data_type` uses the existing parser for `C`, `N`, `D`, `D,n` (n from 0 to 18) or `T`.

GET `/fields?driver=sqlsrv&system=INV&category=ET&usable_in_detail=1&search=precio`
filters by exact values and searches placeholder, name, description and associated
field. Stable ordering uses driver, system, category, name and ID.
`category=*` selects wildcard records directly without fallback resolution.

Both lists accept `page` and `per_page` (default 25, maximum 100, both configurable
in `api`). Invalid page numbers or limits return 422. `search` accepts up to 255
characters and queries use bound parameters.

The administrative `/fields` endpoint exposes `associated_field`.
The designer's `/options/fields` projection hides that attribute and gives exact
matches precedence over wildcards. An unusable exact match blocks the wildcard.
**PrintField has no DELETE endpoint.** Edit `usable_in_detail` to control availability.
Management queries only the internal catalog. Registering or editing a `sqlsrv`
field never opens the source connection.

## Architecture

`PrintKitServiceProvider` integrates the package with Laravel. Models persist catalogs and formats. `Design` validates the template, `Data` resolves its values and `Rendering` generates fragments and documents. The `Http` layer reuses these components.

### Public API and stability

The v1.x series follows SemVer for documented interfaces. The supported public
contracts cover documented methods, signatures (including parameter names for
named arguments), properties and result formats.

| Area | Supported public API |
| --- | --- |
| Models | PrintField, PaperSize, PrintFormat |
| Design | LabelDesign, FieldElement, TextElement, ElementStyle |
| Resolution | ProvidedValuesResolver, ProvidedRecordResolver, DatabaseDataResolver, LabelResolver |
| Results | ResolvedLabel, ResolvedLabelCollection, ResolutionContext, ResolutionMode |
| Registries | DriverRegistry, SystemRegistry, CategoryRegistry, FieldTransformerRegistry |
| Contracts | FieldTransformer, PrintKitModel |
| Rendering | LabelRenderService, LabelHtmlRenderer, HtmlDocumentRenderer, RenderedLabel, RenderedDocument |

The contract also covers documented configuration keys, the `print-kit-config`
and `print-kit-migrations` publication tags, JSON schema 1, units and the
documented HTTP routes, names and responses when the API is enabled.

The documented advanced API includes Decimal, LabelDesignValidator,
LabelRenderContext, LabelRenderContextFactory, PrintFieldResolver, DataType,
DataTypeFormatter, QrCodeGenerator, ModelResolver and the domain exceptions
listed in this guide. Observe their documented preconditions. Undocumented
details carry no stability guarantee.

Controllers, FormRequests, API resources, HTTP managers and internal helpers
fall outside the primary contract unless explicitly documented. Examples include
FormatInput, ResolutionPlan, prepare()/resolvePrepared(), HtmlEscaper and the
fragment()/layout() helpers. PHP public visibility alone does not establish a
supported extension point. Handle errors using documented exceptions and their
public properties. Literal message text may change.

PATCH releases fix bugs while preserving contracts. MINOR releases add compatible
options or representations. MAJOR releases introduce incompatible changes to
schemas, contracts, configuration keys or routes. New optional schema 1 properties
require a parser that supports them. Older consumers may reject them explicitly.

## Testing

From the repository root, use PHP 8.2 with the reference lock file. CI enables `mbstring`, `pdo_sqlite`, `iconv` and `xmlwriter`. PHPUnit and Orchestra Testbench use in-memory SQLite for integration tests. `composer format` edits code with Pint and `composer format:check` only checks style.

```bash
composer install
composer test
composer format
composer format:check
composer validate --strict
```

The lock file preserves a Laravel 12/PHP 8.2 development environment.
Applications resolve their own dependencies independently.
To test Laravel 13 with PHP 8.3 or later in a development copy, run the following commands.

```bash
composer update --with "orchestra/testbench:^11.0" --with "phpunit/phpunit:^12.5.8"
composer check-platform-reqs
composer test
```

On Windows, invoke the PHAR with PHP to prevent cmd from interpreting
characters in version constraints.

### Continuous integration

GitHub Actions configures **15 test combinations** and a style job. The 13 combinations in the [compatibility table](#requirements-and-compatibility) use BaconQrCode `^3.0.3`. The remaining two run the complete suite with BaconQrCode `^2.0.8` on Laravel 12 with PHP 8.2 and Laravel 13 with PHP 8.3.

Each combination runs `composer validate --strict`, `composer check-platform-reqs`, `composer test` and `composer audit`. The separate Pint job uses PHP 8.2 and the reference lock file.

On PHP 8.1, CI removes Pint from the test checkout because versions that pass
security checks require at least PHP 8.2. No static analysis is configured.

To reproduce Laravel 10 and 11 tests, follow the [CI workflow](.github/workflows/tests.yml)
in an isolated checkout. Security advisory exceptions apply only to Laravel
10.50.5 and 11.57.2 in their respective jobs and to Carbon 2.73.0 on Laravel 10,
which requires Carbon 2. Laravel 12 and 13 run without exceptions. The package
leaves application security policies unchanged.

Migrations use Laravel Schema without engine-specific SQL.
The integration suite uses SQLite and has not been run against MySQL,
PostgreSQL or SQL Server. There are no custom engine-specific CHECK constraints.

## Security

### Limits and permissions

Consult the [repository security page](https://github.com/ahinest-labs/laravel-print-kit/security) for reporting options. Keep sensitive details out of public issues.

The driver and associated_field attributes identify a named connection and
a column, respectively. DriverRegistry allows specific connections for resolution.
SystemRegistry validates the table and key. Only simple identifiers are valid
for associated_field. Queries use Query Builder and bound parameters without raw SQL.
The application must enforce user permissions before invoking these services.

The package supplies no UI, report sections, interactive canvas, drag and drop,
built-in permissions, PDF generation, direct printing, barcodes, arbitrary images,
shapes or user-supplied HTML/SVG. Stored styles cover only size, weight and alignment.
There are no configurable font families, colors, rotations or typographic effects.

## Changelog

[Release history](CHANGELOG.md)

## License

[MIT](LICENSE)

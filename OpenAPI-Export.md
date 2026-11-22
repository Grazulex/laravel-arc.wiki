# 📘 OpenAPI Export

Document your API's DTOs without describing them by hand: Laravel Arc turns your YAML definitions into OpenAPI schemas (`components/schemas`), ready to be referenced from your API documentation.

## Quick Start

```bash
# Every definition of the definitions path → openapi/dto-schemas.json
php artisan dto:generate-openapi

# A YAML document instead of JSON
php artisan dto:generate-openapi --output=docs/openapi/dtos.yaml
```

Each DTO becomes one object schema, named after the DTO class short name (`header.dto` or `header.class`). Nested DTOs and relations are emitted as `$ref: '#/components/schemas/<DtoName>'`.

## Example

```yaml
# order.yaml
header:
  dto: OrderDTO
  description: A customer order
  traits: [HasTimestamps]

fields:
  id:
    type: uuid
  reference:
    type: string
    rules: [min:3, max:20, 'regex:/^ORD-\d+$/']
  quantity:
    type: integer
    rules: [between:1,100]
  total:
    type: decimal
  note:
    type: text
    required: false
    description: Free comment
  status:
    type: enum
    values: [pending, paid]
  lines:
    type: array
    rules: [distinct]
    items:
      type: dto
      dto: OrderLineDTO

relations:
  customer:
    type: belongsTo
    dto: CustomerDTO
```

```yaml
# Generated (OpenAPI 3.1)
OrderDTO:
  type: object
  description: A customer order
  properties:
    id: { type: string, format: uuid }
    reference: { type: string, minLength: 3, maxLength: 20, pattern: '^ORD-\d+$' }
    quantity: { type: integer, minimum: 1, maximum: 100 }
    total: { type: string, format: decimal }
    note: { type: [string, 'null'], description: Free comment }
    status: { type: string, enum: [pending, paid] }
    lines:
      type: array
      items: { $ref: '#/components/schemas/OrderLineDTO' }
      uniqueItems: true
    created_at: { type: [string, 'null'], format: date-time }
    updated_at: { type: [string, 'null'], format: date-time }
    customer: { $ref: '#/components/schemas/CustomerDTO' }
  required: [id, reference, quantity, total, status, lines, customer]
```

## Command Reference

```bash
php artisan dto:generate-openapi [filenames...] [options]
```

| Option | Description |
|--------|-------------|
| `filenames` | YAML filenames to export (relative to the definitions path). Every `.yaml`/`.yml` definition when omitted |
| `--output=` | File written (defaults to `config('dto.openapi_path')`, i.e. `openapi/dto-schemas.json`) |
| `--format=` | `json` or `yaml`. Guessed from the `--output` extension, `json` by default. With `yaml` and no `--output`, the `.json` extension of the configured path becomes `.yaml` |
| `--openapi=3.1` | OpenAPI version of the document: `3.0` (`3.0.3`) or `3.1` (`3.1.0`) |
| `--title=` | `info.title` of the document (default `DTO Schemas`) |
| `--api-version=` | `info.version` of the document (default `1.0.0`) |
| `--components-only` | Only write `{ "components": { "schemas": ... } }`, to merge it into an existing document |
| `--force` | Overwrite an existing file |
| `--dry-run` | Print the document instead of writing it |
| `--check` | Compare the rendered document with the existing file and exit with a non-zero code on any difference (nothing is written) |

A warning is printed for every `$ref` pointing to a DTO that is not part of the export, so you know when a referenced definition is missing.

```bash
# Verify the OpenAPI file is in sync with the YAML definitions (CI)
php artisan dto:generate-openapi --check

# Only some definitions, as OpenAPI 3.0, for an existing document
php artisan dto:generate-openapi order.yaml customer.yaml --openapi=3.0 --components-only --output=docs/dto-components.json
```

## Mapping Rules

### Types

| YAML type | OpenAPI schema |
|-----------|----------------|
| `string`, `text`, `id`, `slug`, `phone`, geometric types... | `type: string` |
| `uuid` | `type: string`, `format: uuid` |
| `email` | `type: string`, `format: email` |
| `url` | `type: string`, `format: uri` |
| `ip`, `ipv4`, `ipAddress` / `ipv6` | `type: string`, `format: ipv4` / `ipv6` |
| `decimal`, `money` | `type: string`, `format: decimal` (decimals are kept as strings for precision) |
| `date` / `datetime`, `timestamp` / `time` | `type: string`, `format: date` / `date-time` / `time` |
| `binary`, `blob` | `type: string`, `format: binary` |
| `integer`, `int`, `smallint`, `year`... | `type: integer` |
| `bigint`, `bigInteger` | `type: integer`, `format: int64` |
| `float` / `double` / `number` | `type: number` (`format: float` / `double`) |
| `boolean` | `type: boolean` |
| `json`, `object` | `type: object` |
| `array` with `items` | `type: array`, `items: <item schema>` |
| `array` without `items` | `type: array`, `items: {}` |
| `enum` with `values` | `enum: [...]`, typed after the values (`string`, `integer`...) |
| `enum` with a PHP enum `class` / `enum_class` | `enum` with the backing values (case names for pure enums), `type: string` if the class cannot be loaded |
| `dto` | `$ref: '#/components/schemas/<DtoName>'` |
| anything else | `{}` (any value) |

A `format` key on a field overrides the generated format (e.g. `format: password`). An `enum` list on any field (e.g. `type: string` with `enum: [a, b]`) is exported as well.

### Required and nullable

- A field is listed in `required` unless it declares `required: false`.
- A field accepts `null` when it declares `nullable: true`, `required: false`, or the `nullable` rule.
  - OpenAPI 3.1: `type: [string, 'null']`, and `oneOf: [{ $ref }, { type: 'null' }]` for references.
  - OpenAPI 3.0: `nullable: true`, with references wrapped in `allOf`.
  - Nullable enums also list `null` among their values.

### Constraints from rules

Rules are read from both `rules` and `validation`, plus the `min`, `max`, `min_length` and `max_length` keys:

| Rule | string | integer / number | array |
|------|--------|------------------|-------|
| `min:n`, `max:n` | `minLength` / `maxLength` | `minimum` / `maximum` | `minItems` / `maxItems` |
| `between:a,b` | both lengths | both bounds | both item counts |
| `size:n` | exact length | exact value | exact item count |
| `gte:n`, `lte:n` | | `minimum` / `maximum` | |
| `gt:n`, `lt:n` | | `exclusiveMinimum` / `exclusiveMaximum` (as booleans with `minimum` / `maximum` in 3.0) | |
| `regex:/.../` | `pattern` (delimiters and flags removed) | | |
| `in:a,b` | `enum` | `enum` | |
| `distinct` | | | `uniqueItems: true` |
| `email`, `url`, `uuid`, `ulid`, `ip`, `ipv4`, `ipv6`, `date`, `json` | `format` (when the type has none) | | |

Other rules (`unique`, `exists`, `confirmed`...) are not expressible as schema constraints and are ignored.

### Documentation keys

`description`, `example` and `default` (when not null) are copied to the property schema. The header `description` becomes the schema description. Next to a `$ref`, these keys are placed on an `allOf` wrapper so OpenAPI 3.0 tools keep them.

### Relations and traits

- `hasOne` / `belongsTo` relations → `$ref` to the DTO given in `dto` (or `class`).
- `hasMany` / `belongsToMany` relations → `type: array` of `$ref`.
- A relation with the same name as a field is ignored (the field wins).
- Fields added by behavioral traits (`HasTimestamps`, `HasSoftDeletes`, ...) are included.

## Programmatic Usage

```php
use Grazulex\LaravelArc\Support\Export\OpenApi\OpenApiFieldMapper;
use Grazulex\LaravelArc\Support\Export\OpenApi\OpenApiSchemaGenerator;
use Symfony\Component\Yaml\Yaml;

$generator = new OpenApiSchemaGenerator('3.1'); // or '3.0'

$definitions = [
    Yaml::parseFile(base_path('database/dto_definitions/order.yaml')),
    Yaml::parseFile(base_path('database/dto_definitions/customer.yaml')),
];

$schema = $generator->generateSchema($definitions[0]);          // one object schema (array)
$components = $generator->generateComponents($definitions);     // ['schemas' => [...]]
$document = $generator->generateDocument($definitions, [
    'title' => 'Shop API',
    'version' => '2.0.0',
    'description' => 'Shop data contracts',
]);

$generator->missingReferences($document); // ['OrderLineDTO'] when not exported
file_put_contents('openapi.json', $generator->toJson($document));
file_put_contents('openapi.yaml', $generator->toYaml($document));

// Map a single field
(new OpenApiFieldMapper('3.1.0'))->map(['type' => 'string', 'rules' => ['max:255']]);
// ['type' => 'string', 'maxLength' => 255]

// Custom reference prefix (e.g. for another document layout)
new OpenApiFieldMapper('3.1.0', '#/definitions/');
```

`toJson()` and `toYaml()` encode empty maps (`properties`, `items`, `paths`...) as `{}`.

## See Also

- [⚡ Artisan Commands](Artisan-Commands) - All CLI commands
- [⚙️ Configuration](Configuration) - The `openapi_path` option
- [🏷️ Field Types](Field-Types) - Available field types

# ⚡ Artisan Commands

Laravel Arc provides essential Artisan commands for generating and managing your DTOs. Here are the actual commands available in the package.

## Available Commands

Laravel Arc includes these core commands:

```bash
php artisan dto:generate           # Generate DTO from YAML definition
php artisan dto:generate-ts        # Generate TypeScript types from YAML definitions
php artisan dto:generate-openapi   # Generate OpenAPI schemas from YAML definitions
php artisan dto:definition-list      # List all YAML definitions
php artisan dto:definition-validate  # Validate YAML definitions without generating anything
php artisan dto:definition-init      # Initialize/create new YAML definition
php artisan dto:definition-from-class # Create a YAML definition from an existing DTO class
```

## Command Reference

### `dto:generate`

Generate DTOs from YAML definitions - the main command you'll use.

**Signature:**
```bash
php artisan dto:generate [filename] [options]
```

**Options:**
- `filename` - The YAML filename to generate (relative to config)
- `--force` - Overwrite existing DTO file if present
- `--output=` - Manually specify output path for generated DTO
- `--dry-run` - Output the result to console instead of saving
- `--all` - Generate all YAML files in the base path
- `--check` - Compare the rendered DTO with the existing file and exit with a non-zero code on any difference (nothing is written)

**Examples:**
```bash
# Generate single DTO
php artisan dto:generate user.yaml

# Generate with force overwrite
php artisan dto:generate user.yaml --force

# Generate all DTOs
php artisan dto:generate --all

# Dry run (preview without creating files)
php artisan dto:generate user.yaml --dry-run

# Custom output directory
php artisan dto:generate user.yaml --output=app/DataObjects

# Verify generated DTOs are in sync with their YAML (CI)
php artisan dto:generate --all --check
```

**Basic Usage:**
```bash
# Create YAML file first
echo "header:
  class: UserDto
  namespace: App\DTOs

fields:
  name:
    type: string
    required: true
  email:
    type: email
    required: true" > resources/arc/user.yaml

# Generate the DTO
php artisan dto:generate user.yaml
```

**Output Example:**
```bash
php artisan dto:generate user.yaml

🛠 Generating DTO from: /path/to/resources/arc/user.yaml
✅ DTO generated successfully!
📁 Generated: App\DTOs\UserDto
📄 File: app/DTOs/UserDto.php
```

### `dto:generate-ts`

Generate TypeScript types from YAML definitions, so your frontend shares the same data contracts as your DTOs. One `.ts` file is written per DTO, named after the DTO class (e.g. `UserDTO.ts`).

**Signature:**
```bash
php artisan dto:generate-ts [filename] [options]
```

**Options:**
- `filename` - The YAML filename to export (relative to the definitions path)
- `--all` - Export every YAML definition in the definitions path
- `--path=` - Directory where the `.ts` files are written (defaults to `config('dto.typescript_path')`, i.e. `resources/js/types`)
- `--type` - Emit `export type X = { ... }` aliases instead of interfaces
- `--force` - Overwrite existing TypeScript files
- `--dry-run` - Output the result to console instead of saving
- `--check` - Compare the rendered types with the existing files and exit with a non-zero code on any difference (nothing is written)

**Examples:**
```bash
# Export a single definition
php artisan dto:generate-ts user.yaml

# Export everything, overwriting previous files
php artisan dto:generate-ts --all --force

# Write to a custom directory
php artisan dto:generate-ts --all --path=resources/ts/dtos

# Verify the TypeScript files are in sync with their YAML (CI)
php artisan dto:generate-ts --all --check
```

**Example:**
```yaml
# order.yaml
header:
  dto: OrderDTO
  traits: [HasTimestamps]

fields:
  id:
    type: uuid
  total:
    type: decimal
  quantity:
    type: integer
  note:
    type: string
    required: false
  status:
    type: enum
    values: [pending, paid]
  customer:
    type: dto
    dto: CustomerDTO
  lines:
    type: array
    items:
      type: dto
      dto: OrderLineDTO
```

```ts
// resources/js/types/OrderDTO.ts
import type { CustomerDTO } from './CustomerDTO';
import type { OrderLineDTO } from './OrderLineDTO';

export interface OrderDTO {
  id: string;
  total: string;
  quantity: number;
  note: string | null;
  status: 'pending' | 'paid';
  customer: CustomerDTO;
  lines: OrderLineDTO[];
  created_at: string | null;
  updated_at: string | null;
}
```

**Type mapping:**

The generated types describe the JSON output of the DTO (`toArray()` / `toJson()`): every field is always present, and fields that are `nullable: true` or `required: false` accept `null`.

| YAML type | TypeScript |
|-----------|------------|
| `string`, `text`, `uuid`, `id`, `email`, `url`, `slug`, geometric types... | `string` |
| `decimal`, `money` | `string` (decimals are kept as strings for precision) |
| `date`, `datetime`, `time`, `timestamp` | `string` (ISO date strings) |
| `integer`, `bigint`, `float`, `double`... | `number` |
| `boolean` | `boolean` |
| `enum` with `values` | union of literals, e.g. `'draft' \| 'published'` |
| `enum` with a backed enum `class` | union of the case values (or `string` if the class cannot be loaded) |
| `dto` | the nested DTO type, imported from `./<DtoName>` |
| `array` with `items` | `<item type>[]` |
| `array` without `items` | `unknown[]` |
| `json`, `object` | `Record<string, unknown>` |
| anything else | `unknown` |

Fields added by behavioral traits (`HasTimestamps`, `HasSoftDeletes`, ...) are included. Nested DTO imports assume every DTO is exported to the same directory, so use `--all` to keep them resolvable.

**Programmatic usage:**

The `typescript` exporter is also registered in the exporter manager. It infers a declaration from exported data rather than from a YAML definition:

```php
use Grazulex\LaravelArc\Support\Export\ExporterFactory;

$exporter = ExporterFactory::getInstance()->getExporter('typescript');

echo $exporter->export($user->toArray(), ['name' => 'UserDTO']);
// export interface UserDTO { ... }

// Collections: types are merged across items, keys missing from some items become optional,
// and a "UserDTOCollection" type matching the JSON collection shape ({ data: UserDTO[] }) is added
echo ExporterFactory::getInstance()
    ->getCollectionExporter('typescript')
    ->exportCollection(
        array_map(fn (UserDTO $user) => $user->toArray(), $users),
        ['name' => 'UserDTO', 'wrap_in_data' => true]
    );
```

Options: `name` (type name, default `Dto`), `style` (`interface` or `type`), `export` (prefix with `export`, default `true`), and `wrap_in_data` for collections (default `true`). Because types are inferred from values, prefer `dto:generate-ts` when a YAML definition is available.

### `dto:generate-openapi`

Generate OpenAPI schemas (`components/schemas`) from YAML definitions, to document your API's DTOs without describing them by hand. All exported DTOs are written to a single JSON or YAML document.

**Signature:**
```bash
php artisan dto:generate-openapi [filenames...] [options]
```

**Options:**
- `filenames` - YAML filenames to export (relative to the definitions path); every definition when omitted
- `--output=` - File written (defaults to `config('dto.openapi_path')`, i.e. `openapi/dto-schemas.json`)
- `--format=` - `json` or `yaml` (guessed from the `--output` extension, `json` by default)
- `--openapi=3.1` - OpenAPI version of the document: `3.0` or `3.1`
- `--title=` / `--api-version=` - `info.title` and `info.version` of the document
- `--components-only` - Only write the `components` object, to merge it into an existing document
- `--force` - Overwrite an existing file
- `--dry-run` - Output the result to console instead of saving
- `--check` - Compare the rendered document with the existing file and exit with a non-zero code on any difference (nothing is written)

**Examples:**
```bash
# Export every definition
php artisan dto:generate-openapi

# YAML output, OpenAPI 3.0
php artisan dto:generate-openapi --output=docs/openapi.yaml --openapi=3.0

# Verify the OpenAPI file is in sync with the YAML definitions (CI)
php artisan dto:generate-openapi --check
```

Types, nullability, enums, nested DTOs and relations (as `$ref`), formats and the `min` / `max` / `between` / `size` / `regex` / `in` rules are all mapped. See [OpenAPI Export](OpenAPI-Export) for the full mapping and the programmatic API.

### `dto:definition-list`

List all available YAML definitions in your project.

**Signature:**
```bash
php artisan dto:definition-list [options]
```

**Options:**
- `--path=` - Directory containing DTO YAML definitions (overrides config)
- `--compact` - Display only DTO names
- `--json` - Output results as JSON

**Examples:**
```bash
# List all definitions
php artisan dto:definition-list

# List from specific directory
php artisan dto:definition-list --path=resources/custom-dtos

# Compact output (names only)
php artisan dto:definition-list --compact

# JSON output for scripting
php artisan dto:definition-list --json
```

**Example Output:**
```bash
php artisan dto:definition-list

📁 Laravel Arc - Available DTO Definitions

Found YAML definitions:
├─ user.yaml → UserDto
├─ product.yaml → ProductDto  
├─ order.yaml → OrderDto
└─ address.yaml → AddressDto

Total: 4 DTO definitions found
```

### `dto:definition-validate`

Validate YAML definitions without generating anything. Mistakes such as an unknown field type, a relation to a missing model or an incorrect validation rule are reported with readable messages instead of surfacing at generation time. No file is written.

**Signature:**
```bash
php artisan dto:definition-validate [filenames...] [options]
```

**Options:**
- `filenames` - YAML filenames to validate (relative to the definitions path); the `.yaml` extension may be omitted
- `--all` - Validate every YAML definition (`.yaml` and `.yml`) in the definitions path
- `--path=` - Directory containing DTO YAML definitions (overrides config)
- `--json` - Output results as JSON

A filename or `--all` is required.

**Examples:**
```bash
# Validate a single definition
php artisan dto:definition-validate user.yaml

# Validate several definitions
php artisan dto:definition-validate user.yaml order.yaml

# Validate everything (CI)
php artisan dto:definition-validate --all

# Validate another directory
php artisan dto:definition-validate --all --path=resources/custom-dtos

# JSON report for scripting
php artisan dto:definition-validate --all --json
```

**Example Output:**
```bash
php artisan dto:definition-validate --all

🔍 Validating DTO definitions in: /path/to/database/dto_definitions

❌ order.yaml (OrderDTO)
   • Field 'total': unknown type 'decimall'. Did you mean 'decimal'?
   • Field 'reference': unknown validation rule 'requird'. Did you mean 'required'?
   • Relation 'customer': model 'App\Models\Custmer' does not exist.
✅ user.yaml (UserDTO)
   ⚠️  Header model 'App\Models\User' does not exist.

❌ 1 of 2 definition(s) invalid: 3 error(s), 1 warning(s).
```

**What is checked:**

| Area | Errors reported |
|------|-----------------|
| YAML | Invalid syntax, multiple documents in one file, a file that is not a mapping |
| Header | Missing `header` section or `header.dto`, invalid DTO class name, invalid namespace, unknown behavioral trait |
| Fields | `fields` written as a list, invalid property name, unknown type (with a "did you mean" hint), unknown `items.type` for arrays, non-boolean `required` / `nullable` / `unique` / `index`, non-integer `length` / `precision` / `scale` |
| Enums | An enum `class` / `enum_class` that does not exist |
| Nested DTOs | A `type: dto` field without `dto`, or whose DTO has neither a YAML definition in the directory nor an existing class |
| Validation rules | `rules` / `validation` that is not a list, unknown rule name, missing or non-numeric parameters (`min:`, `max:abc`, `between:1`...), invalid regular expression, missing rule class |
| Relations | Unknown type, missing target, `model` / `target` class that does not exist, `dto` / `class` without a YAML definition or existing class |
| Generation | When the checks above pass, the DTO is rendered in memory with the generator and any failure is reported |

Details worth knowing:

- **Field types** are the types handled by Arc and by ModelSchema, including its aliases (`string`, `integer`, `decimal`, `enum`, `dto`, `email`, `point`, `money`, `bigInteger`...). Names are compared case-insensitively and ignoring underscores.
- **Validation rules** are checked against the rules known by the Laravel validator of your application: the built-in rules, the Arc rules (`in_enum`, `enum_exists`) and any rule registered with `Validator::extend()`. A rule written as a class name must be an existing class.
- **Relation types** are `hasOne`, `hasMany`, `belongsTo`, `belongsToMany`, `morphTo`, `morphOne`, `morphMany` and `morphToMany` (`has_one` style is accepted). A model given without namespace is looked up in `App\Models`.
- **Warnings** do not fail the command: a `header.model` class that does not exist, a definition without fields, an enum without `values` nor `class`.

**Exit code:** `0` when every validated definition is valid, non-zero when at least one definition has an error (or when the directory or a file cannot be found).

**JSON output:**
```json
{
    "valid": false,
    "files": [
        {
            "file": "order.yaml",
            "dto": "OrderDTO",
            "valid": false,
            "errors": [
                "Field 'total': unknown type 'decimall'. Did you mean 'decimal'?"
            ],
            "warnings": []
        }
    ]
}
```

**Programmatic usage:**
```php
use Grazulex\LaravelArc\Support\Validation\DtoDefinitionValidator;

$files = glob(config('dto.definitions_path').'/*.yaml');

$validator = new DtoDefinitionValidator();
$result = $validator->validateFile(
    $files[0],
    DtoDefinitionValidator::declaredDtoNames($files) // lets nested DTOs and relations resolve
);

$result['dto'];      // "UserDTO" (or null when it cannot be read)
$result['errors'];   // list of error messages, empty when the definition is valid
$result['warnings']; // list of non-blocking messages
```

### `dto:definition-init`

Initialize or create new YAML definition files from existing models or tables.

**Signature:**
```bash
php artisan dto:definition-init name [options]
```

**Arguments:**
- `name` - The name of the DTO (e.g. UserDTO)

**Options:**
- `--model=` - Fully qualified model class (e.g. App\Models\User)
- `--table=` - Table name (e.g. users)
- `--path=` - Optional path to store the YAML file (overrides config)
- `--force` - Overwrite existing file

**Examples:**
```bash
# Create DTO from Eloquent model
php artisan dto:definition-init UserDto --model=App\\Models\\User --table=users

# Create in custom directory
php artisan dto:definition-init ProductDto --model=App\\Models\\Product --table=products --path=resources/arc/catalog

# Force overwrite existing
php artisan dto:definition-init UserDto --model=App\\Models\\User --table=users --force
```

**Interactive Creation:**
```bash
php artisan dto:definition-init UserDto --model=App\\Models\\User --table=users

Creating DTO definition: UserDto
Model: App\Models\User
Table: users

✅ Created: resources/arc/user-dto.yaml
🎯 Edit the file and run: php artisan dto:generate user-dto.yaml
```

### `dto:definition-from-class`

Create a YAML definition from an existing, hand-written DTO class. The class is read with Reflection (it is never modified), which makes it easy to adopt Arc gradually on a project that already has DTOs.

**Signature:**
```bash
php artisan dto:definition-from-class class [options]
```

**Arguments:**
- `class` - Fully qualified name of the existing class (e.g. `App\Data\UserData`)

**Options:**
- `--name=` - DTO class name written in `header.dto` (defaults to the class short name)
- `--path=` - Directory where the YAML file is written (overrides config)
- `--force` - Overwrite an existing definition file
- `--dry-run` - Output the YAML to the console instead of writing it

The file is named like with `dto:definition-init`: the DTO name in lowercase, without `DTO` (`UserDTO` → `user.yaml`, `UserData` → `userdata.yaml`).

**Examples:**
```bash
# Preview the definition of an existing class
php artisan dto:definition-from-class "App\Data\UserData" --dry-run

# Write it as UserDTO (database/dto_definitions/user.yaml)
php artisan dto:definition-from-class "App\Data\UserData" --name=UserDTO

# Then check it and generate the DTO
php artisan dto:definition-validate user.yaml
php artisan dto:generate user.yaml
```

**Example:**
```php
namespace App\Data;

use App\Enums\Status;
use App\Models\User;
use Grazulex\LaravelArc\Support\Traits\Behavioral\HasTimestamps;

final class UserData
{
    use HasTimestamps;

    /**
     * @param  list<string>  $tags
     */
    public function __construct(
        public readonly int $id,
        public readonly string $name,
        public readonly ?string $nickname,
        public readonly Status $status = Status::ACTIVE,
        public readonly ?AddressData $address = null,
        public readonly array $tags = [],
    ) {}

    public static function fromModel(User $user): self { /* ... */ }

    public static function rules(): array
    {
        return ['name' => 'required|string|max:100'];
    }
}
```

```yaml
# DTO definition generated from App\Data\UserData by dto:definition-from-class

header:
  dto: UserDTO
  namespace: App\Data
  model: App\Models\User
  traits:
    - HasTimestamps
fields:
  id:
    type: integer
  name:
    type: string
    rules: [string, 'max:100']
  nickname:
    type: string
    required: false
  status:
    type: enum
    class: App\Enums\Status
    default: ACTIVE
  address:
    type: dto
    dto: App\Data\AddressData
    required: false
  tags:
    type: array
    items: { type: string }
    default: {  }
```

**What is read:**

| Source in the class | YAML |
|---------------------|------|
| Public, non-static properties (constructor parameters first, in their order, then the other properties) | `fields` |
| `string`, `int`, `float`, `bool`, `array` / `iterable` | `string`, `integer`, `float`, `boolean`, `array` |
| A `DateTimeInterface` class (`Carbon`, `DateTimeImmutable`...) | `datetime` |
| An enum | `type: enum` with `class` |
| Any other class of the application | `type: dto` with `dto` (fully qualified) |
| Nullable type (`?string`) | `required: false` |
| Default value (scalar, array, enum case) | `default` |
| `@var` / `@param` docblock of an array or a collection (`list<string>`, `array<int, AddressData>`, `AddressData[]`, `Collection<int, AddressData>`) | `items` |
| Registered behavioral traits used by the class (`HasTimestamps`, `HasSoftDeletes`...) | `header.traits` (their fields are not repeated) |
| First parameter type of a static `fromModel()` method | `header.model` |
| String rules returned by a public static `rules()` method (`required`, `nullable` and `sometimes` are left out, Arc derives them) | `rules` |
| Class namespace | `header.namespace` |

Static, protected and private properties are ignored. Anything that cannot be expressed in YAML is listed in the console and in a `# Review before generating:` comment at the top of the file, for example:

- union, intersection, `mixed` or missing types (mapped to `string`), `object` and built-in PHP classes (mapped to `json`), collections such as `Illuminate\Support\Collection` (mapped to `array`);
- default values built with `new` or other objects;
- rule objects and closures in `rules()`, rules for keys that are not fields (`items.*`...), and a `rules()` method that requires arguments (it is not called).

Field transformers and the `validation` section cannot be read from a class: add them to the definition by hand. Review the generated definition, run `dto:definition-validate`, then generate the DTO.

#### spatie/laravel-data classes

Classes built with [spatie/laravel-data](https://github.com/spatie/laravel-data) (`extends Data`) can be used as a source too, which lets a project move its data objects to Arc one class at a time. The package does not need to be required by Arc: attributes and types are read by name. On top of the rules above:

| spatie/laravel-data | YAML |
|---------------------|------|
| `string\|Optional` | `type: string`, `required: false` |
| `Lazy\|SongData` | `type: dto` (with a warning: Arc DTOs have no lazy properties) |
| `#[DataCollectionOf(SongData::class)]` on an `array` or a `DataCollection` | `type: array` with `items: { type: dto, dto: ... }` |
| `DataCollection<int, SongData>` docblock | `items` |
| Validation attributes: `#[Max(120)]`, `#[Min(1)]`, `#[Between(1, 5)]`, `#[Email]`, `#[In(['a', 'b'])]`, `#[Regex('/.../')]`, `#[Uuid]`, `#[Url]`, `#[StringType]`, `#[IntegerType]`... | `rules: ['max:120', 'min:1', 'between:1,5', email, 'in:a,b', ...]` |
| `#[Rule('alpha_dash\|max:30')]` | `rules: [alpha_dash, 'max:30']` |
| `#[Required]`, `#[Nullable]`, `#[Sometimes]` | left out, Arc derives them from the type |

```php
use Spatie\LaravelData\Attributes\DataCollectionOf;
use Spatie\LaravelData\Attributes\Validation\Max;
use Spatie\LaravelData\Data;
use Spatie\LaravelData\Optional;

class AlbumData extends Data
{
    public function __construct(
        #[Max(120)]
        public string $title,
        public string|Optional $label,
        #[DataCollectionOf(SongData::class)]
        public array $songs,
    ) {}
}
```

```yaml
fields:
  title:
    type: string
    rules: ['max:120']
  label:
    type: string
    required: false
  songs:
    type: array
    items: { type: dto, dto: App\Data\SongData }
```

Reported as warnings and left out: name mapping (`#[MapName]`, `#[MapInputName]`, `#[MapOutputName]`), casts and transformers (`#[WithCast]`, `#[WithTransformer]`...), other spatie/laravel-data attributes, validation attributes that need objects or a database (`#[Exists]`, `#[Unique]`, `#[Enum]`, `#[Password]`...) and `rules(ValidationContext $context)` methods. Nested data classes become `type: dto` fields: run the command on them as well so that every DTO has a definition.

The bridge goes one way: the generated DTOs are Arc DTOs (with Arc's own `fromArray()`, `toArray()`, validation and export helpers), not `Data` subclasses, so both can live side by side during a migration.

**Programmatic usage:**
```php
use Grazulex\LaravelArc\Support\Definition\ClassDefinitionExtractor;

$extractor = new ClassDefinitionExtractor();
$result = $extractor->extract(\App\Data\UserData::class, 'UserDTO');

$result['dto'];        // "UserDTO"
$result['definition']; // ['header' => [...], 'fields' => [...]]
$result['warnings'];   // what could not be expressed in YAML

file_put_contents('user.yaml', $extractor->toYaml($result['definition'], \App\Data\UserData::class, $result['warnings']));
```

## Real Command Examples

### Complete Workflow with Model

```bash
# 1. Create DTO definition from existing model
php artisan dto:definition-init UserDto --model=App\\Models\\User --table=users

# 2. Edit the generated YAML file to customize
# resources/arc/user-dto.yaml

# 3. Validate the definition
php artisan dto:definition-validate user-dto.yaml

# 4. Generate the DTO
php artisan dto:generate user-dto.yaml

# 5. List all definitions to verify
php artisan dto:definition-list
```

### Bulk Generation Workflow

```bash
# List all available definitions
php artisan dto:definition-list

# Generate all DTOs at once
php artisan dto:generate --all

# Or generate specific ones
php artisan dto:generate user.yaml
php artisan dto:generate product.yaml --force
php artisan dto:generate order.yaml --dry-run
```

### Development Workflow

```bash
# 1. Check what DTOs are available
php artisan dto:definition-list --compact

# 2. Preview generation without creating files
php artisan dto:generate user.yaml --dry-run

# 3. Generate and overwrite if needed
php artisan dto:generate user.yaml --force

# 4. Generate all updated DTOs
php artisan dto:generate --all --force
```

## Command Options Deep Dive

### `--dry-run` Option

Perfect for testing and debugging:
```bash
php artisan dto:generate user.yaml --dry-run

# Shows what would be generated without creating files
🛠 Generating DTO from: resources/arc/user.yaml
📋 Would generate:
   Class: App\DTOs\UserDto
   File: app/DTOs/UserDto.php
   Fields: name, email, age
   
[Generated code preview...]
```

### `--check` Option

Detect drift between a YAML definition and its generated DTO, typically in CI.
The DTO is rendered in memory and compared with the existing file; nothing is written.

```bash
# Check a single DTO
php artisan dto:generate user.yaml --check

# Check every definition in the definitions directory
php artisan dto:generate --all --check
```

- Exits with `0` when every file matches its rendering.
- Exits with a non-zero code when a file differs, is missing, or its definition cannot be rendered.
- Line ending differences (`\r\n` vs `\n`) are ignored.
- Takes precedence over `--dry-run` and `--force`; `--output=` can point to the file to compare.

Example CI step:
```yaml
- name: Check generated DTOs are up to date
  run: php artisan dto:generate --all --check
```

### `--all` Option

Generate all DTOs in the definitions directory:
```bash
php artisan dto:generate --all

🛠 Generating DTO from: resources/arc/user.yaml
✅ Generated: App\DTOs\UserDto

🛠 Generating DTO from: resources/arc/product.yaml  
✅ Generated: App\DTOs\ProductDto

🛠 Generating DTO from: resources/arc/order.yaml
✅ Generated: App\DTOs\OrderDto

Summary: 3 DTOs generated successfully
```

### `--output` Option

Custom output directory:
```bash
php artisan dto:generate user.yaml --output=app/DataTransferObjects

✅ Generated: App\DataTransferObjects\UserDto
📄 File: app/DataTransferObjects/UserDto.php
```

## Integration with Development Workflow

### Basic Development Cycle

```bash
# 1. Create DTO definition from model
php artisan dto:definition-init UserDto --model=App\\Models\\User --table=users

# 2. Customize YAML (add validation, transformers, etc.)
# 3. Preview generation
php artisan dto:generate user-dto.yaml --dry-run

# 4. Generate DTO
php artisan dto:generate user-dto.yaml

# 5. Use in code
# 6. If changes needed, edit YAML and regenerate
php artisan dto:generate user-dto.yaml --force
```

### CI/CD Integration

```bash
# Fail the build early on an invalid definition
php artisan dto:definition-validate --all

# Generate all DTOs in deployment
php artisan dto:generate --all --force

# Check which DTOs are available
php artisan dto:definition-list --json > dto-inventory.json

# Verify specific DTO can be generated
php artisan dto:generate user.yaml --dry-run
```

## Troubleshooting Commands

### Check Available Commands

```bash
# See all DTO commands
php artisan list | grep dto

# Get help for specific commands
php artisan dto:generate --help
php artisan dto:generate-ts --help
php artisan dto:generate-openapi --help
php artisan dto:definition-list --help
php artisan dto:definition-validate --help
php artisan dto:definition-init --help
php artisan dto:definition-from-class --help
```

### Common Issues and Solutions

```bash
# If YAML file not found
php artisan dto:definition-list  # Check available files

# If generation fails
php artisan dto:definition-validate user.yaml  # Explain what is wrong in the YAML
php artisan dto:generate user.yaml --dry-run   # Test without creating files

# If output directory doesn't exist
php artisan dto:generate user.yaml --output=app/DTOs  # Specify output

# Clear cache if commands don't appear
php artisan cache:clear
php artisan config:clear
```

### Debugging with Verbose Output

```bash
# Get detailed generation information
php artisan dto:generate user.yaml --dry-run -v

# Shows ModelSchema integration details
🔧 ModelSchema: full_delegation - delegated_to_modelschema
📍 Fields processed: 5
⚡ Status: coordinator_role
```

## Command Configuration

Commands use configuration from `config/arc.php`:

```php
// config/arc.php
return [
    'default_namespace' => 'App\\DTOs',
    'output_path' => app_path('DTOs'),
    'definitions_path' => resource_path('arc'),
];
```

Publish config to customize:
```bash
php artisan vendor:publish --provider="Grazulex\LaravelArc\LaravelArcServiceProvider" --tag="config"
```

## Script Integration

### Bash Scripts

```bash
#!/bin/bash
# regenerate-dtos.sh

echo "🚀 Regenerating all DTOs..."

# List current DTOs
echo "📋 Current DTOs:"
php artisan dto:definition-list --compact

# Generate all
php artisan dto:generate --all --force

echo "✅ All DTOs regenerated!"
```

### JSON Processing

```bash
# Get DTO list as JSON for processing
DTOS=$(php artisan dto:definition-list --json)
echo $DTOS | jq '.[] | .name'

# Generate specific DTOs from JSON list
echo $DTOS | jq -r '.[] | .file' | xargs -I {} php artisan dto:generate {} --force
```

## What's Next?

Now that you know the real commands:

- **[Your First DTO](Your-First-DTO.md)** - Create your first DTO using these commands
- **[Understanding YAML Structure](Understanding-YAML-Structure.md)** - Learn what to put in your YAML files
- **[Configuration](Configuration.md)** - Customize command behavior
- **[Example API Integration](Example-API-Integration.md)** - See commands in real-world usage

---

*These are the actual commands available in Laravel Arc. Simple, focused, and powerful for DTO generation from models and custom definitions.* ⚡

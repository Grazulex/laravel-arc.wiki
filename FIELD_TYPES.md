# Field Types Reference

Laravel Arc supports a comprehensive set of field types for your DTOs through the integrated **Laravel ModelSchema** package. This guide covers all available types with examples and usage patterns.

## 🆕 Laravel Arc + ModelSchema Integration

**Laravel Arc now uses Laravel ModelSchema for enhanced field type support!** This integration provides:

- **40+ built-in field types** with extensive validation and casting
- **Extensible plugin system** for custom field types
- **Advanced spatial/geometric types** for GIS applications
- **Enhanced email and specialized types** with built-in validation
- **Backward compatibility** - all existing DTOs continue to work

## Important Note

**Some examples in this guide use the deprecated `options` section.** The `options` section has been replaced with behavioral traits in the `header.traits` array. Please refer to the [YAML Schema Reference](YAML_SCHEMA.md) for the current syntax.

```yaml
# ✅ New format (recommended)
header:
  traits:
    - HasTimestamps

# ❌ Old format (deprecated)
options:
  timestamps: true
```

## Field Type Categories

### 🔤 Basic Text Types

#### String
```yaml
name:
  type: string
  length: 255
  required: true
  rules: [min:2, max:100]
```

**Available aliases:** `varchar`, `char`

#### Text (Long text)
```yaml
description:
  type: text
  rules: [max:1000]
```

**Available aliases:** `longtext`, `mediumtext`

#### Long Text
```yaml
content:
  type: longText
  rules: [max:65535]
```

**Available aliases:** `longtext`

#### Medium Text
```yaml
summary:
  type: mediumText
  rules: [max:16777215]
```

**Available aliases:** `mediumtext`

### 🔢 Numeric Types

#### Integer
```yaml
age:
  type: integer
  rules: [min:0, max:150]
```

**Available aliases:** `int`

#### Big Integer
```yaml
large_number:
  type: bigInteger
  rules: [min:0]
```

**Available aliases:** `bigint`, `long`

#### Tiny Integer
```yaml
status_code:
  type: tinyInteger
  unsigned: true
  rules: [min:0, max:255]
```

**Available aliases:** `tinyint`

#### Small Integer
```yaml
priority:
  type: smallInteger
  rules: [min:0, max:32767]
```

**Available aliases:** `smallint`

#### Medium Integer
```yaml
counter:
  type: mediumInteger
  rules: [min:0]
```

**Available aliases:** `mediumint`

#### Unsigned Big Integer
```yaml
user_id:
  type: unsignedBigInteger
  rules: [min:1]
```

**Available aliases:** `unsigned_big_integer`, `unsigned_bigint`

#### Decimal
```yaml
price:
  type: decimal
  precision: 8
  scale: 2
  rules: [numeric, min:0]
```

**Available aliases:** `numeric`, `money`

#### Float
```yaml
rating:
  type: float
  rules: [numeric, min:0, max:5]
```

**Available aliases:** `real`

#### Double
```yaml
coordinate:
  type: double
  rules: [numeric]
```

**Available aliases:** `double_precision`

### 📅 Date/Time Types

#### DateTime
```yaml
created_at:
  type: datetime
  rules: [date]
```

#### Date
```yaml
birth_date:
  type: date
  rules: [date, before:today]
```

#### Time
```yaml
start_time:
  type: time
  rules: [date_format:H:i:s]
```

#### Timestamp
```yaml
last_login:
  type: timestamp
  use_current: true
```

### 🎯 Specialized Types

#### Boolean
```yaml
is_active:
  type: boolean
  default: true
```

**Available aliases:** `bool`

#### UUID
```yaml
id:
  type: uuid
  required: true
```

**Available aliases:** `guid`

#### JSON
```yaml
metadata:
  type: json
  rules: [array]
```

**Available aliases:** `jsonb`

#### Binary
```yaml
file_data:
  type: binary
  rules: [max:1048576]  # 1MB limit
```

**Available aliases:** `blob`

#### Email (🆕 Enhanced)
```yaml
email:
  type: email
  required: true
  rules: [email, unique:users]
```

**Available aliases:** `email_address`

**New features:**
- Built-in email validation
- Domain validation support
- International email support

### 🗂️ Relation Types

#### Foreign ID
```yaml
user_id:
  type: foreignId
  references: users
  rules: [exists:users,id]
```

**Available aliases:** `foreign_id`, `fk`

#### Polymorphic Relations (Morphs)
```yaml
taggable:
  type: morphs
  # Creates taggable_type and taggable_id fields
```

**Available aliases:** `polymorphic`

### 🎲 Choice Types

#### Enum
```yaml
status:
  type: enum
  values: [draft, published, archived]
  default: draft
```

**Available aliases:** `enumeration`

#### Set (🆕 Multiple Choice)
```yaml
permissions:
  type: set
  values: [read, write, delete, admin]
  max_selections: 3
  separator: ','
```

**Available aliases:** `multi_select`, `multiple_choice`

**New features:**
- Multiple value selection from predefined list
- Configurable maximum selections
- Custom separator support

### 🌍 Spatial/Geographic Types (🆕)

#### Point
```yaml
location:
  type: point
  srid: 4326  # WGS84 coordinate system
  rules: [required]
```

**Available aliases:** `geopoint`, `coordinates`, `latlng`

**Features:**
- GPS coordinates storage
- Spatial indexing support
- Multiple coordinate systems (SRID)

#### Geometry
```yaml
area:
  type: geometry
  geometry_type: POLYGON
  srid: 4326
  dimensions: 2D
```

**Available aliases:** `geom`, `spatial`, `geo`

**Supported geometry types:**
- `GEOMETRY` - Generic geometry type
- `POINT` - Single point (longitude, latitude)
- `LINESTRING` - Series of connected points
- `POLYGON` - Closed area with possible holes
- `MULTIPOINT` - Collection of points
- `MULTILINESTRING` - Collection of linestrings
- `MULTIPOLYGON` - Collection of polygons
- `GEOMETRYCOLLECTION` - Collection of mixed geometries

#### Polygon
```yaml
boundary:
  type: polygon
  srid: 4326
```

**Features:**
- Complex area definitions
- Holes support
- Spatial queries compatibility

### 🔗 DTO and Array Types

#### Array
```yaml
tags:
  type: array
  rules: [array, distinct]
```

#### Nested DTO
```yaml
profile:
  type: dto
  dto: ProfileDTO
  required: true
```

#### Optional Nested DTO
```yaml
billing_address:
  type: dto
  dto: AddressDTO
  required: false
```

---

## 🎯 Quick Reference Table

| Type | Aliases | Use Case | Example |
|------|---------|----------|---------|
| **string** | varchar, char | Short text | Names, titles |
| **text** | longtext, mediumtext | Long content | Descriptions |
| **longText** | longtext | Very long content | Articles |
| **mediumText** | mediumtext | Medium content | Summaries |
| **integer** | int | Whole numbers | Age, quantity |
| **bigInteger** | bigint, long | Large numbers | IDs, counters |
| **tinyInteger** | tinyint | Small numbers | Status codes |
| **smallInteger** | smallint | Medium numbers | Priority levels |
| **mediumInteger** | mediumint | Medium-large numbers | Counters |
| **unsignedBigInteger** | unsigned_big_integer | Positive large numbers | Foreign keys |
| **decimal** | numeric, money | Precise decimals | Prices, measurements |
| **float** | real | Floating point | Ratings, percentages |
| **double** | double_precision | High precision | Scientific data |
| **boolean** | bool | True/false | Flags, switches |
| **date** | - | Date only | Birth dates |
| **datetime** | - | Date and time | Timestamps |
| **time** | - | Time only | Opening hours |
| **timestamp** | - | Unix timestamp | System timestamps |
| **uuid** | guid | Unique identifiers | Primary keys |
| **json** | jsonb | JSON data | Metadata, configs |
| **binary** | blob | Binary data | Files, images |
| **email** | email_address | Email addresses | Contact info |
| **enum** | enumeration | Predefined choices | Status, categories |
| **set** | multi_select | Multiple choices | Permissions, tags |
| **foreignId** | foreign_id, fk | Foreign keys | Relations |
| **morphs** | polymorphic | Polymorphic relations | Taggable models |
| **point** | geopoint, coordinates | GPS coordinates | Locations |
| **geometry** | geom, spatial, geo | Complex shapes | Areas, boundaries |
| **polygon** | - | Area boundaries | Geographic regions |

---

## 🔧 Field Attributes

### Common Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `type` | string | - | Field type (required) |
| `required` | boolean | false | Whether the field is required |
| `nullable` | boolean | false | Whether the field can be null |
| `default` | mixed | - | Default value for the field |
| `rules` | array | [] | Laravel validation rules |
| `comment` | string | - | Database column comment |
| `index` | boolean | false | Create an index on the field |
| `unique` | boolean | false | Unique constraint |

### 🆕 Enhanced Attributes (ModelSchema)

#### String Fields
| Attribute | Type | Description |
|-----------|------|-------------|
| `length` | integer | Maximum string length |
| `fixed` | boolean | Fixed-length string (CHAR vs VARCHAR) |

#### Numeric Fields
| Attribute | Type | Description |
|-----------|------|-------------|
| `precision` | integer | Total number of digits |
| `scale` | integer | Number of decimal places |
| `unsigned` | boolean | Unsigned numeric type |

#### Spatial Fields
| Attribute | Type | Description |
|-----------|------|-------------|
| `geometry_type` | string | POINT, POLYGON, LINESTRING, etc. |
| `srid` | integer | Spatial Reference System Identifier |
| `dimensions` | string | 2D, 3D dimension support |

#### Set Fields
| Attribute | Type | Description |
|-----------|------|-------------|
| `values` | array | Available values for selection |
| `max_selections` | integer | Maximum number of selections |
| `separator` | string | Value separator (default: comma) |

#### Timestamp Fields
| Attribute | Type | Description |
|-----------|------|-------------|
| `use_current` | boolean | Use CURRENT_TIMESTAMP as default |

---

## 🎯 Enum Types Reference

Laravel Arc supports both traditional enums and modern PHP enum classes through ModelSchema integration.

#### Traditional Enum with Values
```yaml
status:
  type: enum
  values: [draft, published, archived]
  default: draft
  required: true
```

#### PHP Enum Class (Recommended)
```yaml
status:
  type: enum
  class: App\Enums\Status
  default: draft
  required: true
```

**Example PHP Enum:**
```php
<?php

namespace App\Enums;

enum Status: string
{
    case DRAFT = 'draft';
    case PUBLISHED = 'published';
    case ARCHIVED = 'archived';
}
```

#### Int Enum
```yaml
priority:
  type: enum
  class: App\Enums\Priority
  default: 2
  required: false
```

```php
<?php

namespace App\Enums;

enum Priority: int
{
    case LOW = 1;
    case MEDIUM = 2;
    case HIGH = 3;
}
```

### Nested DTO Types

#### Simple Nested DTO
```yaml
profile:
  type: dto
  dto: ProfileDTO
  required: true
```

#### Optional Nested DTO
```yaml
billing_address:
  type: dto
  dto: AddressDTO
  required: false
```

---

## 🚀 Advanced Examples

### E-commerce Product DTO with Enhanced Types
```yaml
header:
  dto: ProductDTO
  model: App\Models\Product
  traits:
    - HasTimestamps
    - HasUuid

fields:
  id:
    type: uuid
    required: true
  
  name:
    type: string
    length: 255
    required: true
    rules: [min:2, max:255]
  
  description:
    type: mediumText
    rules: [max:16777215]
  
  price:
    type: decimal
    precision: 10
    scale: 2
    unsigned: true
    rules: [numeric, min:0]
  
  currency:
    type: enum
    class: App\Enums\Currency
    default: USD
  
  status:
    type: enum
    class: App\Enums\ProductStatus
    default: draft
  
  tags:
    type: set
    values: [featured, sale, new, popular, recommended]
    max_selections: 3
    separator: ','
  
  metadata:
    type: json
    rules: [array]
  
  is_featured:
    type: boolean
    default: false
  
  email_contact:
    type: email
    rules: [email, nullable]
  
  category:
    type: dto
    dto: CategoryDTO
    required: true
```

### Geographic Location DTO
```yaml
header:
  dto: LocationDTO
  model: App\Models\Location
  traits:
    - HasTimestamps

fields:
  id:
    type: uuid
    required: true
  
  name:
    type: string
    length: 255
    required: true
  
  address:
    type: text
    rules: [max:1000]
  
  coordinates:
    type: point
    srid: 4326  # WGS84
    required: true
  
  boundary:
    type: polygon
    srid: 4326
    required: false
  
  area:
    type: geometry
    geometry_type: POLYGON
    srid: 4326
    dimensions: 2D
  
  elevation:
    type: double
    rules: [numeric, min:-500, max:9000]
  
  country_code:
    type: string
    length: 2
    fixed: true
    rules: [size:2, alpha]
```

### User Management DTO with Modern Types
```yaml
header:
  dto: UserDTO
  model: App\Models\User
  traits:
    - HasTimestamps
    - HasSoftDeletes

fields:
  id:
    type: unsignedBigInteger
    required: true
  
  username:
    type: string
    length: 50
    required: true
    unique: true
    rules: [min:3, max:50, alpha_dash]
  
  email:
    type: email
    required: true
    unique: true
  
  password:
    type: binary
    required: true
  
  age:
    type: tinyInteger
    unsigned: true
    rules: [min:13, max:120]
  
  balance:
    type: decimal
    precision: 10
    scale: 2
    unsigned: true
    default: 0.00
  
  permissions:
    type: set
    values: [read, write, delete, admin, moderate]
    max_selections: 5
  
  preferences:
    type: json
    default: []
  
  last_login:
    type: timestamp
    nullable: true
  
  profile:
    type: dto
    dto: UserProfileDTO
    required: false
```

---

## 🔄 Migration from Basic Types

### Before (Basic Laravel Arc)
```yaml
fields:
  name:
    type: string
    rules: [required, max:255]
  
  description:
    type: text
  
  price:
    type: float
    rules: [numeric, min:0]
  
  is_active:
    type: boolean
    default: true
```

### After (Enhanced with ModelSchema)
```yaml
fields:
  name:
    type: string
    length: 255
    required: true
    index: true
    rules: [min:2]
  
  description:
    type: mediumText
    comment: "Product description"
  
  price:
    type: decimal
    precision: 10
    scale: 2
    unsigned: true
    rules: [min:0]
  
  is_active:
    type: boolean
    default: true
    index: true
```

---

## 🎯 Best Practices with Enhanced Types

### 1. Choose the Right Numeric Type
```yaml
# Good - Specific numeric types
user_id:
  type: unsignedBigInteger    # For foreign keys
age:
  type: tinyInteger           # For small ranges (0-255)
  unsigned: true
price:
  type: decimal               # For precise monetary values
  precision: 10
  scale: 2

# Avoid - Generic types when specific ones exist
user_id:
  type: integer  # Too small for large datasets
```

### 2. Leverage Enhanced Email Type
```yaml
# Enhanced - Built-in validation
email:
  type: email
  required: true
  unique: true

# Basic - Manual validation
email:
  type: string
  rules: [email, required, unique:users]
```

### 3. Use Spatial Types for Geography
```yaml
# Modern - Spatial types
location:
  type: point
  srid: 4326
  required: true

# Old way - Separate lat/lng fields
latitude:
  type: decimal
  precision: 10
  scale: 8
longitude:
  type: decimal
  precision: 11
  scale: 8
```

### 4. Optimize Text Storage
```yaml
# Efficient - Right text type for content
title:
  type: string           # Short text up to 255 chars
  length: 255
summary:
  type: text            # Medium text up to 65K chars
content:
  type: mediumText      # Large text up to 16M chars
article:
  type: longText        # Very large text up to 4G chars
```

### 5. Use Set for Multiple Selections
```yaml
# Modern - Set type for multiple choices
permissions:
  type: set
  values: [read, write, delete, admin]
  max_selections: 3

# Old way - JSON or comma-separated
permissions:
  type: json
  rules: [array]
```

### 6. Leverage PHP Enums
```yaml
# Recommended - Type-safe enums
status:
  type: enum
  class: App\Enums\Status
  default: draft

# Less preferred - String values
status:
  type: enum
  values: [draft, published, archived]
  default: draft
```

### 7. Use Nested DTOs for Complex Data
```yaml
# Good structure - Nested DTOs
user:
  type: dto
  dto: UserDTO
  required: true

# Avoid - Flat structures for complex data
user_name:
  type: string
user_email:
  type: string
user_age:
  type: integer
```

---

## 📈 Performance Considerations

### Database Optimization
```yaml
# Add indexes for frequently queried fields
user_id:
  type: unsignedBigInteger
  index: true
  
email:
  type: email
  unique: true  # Automatically creates unique index

# Use appropriate text types for content size
short_description:
  type: string
  length: 255
  
full_description:
  type: text       # Up to 65KB
  
article_content:
  type: mediumText # Up to 16MB
```

### Memory Efficiency
```yaml
# Use smallest appropriate integer type
status_code:
  type: tinyInteger    # 1 byte (0-255)
  unsigned: true

priority:
  type: smallInteger   # 2 bytes (-32K to +32K)

counter:
  type: integer        # 4 bytes (-2B to +2B)

large_id:
  type: bigInteger     # 8 bytes (-9Q to +9Q)
```

---

## 🔗 Related Resources

- **[YAML Schema Documentation](YAML_SCHEMA.md)** - Complete schema reference
- **[Relationships Guide](RELATIONSHIPS.md)** - Working with relations
- **[Validation Rules](VALIDATION_RULES.md)** - Validation patterns
- **[Examples Collection](EXAMPLES.md)** - Real-world examples
- **[Advanced Usage](ADVANCED_USAGE.md)** - Advanced patterns and techniques

---

## 🆕 What's New in ModelSchema Integration

### Enhanced Field Types
- **40+ built-in field types** vs previous 15 basic types
- **Spatial/Geographic support** for GIS applications
- **Enhanced email type** with advanced validation
- **Set type** for multiple choice selections
- **Binary type** for file storage

### Better Database Mapping
- **Precise numeric types** (tinyInteger, mediumInteger, etc.)
- **Text size optimization** (text, mediumText, longText)
- **Spatial indexing** for geographic data
- **Unsigned integer support** for better performance

### Developer Experience
- **Type aliases** for familiar naming (varchar, int, bool, etc.)
- **Enhanced validation** built into field types
- **Better error messages** for type mismatches
- **Plugin system** for custom field types

---

<div align="center">
  <p><strong>Ready to use enhanced field types?</strong></p>
  <p>Start with our <a href="EXAMPLES.md"><strong>Examples Collection</strong></a> or explore the <a href="YAML_SCHEMA.md"><strong>YAML Schema Reference</strong></a></p>
  <p><em>Backward compatibility guaranteed - all existing DTOs continue to work!</em></p>
</div>
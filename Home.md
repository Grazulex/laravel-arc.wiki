# 🚀 Laravel Arc

**A modern YAML-driven DTO generator for Laravel applications**

Laravel Arc transforms your data structures into type-safe, validated PHP DTOs through simple YAML definitions. Define your data schemas in readable YAML files and let Laravel Arc generate powerful, feature-rich Data Transfer Objects with automatic validation, field transformers, and collection handling.

## 🌟 Why Laravel Arc?

- **📄 YAML-First**: Define DTOs in simple, readable YAML files
- **🔒 Type-Safe**: Generate PHP 8.3+ classes with strict typing
- **✅ Auto-Validation**: Built-in Laravel validation from YAML definitions
- **🔄 Field Transformers**: Automatic data transformation (trim, slugify, normalize)
- **📊 Export Formats**: Convert to JSON, XML, CSV, YAML, and more
- **🟦 TypeScript Types**: Share DTO contracts with your frontend via `dto:generate-ts`
- **📘 OpenAPI Schemas**: Document your API's DTOs as `components/schemas` via `dto:generate-openapi`
- **🔍 Definition Validation**: Catch unknown types, broken relations and incorrect rules before generating via `dto:definition-validate`
- **🎯 Behavioral Traits**: Timestamps, UUIDs, soft deletes, and tagging
- **📦 Collection Support**: Fluent handling of DTO collections

## ⚡ Quick Start

### 1. Install the Package
```bash
composer require grazulex/laravel-arc
```

### 2. Create Your First YAML Definition
```yaml
# resources/arc/user.yaml
header:
  class: UserDto
  namespace: App\DTOs

fields:
  name:
    type: string
    required: true
    max_length: 255
    
  email:
    type: email
    required: true
    unique: true
    
  age:
    type: integer
    min: 18
    max: 120
```

### 3. Generate Your DTO
```bash
php artisan dto:generate user.yaml
```

### 4. Use Your Generated DTO
```php
use App\DTOs\UserDto;

// Create from array
$user = UserDto::from([
    'name' => 'John Doe',
    'email' => 'john@example.com',
    'age' => 30
]);

// Access properties directly
echo $user->name; // "John Doe"
echo $user->email; // "john@example.com"

// Export to different formats
$json = $user->toJson();
$array = $user->toArray();
```

## 🗺️ Documentation Guide

### **🚀 Getting Started**
- **[Installation & Setup](Installation-Setup.md)** - Complete installation and configuration
- **[Your First DTO](Your-First-DTO.md)** - Create your first DTO in 5 minutes
- **[Understanding YAML Structure](Understanding-YAML-Structure.md)** - Learn the YAML schema basics

### **📚 Core Concepts**
- **[Field Types](Field-Types.md)** - All 65+ supported field types
- **[Field Transformers](Field-Transformers.md)** - Data transformation capabilities
- **[Behavioral Traits](Behavioral-Traits.md)** - Timestamps, UUIDs, soft deletes
- **[Generated DTO Structure](Generated-DTO-Structure.md)** - Understanding generated code

### **🔧 Advanced Features**
- **[Nested DTOs](Nested-DTOs.md)** - Working with complex data structures
- **[Collections](Collections.md)** - Managing arrays of DTOs

### **⚙️ CLI & Configuration**
- **[Artisan Commands](Artisan-Commands.md)** - Complete command reference
- **[Configuration](Configuration.md)** - Package configuration options

### **📖 Practical Examples**
- **[API Integration Example](Example-API-Integration.md)** - Real-world API usage
- **[Complete Examples](Complete-Examples.md)** - All examples in one place

## 🎯 Key Concepts

**YAML → DTO Generation Flow:**
```
YAML Definition → Laravel Arc → Generated DTO Class
     ↓                ↓              ↓
  Schema Rules   →  Validation   →  Type-Safe Code
```

Laravel Arc takes your YAML definitions and generates modern PHP classes that include:
- **Readonly properties** for immutability
- **Automatic validation** based on field rules
- **Type enforcement** with PHP 8.3+ features
- **Collection methods** for array handling
- **Export capabilities** to multiple formats

## 🏁 What's Next?

1. **New to Laravel Arc?** Start with [Installation & Setup](Installation-Setup.md)
2. **Want to dive in?** Try [Your First DTO](Your-First-DTO.md)
3. **Need examples?** Check [API Integration Example](Example-API-Integration.md)
4. **Advanced user?** Explore [Field Transformers](Field-Transformers.md)

---

*Laravel Arc - From YAML to Type-Safe DTOs in seconds* 🚀

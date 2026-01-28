# Database Module

The Database Module extracts structural metadata from a database and represents it as a set of DTOs (tables, columns, relations). It is designed to be non-invasive, deterministic and generator-friendly — you can use it to power code generators, relationship visualizers, validators, or any other tooling that needs a model of the database.

## Goals

- Read database schema via drivers (MySQL, SQLite, PostgreSQL)
- Produce a normalized collection of `TableDTO` objects
- Provide inferred relationships (`belongsTo`, `hasOne`, `hasMany`)
- Create inverse relationships automatically (so each relation has a counterpart where possible)
- Resolve simple through-relations (`hasManyThrough` / `hasOneThrough`)
- Be safe for missing pieces and avoid guessing where possible

## When to use

- Inspect an unfamiliar or legacy database
- Generate Eloquent models and relationship methods
- Build UI: schema viewers, ER diagrams, admin generators
- Validate schema vs expected shape

## How it fits in the package

`DatabaseModule` is a thin facade that builds a `DatabaseDTO` using drivers from `DatabaseRepository`. `DatabaseService` provides helpers like `resolveInverseRelationships()` and `resolveThroughRelationships()` that complete the relationship graph.

### Entry point

```php
use quintenmbusiness\LaravelAnalyzer\Modules\Database\DatabaseModule;

$dbModule = new DatabaseModule();
$databaseDto = $dbModule->getDatabase(); // default connection or pass connection name
```

`getDatabase()` returns a `DatabaseDTO` instance containing the driver and a `Collection<TableDTO>` keyed by table name.

## Returned structures (DTOs)

The module uses simple DTOs. The summary below lists the important fields that consumers will use.

### DatabaseDTO
- `connection` — selected DB connection name
- `driver` — driver instance (BaseDriver)
- `tables` — `Collection<TableDTO>`

### TableDTO
- `name` — table name
- `model` — optional `ModelDTO` (will be added in later for now always null)
- `columns` — `Collection<ColumnDTO>`
- `relations` — `Collection<ModelRelationDTO>` (direct relations)
- `relationsThrough` — `Collection<RelationThroughDTO>` (through relationships)

### ColumnDTO
- `name` — column name
- `type` — inferred canonical type (e.g. `number`, `text`, `date`)
- `rawType` — raw DB type (e.g. `bigint(20) unsigned`)
- `nullable` — boolean
- `default` — raw default value or `null`

### ModelDTO
- `name` — short class name if detected (e.g. `Product`)
- `class` — full class name or `null`
- `relations` — `Collection<ModelRelationDTO>` (same as `TableDTO.relations`)

### ModelRelationDTO (Relationship DTO)
- `type` — one of `BELONGS_TO`, `HAS_ONE`, `HAS_MANY` (enum)
- `relationName` — used method name (e.g. `customer`, `orders`)
- `relatedModel` — detected model class name or `null`
- `relatedTable` — table name (string)
- `foreignKey` — column used as foreign key
- `localKey` — local/owner key depending on relation semantics
- `nullable` — whether DB allows nulls (if available)

### RelationThroughDTO (Has*Through)
- `type` — `HAS_ONE_THROUGH` or `HAS_MANY_THROUGH`
- `relationName` — inferred relation name (pluralized)
- `relatedTable` — final related table
- `throughTable` — intermediate table
- `firstKey` — key on through table that references this table
- `secondKey` — key on through table that references the final table
- `localKey`, `secondLocalKey` — keys on local and final tables

## Example usage

```php
use quintenmbusiness\LaravelAnalyzer\Modules\Database\DatabaseModule;

/** @var \quintenmbusiness\LaravelAnalyzer\Modules\Database\DTO\DatabaseDTO $db */
$db = (new DatabaseModule())->getDatabase('mysql');

foreach ($db->tables as $table) {
    echo "Table: {$table->name}\n";
    foreach ($table->columns as $col) {
        echo "- {$col->name} ({$col->rawType}) nullable: " . ($col->nullable ? 'yes' : 'no') . "\n";
    }

    foreach ($table->relations as $rel) {
        echo "- {$rel->type} {$rel->relationName} -> {$rel->relatedTable} via {$rel->foreignKey}\n";
    }

    foreach ($table->relationsThrough as $rt) {
        echo "- THROUGH {$rt->type} {$rt->relationName} -> {$rt->relatedTable} via {$rt->throughTable}\n";
    }
}
```

## Example output (trimmed & focused)

Below is a human-friendly excerpt of the `DatabaseDTO` output focusing on core domain tables. This sample is derived from a real scan but pared down to the most important fields for readability.

### products (table)
```json
{
  "name": "products",
  "columns": [
    {"name":"id","rawType":"bigint(20) unsigned","nullable":false},
    {"name":"sku","rawType":"varchar(255)","nullable":true},
    {"name":"title","rawType":"varchar(255)","nullable":false},
    {"name":"description","rawType":"text","nullable":true},
    {"name":"category_id","rawType":"bigint(20) unsigned","nullable":true},
    {"name":"price","rawType":"decimal(12,2)","nullable":false}
  ],
  "relations": [
    {"type":"belongsTo","relationName":"category","relatedTable":"categories","foreignKey":"category_id","localKey":"id"},
    {"type":"hasMany","relationName":"productVariants","relatedTable":"product_variants","foreignKey":"product_id","localKey":"id"}
  ],
  "relationsThrough": []
}
```

### product_variants (table)
```json
{
  "name": "product_variants",
  "columns": [
    {"name":"id","rawType":"bigint(20) unsigned","nullable":false},
    {"name":"product_id","rawType":"bigint(20) unsigned","nullable":false},
    {"name":"sku","rawType":"varchar(255)","nullable":true},
    {"name":"price","rawType":"decimal(12,2)","nullable":true},
    {"name":"stock","rawType":"int(10) unsigned","nullable":false}
  ],
  "relations": [
    {"type":"belongsTo","relationName":"product","relatedTable":"products","foreignKey":"product_id","localKey":"id"},
    {"type":"hasMany","relationName":"orderProducts","relatedTable":"order_products","foreignKey":"product_variant_id","localKey":"id"}
  ],
  "relationsThrough": [
    {"type":"hasManyThrough","relationName":"orders","relatedTable":"orders","throughTable":"order_products","firstKey":"product_variant_id","secondKey":"order_id","localKey":"id","secondLocalKey":"id"}
  ]
}
```

### orders (table)
```json
{
  "name": "orders",
  "columns": [
    {"name":"id","rawType":"bigint(20) unsigned","nullable":false},
    {"name":"order_number","rawType":"varchar(255)","nullable":false},
    {"name":"customer_id","rawType":"bigint(20) unsigned","nullable":true},
    {"name":"billing_address_id","rawType":"bigint(20) unsigned","nullable":true},
    {"name":"shipping_address_id","rawType":"bigint(20) unsigned","nullable":true},
    {"name":"total_amount","rawType":"decimal(12,2)","nullable":false}
  ],
  "relations": [
    {"type":"belongsTo","relationName":"customer","relatedTable":"customers","foreignKey":"customer_id","localKey":"id"},
    {"type":"belongsTo","relationName":"billingAddress","relatedTable":"billing_addresses","foreignKey":"billing_address_id","localKey":"id"},
    {"type":"belongsTo","relationName":"shippingAddress","relatedTable":"shipping_addresses","foreignKey":"shipping_address_id","localKey":"id"},
    {"type":"hasMany","relationName":"orderProducts","relatedTable":"order_products","foreignKey":"order_id","localKey":"id"}
  ],
  "relationsThrough": [
    {"type":"hasManyThrough","relationName":"productVariants","relatedTable":"product_variants","throughTable":"order_products","firstKey":"order_id","secondKey":"product_variant_id","localKey":"id","secondLocalKey":"id"}
  ]
}
```

### customers (table)
```json
{
  "name": "customers",
  "columns": [
    {"name":"id","rawType":"bigint(20) unsigned","nullable":false},
    {"name":"name","rawType":"varchar(255)","nullable":false},
    {"name":"email","rawType":"varchar(255)","nullable":true}
  ],
  "relations": [
    {"type":"hasMany","relationName":"orders","relatedTable":"orders","foreignKey":"customer_id","localKey":"id"},
    {"type":"hasMany","relationName":"billingAddresses","relatedTable":"billing_addresses","foreignKey":"customer_id","localKey":"id"}
  ],
  "relationsThrough": [
    {"type":"hasManyThrough","relationName":"shippingAddresses","relatedTable":"shipping_addresses","throughTable":"orders","firstKey":"customer_id","secondKey":"shipping_address_id","localKey":"id","secondLocalKey":"id"}
  ]
}
```

### billing_addresses (table)
```json
{
  "name": "billing_addresses",
  "columns": [
    {"name":"id","rawType":"bigint(20) unsigned","nullable":false},
    {"name":"customer_id","rawType":"bigint(20) unsigned","nullable":true},
    {"name":"line1","rawType":"varchar(255)","nullable":false},
    {"name":"city","rawType":"varchar(255)","nullable":true},
    {"name":"postal_code","rawType":"varchar(255)","nullable":true}
  ],
  "relations": [
    {"type":"belongsTo","relationName":"customer","relatedTable":"customers","foreignKey":"customer_id","localKey":"id"},
    {"type":"hasMany","relationName":"orders","relatedTable":"orders","foreignKey":"billing_address_id","localKey":"id"}
  ],
  "relationsThrough": [
    {"type":"hasManyThrough","relationName":"customers","relatedTable":"customers","throughTable":"orders","firstKey":"billing_address_id","secondKey":"customer_id","localKey":"id","secondLocalKey":"id"}
  ]
}
```

## Programmatic examples

Find all has-many-through relations from a table:

```php
$products = $db->tables->get('products'); // TableDTO
for each ($products->relationsThrough as $rt) {
    echo "{$rt->relationName} via {$rt->throughTable}\n";
}
```

Generate Eloquent skeleton for a relation:

```php
// for a belongsTo relation in TableDTO $t
$rel = $t->relations->first();
if ($rel->type === ModelRelationshipType::BELONGS_TO) {
    echo "public function {$rel->relationName}() {\n";
    echo "    return \$this->belongsTo({$rel->relatedModel}::class, '{$rel->foreignKey}', '{$rel->localKey}');\n";
    echo "}\n";
}
```

## Implementation notes & limitations

- Relationship inference is conservative: `belongsTo` is discovered from foreign keys; inverse `hasMany` is added automatically.
- Through-relations are inferred when we have `hasMany/hasOne` + through-table `belongsTo`.
- The module currently does not attempt to detect polymorphic relations or advanced index-based `hasOne` inference (could be future improvement).
- Composite keys are supported only as raw `foreignKey` values — extensive composite-key logic is not generated automatically.
- Drivers normalize columns and relationships; there may be small differences in raw types between engines (MySQL `bigint(20) unsigned` vs SQLite `INTEGER`).

## Extensibility & hooks

- `DatabaseRepository` uses pluggable drivers — add a driver to support other DB engines or adjust heuristics.
- `DatabaseService` methods (`resolveInverseRelationships`, `resolveThroughRelationships`) are public and can be overridden or extended.
- DTOs are simple data carriers — you can map them to code generators or UI without side effects.

## Roadmap ideas

- Detect pivot tables automatically and convert to `belongsToMany` metadata
- Generate ready-to-paste Eloquent relationship method bodies
- Support for composite keys and foreign key naming conventions


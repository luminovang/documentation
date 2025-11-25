# Database Model

***

## Overview

Initializes database connections with built-in support for efficient data handling, connection pooling, sharding, and automatic fallback to backup servers.

***

## Introduction

The database **Base Model** serves as the foundation for all models within your application, providing essential functionalities and features to interact with the database in an efficient and secure method.

It allows you to define basic rules for your [Database Query Models](/abstract-classes/base-database-models#lmv-docs-extending-model), like fields that are allowed to be inserted into the model database table, delete, or update. Additionally, it also supports flagging the model as read-only which limits the model to only perform select statements.

> **Note:**
>
> Database query operations (`insert`, `update`, `find`, `select`, `search`, `delete`, `total`, `count`, `exists`, `all`, `create`, `deleteMany`, `deleteAll`, `table`, `query`, `where`) are implemented on `Luminova\Database\Query\Helpers\QueryModel` and forwarded automatically to your model instance through method overloading (`__call`/`__callStatic`). From your model's perspective, they behave as native methods.

***

## Usage Examples

The following examples demonstrate how to use the Luminova model to interact with a database table. Every example below is driven from the single `Customers` model defined in [Extending Model](/abstract-classes/base-database-models#lmv-docs-extending-model).

Because query operations (`find`, `select`, `all`, `search`, `insert`, `create`, `update`, `delete`, `deleteMany`, `deleteAll`, `exists`, `count`, `total`, `table`, `query`, `where`) are forwarded through `__call`/`__callStatic`, every one of them can be called either:

- **Statically** — `Customers::find(1)` — a temporary instance is created internally for you, or
- **On an instance** — `(new Customers())->find(1)` — useful when you need to keep working with the same model instance (e.g. to read `getLastInsertedId()`, chain `sync()`, or reuse a set identifier).

Both styles execute the same underlying query and are interchangeable unless otherwise noted.

---

### Extending Model

The `Customers` model represents the customers data stored in the database `customers` table. This is the single model class all examples on this page reuse.

```php
// File: /app/Models/Customers.php

namespace App\Models;

use Luminova\Base\Database\AbstractModel as Model;

class Customers extends Model
{
    /**
     * The table associated with the model.
     */
    protected string $table = 'customers';

    /**
     * The primary key for the table.
     */
    protected string $primaryKey = 'id';

    /**
     * Columns allowed during insert operations.
     */
    /**
     * @var string[]
     */
    protected array $insertable = ['id', 'name', 'email', 'status'];

    /**
     * Columns allowed during update operations.
     */
    /**
     * @var string[]
     */
    protected array $updatable = ['name', 'email', 'status'];

    /**
     * Columns searchable via search().
     */
    /**
     * @var string[]
     */
    protected array $searchable = ['name', 'email'];

    /**
     * Enable query result caching.
     */
    protected bool $cacheable = true;
}
```

---

### Retrieving a Record

`find()` retrieves a record by its primary key and returns the specified columns (defaults to `$columns` when omitted).

| Style | Example |
|-------|---------|
| Static | `$customer = Customers::find(...);` |
| Object | `$customer = (new Customers())->find(...);` |

```php
use App\Models\Customers;

// Static style
$customer = Customers::find(1);

if ($customer) {
    echo "Customer Name: " . $customer->name . "\n";
    echo "Customer Email: " . $customer->email . "\n";
} else {
    echo "No customer found with ID 1.\n";
}
```

```php
use App\Models\Customers;

// Object style
$customers = new Customers();
$customer = $customers->find(1);
```

---

### Selecting Records

`select()` retrieves one or more records, optionally filtered by identifier(s).

| Style | Example |
|-------|---------|
| Static | `Customers::select(...);` |
| Object | `(new Customers())->select(...);` |

```php
use App\Models\Customers;

// Static style: select specific customers by id
$rows = Customers::select([1, 2, 3], limit: 10, offset: 0);
```

```php
use App\Models\Customers;

// Object style: select specific customers by id
$customers = new Customers();
$rows = $customers->select([1, 2, 3], limit: 10, offset: 0);
```

---

### Selecting All Records

`all()` returns every matching record wrapped in a `Collection`.

| Style | Example |
|-------|---------|
| Static | `Customers::all(...);` |
| Object | `(new Customers())->all(...);` |

```php
use App\Models\Customers;

// Static style
$all = Customers::all(limit: 50);

$all->each(function(mixed $item, string|int $name): void {
    echo $item->name . "\n";
});
```

```php
use App\Models\Customers;

// Object style
$customers = new Customers();

$all = $customers->all(limit: 50);

$all->isEmpty();
$all->count();
```

---

### Searching Records

`search()` matches against the columns configured in `$searchable`.

| Style | Example |
|-------|---------|
| Static | `Customers::search(...);` |
| Object | `(new Customers())->search(...);` |

```php
use App\Models\Customers;

// Static style
$results = Customers::search('peter ujah', splitKeyword: true);
```

```php
use App\Models\Customers;

// Object style
$customers = new Customers();
$results = $customers->search('peter ujah', splitKeyword: true);
```

---

### Inserting Records

`insert()` accepts a single row or a nested array of rows.

| Style | Example |
|-------|---------|
| Static | `Customers::insert(...);` |
| Object | `(new Customers())->insert(...);` |

Batch insert, then read the last inserted id

```php
use App\Models\Customers;

// Static style
Customers::insert([
    ['name' => 'Peter Ujah', 'email' => 'peter@example.com'],
    ['name' => 'Jane Doe', 'email' => 'jane@example.com'],
]);
```

```php
use App\Models\Customers;

// Object style
$customers = new Customers();

$customers->insert([
    ['name' => 'Peter Ujah', 'email' => 'peter@example.com'],
    ['name' => 'Jane Doe', 'email' => 'jane@example.com'],
]);

echo $customers->getLastInsertedId();
```

---

### Creating a Record

Unlike `insert()`, `create()` accepts only a single associative array, requires a primary key (or an already-set model identifier), and synchronizes the created record back onto the model — which is why `create()` is best used in object style.

```php
use App\Models\Customers;

// Object style (recommended): the returned instance carries the synced attributes
$customers = new Customers();

$customer = $customers->create([
    'id' => 2,
    'name' => 'Jane',
    'email' => 'jane@example.com',
]);

if ($customer instanceof Customers) {
    echo $customer->name;
}
```

```php
use App\Models\Customers;

// Static style: returns a new, separate synced instance
$customer = Customers::create([
    'id' => 3,
    'name' => 'Mark',
    'email' => 'mark@example.com',
]);
```

---

### Updating Records

`update()` returns the synchronized model instance (`?static`) on success, or `null` when no matching record was updated.

| Style | Example |
|-------|---------|
| Static | `Customers::update(...);` |
| Object | `(new Customers())->update(...);` |

```php
use App\Models\Customers;

// Static style
$updated = Customers::update(1, [
    'name' => 'Peter',
    'email' => 'peter@example.com',
]);
```

```php
use App\Models\Customers;

// Object style: check existence first, then update using the model's identifier
$customers = new Customers(1);

if ($customers->exists()) {
    $updated = $customers->update(attributes: ['name' => 'Peter']);
}
```

---

### Deleting Records

| Style | Example |
|-------|---------|
| Static | `Customers::delete(...);` |
| Object | `(new Customers())->delete(...);` |
| Static (many) | `Customers::deleteMany(...);` |

```php
use App\Models\Customers;

// Static style
Customers::delete(1);

// Delete multiple records
Customers::deleteMany([1, 2, 3]);
```

```php
use App\Models\Customers;

// Object style: delete using the model's current identifier
$customers = new Customers(1);
$customers->delete();

// Delete multiple records
$customers->deleteMany([1, 2, 3]);
```

---

### Custom Queries

Use `table()`, `query()`, or `where()` to drop down to the underlying query builder when the built-in CRUD helpers aren't enough.

| Style | Example |
|-------|---------|
| Static | `Customers::where(...)->select(...);` |
| Object | `(new Customers())->table()->where(...)->select(...);` |

```php
use App\Models\Customers;

// Static style
$active = Customers::where('status', '=', 'active')
    ->get();

// ['id', 'name']
```

```php
use App\Models\Customers;

// Object style
$customers = new Customers();

$active = $customers->table()
    ->where('status', '=', 'active')
    ->get();
```

***

## Class Definition

* Class namespace: `Luminova\Base\Database\AbstractModel`
* This class is an **Abstract class**
* This class implements:
  [\Serializable](https://www.php.net/manual/en/class.serializable.php),
  [\JsonSerializable](https://www.php.net/manual/en/class.jsonserializable.php),
  [Luminova\Interface\LazyObjectInterface](/interfaces/classes.md#lazyobjectinterface)
* Query operations are delegated to and forwarded from: `Luminova\Database\Query\Helpers\QueryModel` via `__call`/`__callStatic`

***

## Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `TYPE_INSERT` | `'insert'` | Operation type used when validating columns for insert queries. |
| `TYPE_UPDATE` | `'update'` | Operation type used when validating columns for update queries. |
| `TYPE_SEARCH` | `'search'` | Operation type used when validating columns for search queries. |
| `TYPE_SELECT` | `'select'` | Operation type used when validating columns selected from queries. |
| `TYPE_ATTRIBUTE` | `'attribute'` | Operation type used when validating model data attributes. |
| `RETURN_SELF` | `'self'` | Instructs `setReturn()`/`$resultType` to return query results as instances of the current model class. |

***

## Properties

### Table Property

Model database table name.

```php
protected string $table = '';
```

***

### primaryKey

The default primary key column name for the table. Used while selecting, updating, deleting, and more.

```php
protected string $primaryKey = '';
```

***

### searchable

Define your database table searchable columns, the fields that `search()` will look for matches in.

```php
/**
 * @var array<int, string>
 */
protected array $searchable = [];
```

***

### cacheable

Enable or disable query result caching for `select`, `find`, `all`, `search`, `total`, `count`, or `exists`.

```php
protected bool $cacheable = false;
```

***

### expiry

Database cache expiration time `TTL` in seconds.

```php
protected DateTimeInterface|int $expiry = 7 * 24 * 60 * 60;
```

***

### readOnly

Specify whether the model's table is `updatable`, deletable, and `insertable`. When `true`, all write operations (`insert`, `update`, `delete`, `deleteMany`, `deleteAll`) are silently ignored and return `false`/`null`.

```php
protected bool $readOnly = false;
```

***

### insertable

Define fields that can be inserted into.

```php
/**
 * @var string[]
 */
protected array $insertable = [];
```

***

### updatable

Define fields that can be updated.

```php
/**
 * @var string[]
 */
protected array $updatable = [];
```

***

### columns

Default columns selected when retrieving records via `select()`, `find()`, `all()`, `where()`, or `search()`, unless a custom column list is supplied to those methods.

```php
/**
 * @var array<int, string>
 */
protected array $columns = ['*'];
```

***

### rules

Define your Input validation rules based on `Luminova\Security\Validation` and `Luminova\Security\Rule` class rules.

```php
/**
 * @var array<string, string>
 */
protected array $rules = [];
```

***

### messages

Define your Input validation rules errors messages.

```php
/**
 * @var array<string, array<array-key, mixed>>
 */
protected array $messages = [];
```

***

### resultType

Query result hydration type. Supported values:

- `array` &mdash; Returns associative arrays.
- `object` &mdash; Returns standard objects.
- `self` &mdash; Returns instances of the current model.
- Any valid class name &mdash; Returns instances of the specified class.

```php
protected string $resultType = self::RETURN_SELF;
```

> **Recommendation:**
>
> Use `self::RETURN_SELF` to always return an instance of the model class.
> Change it at runtime with `setReturn()`.

***

### allowIncludes

Allows direct PHP `include`/`require` statements within the model. When enabled, the debugger skips include/require enforcement for this model.

```php
protected bool $allowIncludes = false;
```

> **Recommendation:**
>
> Keep this set to `false` unless direct includes are explicitly required.
> This allows the debugger to detect and report `include`/`require` usage within model classes,
> helping maintain a cleaner and more consistent codebase.

**See Also:**
`Luminova\Attributes\AllowIncludes` — Class-level attribute `#[AllowIncludes]` for disabling include/require enforcement.

***

### ignoredColumnAttributes

Model field column names excluded from assignment value to attribute during `set()` and synchronization via `sync()`.

```php
/**
 * @var array<int, string>
 */
protected array $ignoredColumnAttributes = [];
```

***

### dbConnection

Database connection or driver instance assigned to the model. When `null`, the model uses the default configured database connection.

```php
protected DatabaseInterface|Connection|null $dbConnection = null;
```

> Set this using `useConnection()`.

***

### Shared Connection Property

Indicates whether the assigned database connection is shared. A shared connection can be reused across model operations, while a non-shared connection is treated as dedicated to the current model instance.

```php
protected bool $isSharedConnection = true;
```

> Set this using `useConnection()`.

***

### identifier

Current model record identifier, used as the default identifier for `find()`, `update()`, and `delete()` when no identifier is explicitly provided. Assigned automatically after `insert()`, or manually via `setIdentifier()`.

```php
protected string|int|null $identifier = null;
```

***

### persistentId

The cache folder/persistent identifier used to namespace this model's query cache. Generated automatically from the model class name when caching is enabled.

```php
protected ?string $persistentId = null;
```

***

## Methods

### constructor

Initialize a model instance.

An optional identifier or attribute set may be provided. A scalar identifier is assigned to the model's primary key and becomes the current record identifier for `find()`, `update()`, and `delete()` when no identifier is given elsewhere. When an array or object is provided, its attributes are synchronized into the model.

```php
public function __construct(array|object|string|int|null $attributes = null)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$attributes` | **array<string, mixed>\|object{string:mixed}\|string\|int\|null** | Optional record identifier or initial model attributes. |

**Throw Exception:**

[Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) - Throws if the supplied attributes are not associative, or required primary-key data is missing.

**Example** - Create a model instance with an identifier:

```php
$user = new User(100);
$user = $user->find();
```

**Example** - Create a model instance with attributes:

```php
$user = new User([
    'id' => 100,
    'name' => 'John',
    'email' => 'john@example.com',
]);
```

***

### onCreate

Called during model initialization, immediately after the query handler is set up. Override this in a subclass to perform custom setup logic.

```php
protected function onCreate(): void
```

***

### make

Create a model instance from existing record data.

The provided attributes are used to hydrate the model and must contain the configured primary key. This method is intended for existing database records where the record identity is required.

```php
public static function make(array|object $attributes): static
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$attributes` | `array<string,mixed>&#124;object{string:mixed}&#124;self` | Existing model record data. |

**Return:**

`static` - Return a new hydrated model instance.

**Throw Exception:**

[Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) - If the attributes are empty, not associative, or missing the required primary key.

> The attributes must contain the model primary key.

***

### table

Creates a new query builder for the model's database table, pre-configured with the model's connection, caching, and result type settings.

```php
public function table(?string $alias = null): Builder
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$alias` | `?string` | Optional table alias. |

**Return:**

`Builder` - Return a configured query builder instance.

***

### query

Creates a new query builder from a raw SQL statement, pre-configured with the model's connection, caching, and result type settings.

```php
public function query(string $sql): Builder
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$sql` | `string` | Raw SQL query. |

**Return:**

`Builder` - Return a configured query builder instance. Call `execute()` to run it.

***

### where

Creates a new query builder with an initial `WHERE` condition, pre-selected with the model's configured columns.

```php
public function where(string $column, string $operation, mixed $value): Builder
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | `string` | The column name. |
| `$operation` | `string` | Comparison operator (e.g, `=`, `!=`, `<`, `<>`, etc). |
| `$value` | `mixed` | Value to compare against. |

**Return:**

`Builder` - Return a configured query builder instance.

**Example**:

```php
Customers::where('age', '>', 18)
    ->and('country', '=', 'NG')
    ->get();
```

***

### create

Creates a single record in the model's database table. Only a single associative array of column values is accepted. The created record's identifier is synchronized onto the model for subsequent operations such as `find()`, `update()`, and `delete()`.

```php
public function create(array $attributes): ?AbstractModel
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$attributes` | `array<string,mixed>` | Associative array of column names and values. |

**Return:**

`AbstractModel|null` - Returns instance of model if record was created successfully, otherwise `null`.

**Throw Exception:**

[Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - Throws if attributes are empty, a list array is passed (batch inserts are not supported here), the model has no resolvable primary key, or the data contains columns not allowed by `$insertable`.

> **Note:** Attributes are synchronized with the current model after the record is created.

***

### insert

Insert one or more records into the model's database table. Accepts either a single associative array, or an array of associative arrays for a batch insert. The inserted record's identifier is stored as the current model identifier when one isn't already set.

```php
public function insert(array $values): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$values` | `array<string,mixed>&#124;array<int,array<string,mixed>>` | Column-value pairs, or a nested array of rows to insert. |

**Return:**

`bool` - Return `true` if one or more records were inserted, otherwise `false`. Also returns `false` immediately when `$values` is empty or the model is read-only.

**Throw Exception:**

[Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - Throws if the insert values contain column names that aren't defined in `$insertable`.

***

### update

Update the record matching the specified identifier. If no identifier is provided, the model's current identifier is used. Ignored when the model is read-only.

```php
public function update(string|int|null $identifier, array $attributes): ?AbstractModel
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$identifier` | `string&#124;int&#124;null` | Record identifier. If `null`, the model's current identifier is used. |
| `$attributes` | `array<string,mixed>` | Associative array of columns and values to update. |

**Return:**

`AbstractModel|null` - Returns instance of model if record was updated successfully, otherwise `null`.

**Throw Exception:**

[Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - Throws if no identifier is resolvable, or if the update data contains column names that aren't defined in `$updatable`.

> **Note:** Attributes are synchronized with the current model after the record is updated.

***

### find

Finds a single record by its primary key. If no identifier is provided, the model's current identifier is used.

```php
public function find(
    string|int|null $identifier = null,
    ?array $columns = null,
    ?string $cacheKey = null
): mixed
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$identifier` | `string&#124;int&#124;null` | Record identifier. If `null`, the model's current identifier is used (default `null`). |
| `$columns` | `array<int,string>&#124;null` | Columns to retrieve. Defaults to the model's configured `$columns`. |
| `$cacheKey` | `?string` | Optional cache key. If `null`, a stable cache key is generated automatically (default `null`). |

**Return:**

`mixed` - Return the matching record based on the configured result type, or `null` when no identifier is available.

**Throw Exception:**

[Luminova\Exceptions\DatabaseException](/error-handling/exception-classes.md#databaseexception) - Throws if the query fails.

***

### all

Selects all records from the model's database table.

```php
public function all(
    ?array $columns = null,
    ?int $limit = null,
    int $offset = 0,
    ?string $cacheKey = null
): Collection
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$columns` | `array<int,string>&#124;null` | Columns to retrieve. Defaults to the model's configured `$columns`. |
| `$limit` | `?int` | Maximum number of records to return. If `null`, no limit is applied (default `null`). |
| `$offset` | `int` | Number of records to skip before returning results (default `0`). |
| `$cacheKey` | `?string` | Optional cache key. If `null`, a stable cache key is generated automatically (default `null`). |

**Return:**

`Collection` - Return the selected records wrapped in a `Collection`.

**Throw Exception:**

[Luminova\Exceptions\DatabaseException](/error-handling/exception-classes.md#databaseexception) - Throws if the query fails.

***

### select

Select records from the model's database table, optionally filtered by primary key.

```php
public function select(
    array|string|int|null $identifier = null,
    ?array $columns = null,
    ?int $limit = 20,
    int $offset = 0,
    ?string $cacheKey = null
): mixed
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$identifier` | `array<array-key,mixed>&#124;string&#124;int&#124;null` | Record identifier or list of identifiers. If `null`, all records are selected (default `null`). |
| `$columns` | `array<int,string>` | Columns to retrieve. Defaults to the model's configured `$columns`. |
| `$limit` | `?int` | Select result limit (default: `20`). If `null`, no limit is applied. |
| `$offset` | `int` | Select limit offset (default: `0`). |
| `$cacheKey` | `?string` | Optional cache key. If `null`, a stable cache key is generated automatically (default `null`). |

**Return:**

`mixed` - Return selected records based on the configured result type, or `false` on failure.

**Throw Exception:**

[Luminova\Exceptions\DatabaseException](/error-handling/exception-classes.md#databaseexception) - Throws if the query fails.

***

### search

Searches records using the model's configured searchable columns (`$searchable`). Returns `false` immediately when the keyword is empty or no searchable columns are configured.

```php
public function search(
    string $keyword,
    ?array $columns = null,
    string $pattern = Builder::SEARCH_CONTAINS,
    bool $splitKeyword = false,
    bool $caseSensitive = false,
    int $limit = 100,
    int $offset = 0,
    ?string $collation = null,
    ?string $cacheKey = null
): mixed
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$keyword` | `string` | The keyword or phrase to search for. |
| `$columns` | `array<int,string>&#124;null` | Columns to retrieve. Defaults to the model's configured `$columns`. |
| `$pattern` | `string` | Search pattern to apply (default: `Builder::SEARCH_CONTAINS`). |
| `$splitKeyword` | `bool` | Whether to split a multi-word keyword into separate search terms (default `false`). |
| `$caseSensitive` | `bool` | Whether matching should consider character case (default `false`). |
| `$limit` | `int` | Maximum number of records to return (default: `100`). |
| `$offset` | `int` | Number of records to skip before returning results (default `0`). |
| `$collation` | `?string` | Optional comparison collation (e.g, `utf8mb4_bin`) (default `null`). |
| `$cacheKey` | `?string` | Optional cache key. If `null`, a stable cache key is generated automatically (default `null`). |

**Return:**

`mixed` - Returns matching records based on the configured model result type, or `false` when the keyword is empty or no searchable columns are configured.

**Throw Exception:**

[Luminova\Exceptions\DatabaseException](/error-handling/exception-classes.md#databaseexception) - Throws if query execution fails.

**Example** - Search customers by configured searchable columns:

```php
Customers::search('peter');
```

**Example** - Search with split keywords and case-sensitive matching:

```php
Customers::search(
    'jane doe',
    splitKeyword: true,
    caseSensitive: true,
    collation: 'utf8mb4_bin'
);
```

***

### delete

Deletes a single record from the model's table by primary key. If no identifier is provided, the current model identifier is used. When the deleted identifier matches the current model's identifier, the model's attributes are cleared. Ignored when the model is read-only.

```php
public function delete(string|int|null $identifier = null): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$identifier` | `string&#124;int&#124;null` | Record identifier to delete. If `null`, the current model identifier is used. |

**Return:**

`bool` - Return `true` if the record was deleted successfully, otherwise `false`.

**Throw Exception:**

[Luminova\Exceptions\DatabaseException](/error-handling/exception-classes.md#databaseexception) - Throws if the query fails.

**See Also:** `purge()` - To clear cache if any.

***

### deleteMany

Deletes multiple records from the model's database table by a list of primary key identifiers. Ignored when the model is read-only.

```php
public function deleteMany(array $identifiers, ?int $limit = null): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$identifiers` | `array<int,string&#124;int>` | List of record identifiers to delete. |
| `$limit` | `?int` | Maximum number of records to delete. |

**Return:**

`bool` - Return `true` if one or more records were deleted, otherwise `false`.

**Throw Exception:**

[Luminova\Exceptions\DatabaseException](/error-handling/exception-classes.md#databaseexception) - Throws if the query fails.

***

### deleteAll

Deletes all records from the model's database table. Ignored when the model is read-only.

```php
public function deleteAll(): bool
```

**Return:**

`bool` - Return `true` if one or more records were deleted, otherwise `false`.

**Throw Exception:**

[Luminova\Exceptions\DatabaseException](/error-handling/exception-classes.md#databaseexception) - Throws if the query fails.

***

### exists

Determines whether one or more records exist in the model's database table. If no identifier is provided, the current model identifier is used. Accepts a list of identifiers to check for any match.

```php
public function exists(array|string|int|null $identifier = null, ?string $cacheKey = null): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$identifier` | `array<int,string&#124;int>&#124;string&#124;int&#124;null` | Record identifier or list of identifiers to check. If `null`, the current model identifier is used (default `null`). |
| `$cacheKey` | `?string` | Optional cache key. If `null`, a stable cache key is generated automatically. |

**Return:**

`bool` - Return `true` if matching record(s) exist, otherwise `false`.

**Throw Exception:**

[Luminova\Exceptions\DatabaseException](/error-handling/exception-classes.md#databaseexception) - Throws if the query fails.

***

### total

Gets the total number of unique records in the model's database table, counted by distinct primary key values.

```php
public function total(?string $cacheKey = null): int
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheKey` | `?string` | Optional cache key. If `null`, a stable cache key is generated automatically. |

**Return:**

`int` - Return the number of unique records.

**Throw Exception:**

[Luminova\Exceptions\DatabaseException](/error-handling/exception-classes.md#databaseexception) - Throws if the query fails.

***

### count

Counts records in the model's database table. When an identifier or list of identifiers is provided, only matching records (by primary key) are counted.

```php
public function count(
    array|string|int|null $identifier = null,
    array|string $column = '*',
    bool $distinct = false,
    ?string $cacheKey = null
): int
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$identifier` | `array<int,string&#124;int>&#124;string&#124;int&#124;null` | Record identifier or list of identifiers to filter by primary key. If `null`, no identifier filter is applied (default `null`). |
| `$column` | `array<array-key,mixed>&#124;string` | The column or columns to count (default: `*`). |
| `$distinct` | `bool` | Whether to count only distinct values (default `false`). |
| `$cacheKey` | `?string` | Optional cache key. If `null`, a stable cache key is generated automatically (default `null`). |

**Return:**

`int` - Return the number of matching records.

**Throw Exception:**

[Luminova\Exceptions\DatabaseException](/error-handling/exception-classes.md#databaseexception) - Throws if the query fails.

***

### purge

Clears cached query data associated with the current model's table.

```php
public function purge(): bool
```

**Return:**

`bool` - Return `true` if cached data was cleared successfully, or if caching isn't enabled for the model. Return `false` when a cache persistent identifier could not be resolved.

***

### get

Retrieve an attribute value from the model.

```php
public function get(string $name, mixed $default = null): mixed
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | `string` | Attribute name. |
| `$default` | `mixed` | Default value returned when the attribute is missing. |

**Return:**

`mixed` - Return the attribute value, or the default value when the attribute does not exist.

***

### set

Set a model attribute value. Ignored (attribute silently skipped) if not allowed by `canHydrateAttribute()`.

```php
public function set(string $name, mixed $value): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | `string` | Attribute name. |
| `$value` | `mixed` | Attribute value. |

**Return:**

`self` - Return the current model instance.

***

### has

Determine whether the model contains the specified attribute. Attributes with `null` values are considered present.

```php
public function has(string $name): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | `string` | Attribute name to check. |

**Return:**

`bool` - Return `true` if the attribute exists, otherwise `false`.

***

### hasIdentifier

Determine whether the model has a primary-key identifier set.

```php
public final function hasIdentifier(): bool
```

**Return:**

`bool` - Return `true` if the primary-key value is set, otherwise `false`.

***

### values

Retrieve model attribute values with reset numeric keys.

```php
public function values(): array
```

**Return:**

`array<int,mixed>` - Model attribute values.

***

### keys

Retrieve all model attribute names.

```php
public function keys(): array
```

**Return:**

`array<int,string>` - List of attribute names.

***

### scan

Find the first attribute value matching a callback condition.

```php
public function scan(callable $callback): mixed
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$callback` | `callable` | Callback receiving the attribute value and name. |

**Return:**

`mixed` - Return the first matching attribute value, or `null` when no attribute matches.

***

### each

Execute a callback for each model attribute.

```php
public function each(callable $callback): static
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$callback` | `callable` | Callback receiving the attribute value and name. |

**Return:**

`static` - Return the current model instance for method chaining.

***

### sync

Synchronize model attributes with the given data. Object properties are converted to an associative array first. Only allowed attributes (per `canHydrateAttribute()`) are updated.

```php
public final function sync(array|object $attributes): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$attributes` | `array<string,mixed>&#124;object{string:mixed}` | Source data used to update model attributes. |

**Return:**

`bool` - Return `true` if at least one attribute was synchronized, otherwise `false`.

**Throw Exception:**

[Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) - Throws if the attributes are not associative, or the primary key is missing for an unidentified model.

***

### clearAttributes

Clears all model attributes while preserving the primary key value.

```php
public final function clearAttributes(): void
```

***

### toArray

Convert the model attributes into an array.

```php
public final function toArray(): array
```

**Return:**

`array<int,mixed>` - Collection items.

***

### toObject

Convert the model attributes into a standard object.

```php
public final function toObject(): object
```

**Return:**

`object` - Return an object containing the model attributes as properties.

***

### jsonSerialize

Returns model data for JSON serialization.

```php
public function jsonSerialize(): array
```

**Return:**

`array<string,mixed>` - The model attributes to encode as JSON.

**Example**:

```php
class User extends Model {
    public function jsonSerialize(): array
    {
        $attributes = parent::jsonSerialize();
        unset($attributes['password']);

        return $attributes;
    }
}
```

***

### isEmpty

Determine whether the model contains no attributes.

```php
public function isEmpty(): bool
```

**Return:**

`bool` - Return `true` when the model is empty, otherwise `false`.

***

### isReadOnly

Check if the model's table is read-only.

```php
public final function isReadOnly(): bool
```

**Return:**

`bool` - Return `true` if is read only, otherwise `false`.

***

### isSharedConnection

Determine whether the model uses a shared database connection.

```php
public final function isSharedConnection(): bool
```

**Return:**

`bool` - Return `true` when using a shared connection, otherwise `false`.

***

### canHydrateAttribute

Determine whether a column can be hydrated as a model attribute.

Checks the configured ignored column attributes based on `$ignoredColumnAttributes` list. and returns `false` when the specified column is excluded from model attribute assignment.

```php
public function canHydrateAttribute(string $attribute): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$attribute` | `string` | Database column name to check. |

**Return:**

`bool` - Return `true` if the attribute is allowed, otherwise `false`.

***

### validateColumns

Determine whether columns are allowed for a specific operation type. When no allowed columns are configured for the operation, all columns are considered valid.

```php
public function validateColumns(
    array $columns,
    string $type,
    array &$unsupported = []
): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$columns` | `array<string,mixed>&#124;array<int,string>` | Columns to validate. Associative arrays use their keys as column names. |
| `$type` | `string` | Operation type: `insert`, `update`, `search`, `select`, or `attribute` (see: `TYPE_*`). |
| `$unsupported` | `array<int,string>` | Receives, by reference, columns that are not allowed (default `[]`). |

**Return:**

`bool` - Return `true` when all columns are allowed, otherwise `false`.

***

### assertColumnsAllowed

Assert that columns are allowed for the specified operation.

Ensures that columns are allowed for the specified operation, validates the provided column names against the configured allow list and throws an exception when unsupported columns are detected.

```php
public final function assertColumnsAllowed(array $columns, string $type): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$columns` | **array<string, mixed>** | Column names and values to validate. |
| `$type` | **string** | Operation type: `insert`, `update`, `select`, or `search` (see: `TYPE_*`). |

**Throw Exception:**

[Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - Throws if the columns contain unsupported keys.

***

### useConnection

Set the database connection used by the model.

```php
public function useConnection(DatabaseDriverInterface|Connection $conn, bool $shared = true): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$conn` | `DatabaseDriverInterface&#124;Connection` | Database connection or driver instance. |
| `$shared` | `bool` | Whether the connection is shared with other operations (default: `true`). |

**Return:**

`self` - Return the current model instance.

***

### setReturn

Set the database result hydration type.

```php
public function setReturn(string $returns): static
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$returns` | `string` | Result type: `array`, `object`, `self`, or a valid class name. |

**Return:**

`static` - Return the current model instance.

> **Recommendation:** Use `self::RETURN_SELF` to always return an instance of the model class.

***

### getConnection

Retrieve the database connection assigned to the model.

```php
public final function getConnection(): DatabaseDriverInterface|Connection|null
```

**Return:**

`DatabaseDriverInterface|Connection|null` - The assigned connection instance, or null when no connection is set.

***

### getLastInsertedId

Retrieve the last inserted id from the database after `insert()` (or `create()`) is called.

```php
public function getLastInsertedId(): mixed
```

**Return:**

`mixed` - Return the last inserted id from the database.

***

### setIdentifier

Sets the current model record identifier.

```php
public final function setIdentifier(string|int $identifier): static
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$identifier` | `string&#124;int` | Record primary key value. |

**Return:**

`static` - Return the current model instance.

***

### getIdentifier

Retrieves the current model record identifier.

```php
public final function getIdentifier(): string|int|null
```

**Return:**

`string|int|null` - Return the current record identifier, or `null` when none has been assigned.

***

### getCachePersistentId

Retrieve the persistent identifier used as the cache folder/namespace for this model.

```php
public final function getCachePersistentId(): ?string
```

**Return:**

`string|null` - Return the cache persistent identifier, or `null` when caching is disabled (`$cacheable = false`).

***

### serialize

Serialize model attributes into a PHP serialized string.

```php
public function serialize(): string
```

**Return:**

`string` - Return the serialized model attributes.

***

### unserialize

Restore model attributes from a PHP serialized string.

```php
public function unserialize(string $data): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | `string` | Serialized model attributes. |

**Throw Exception:**

[Luminova\Exceptions\UnexpectedValueException](/error-handling/exception-classes.md#unexpectedvalueexception) - Throws if the serialized data does not contain an array of model attributes.

---

## Overriding Model Magic Methods

The model relies on PHP magic methods for core functionality. If you override these methods in a custom model, preserve the parent implementation unless you intentionally want to replace its behavior.

When adding custom behavior, you can call the parent method **before or after** your logic depending on the required behavior. For methods that provide a fallback mechanism, delegate to the parent when your custom logic does not handle the operation.

### __construct()

Used to initialize the model. Call the parent constructor to preserve the model's internal initialization.

```php
public function __construct(array|object|string|int|null $attributes = null)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$attributes` | `array<string,mixed>&#124;object{string:mixed}&#124;string&#124;int&#124;null` | Optional record identifier or initial model attributes (default `null`). |

---

### __get()

Handles access to inaccessible or undefined properties. Return your custom value when applicable; otherwise, delegate to the parent implementation.

```php
public function __get(string $name): mixed
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | `string` | Attribute name to retrieve. |

**Return:**

`mixed` - Returns the attribute value or `null` if it does not exist.

---

### __set()

Handles assignment to inaccessible or undefined properties. Handle custom properties in the child class and delegate all other properties to the parent.

```php
public function __set(string $name, mixed $value): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | `string` | Attribute name to assign. |
| `$value` | `mixed` | Attribute value. |

---

### __call()

Handles calls to inaccessible or undefined instance methods. Handle custom methods locally and delegate unresolved calls to the parent implementation.

```php
public function __call(string $method, array $arguments): mixed
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$method` | `string` | Method name being called. |
| `$arguments` | `array<int,mixed>` | Arguments passed to the method. |

**Return:**

`mixed` - Returns the result returned by the forwarded method call.

### __callStatic()

Handles calls to inaccessible or undefined static methods. Handle custom static methods locally and delegate unresolved calls to the parent implementation.

```php
public static function __callStatic(string $method, array $arguments): mixed
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$method` | `string` | Method name being called. |
| `$arguments` | `array<int,mixed>` | Arguments passed to the method. |

**Return:**

`mixed` - Returns the result returned by the forwarded method call.

--

### Calling the Parent Before or After

The parent method does not always have to be called at the same point. Choose the order based on whether the child logic should run before or after the model's built-in behavior.

**Parent first:**

```php
public function __set(string $name, mixed $value): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | `string` | Attribute name to assign. |
| `$value` | `mixed` | Attribute value. |

**Custom logic first:**

```php
public function __set(string $name, mixed $value): void
{
    // Custom processing.

    parent::__set($name, $value);
}
```

**Custom handling with parent fallback:**

```php
public function __call(string $name, array $arguments): mixed
{
    if ($name === 'customMethod') {
        return $this->customMethod(...$arguments);
    }

    return parent::__call($name, $arguments);
}
```

> **Warning:**
>
> Do not omit the parent call unless you intentionally want to replace the inherited behavior.
> In particular, omitting `parent::__construct()` can prevent the model from being properly initialized.
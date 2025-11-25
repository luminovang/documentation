# Calling PHP Functions with the Luminova Helper

***

## Overview

Call a PHP function by name with `Luminova\Funcs\func()`, and organize application utilities in your own class.

***

## Introduction

`func()` resolves a PHP function by name, forwards its arguments, and returns the result. Define reusable application-specific static methods in `app/Utils/Functions.php` and call them through `App\Utils\Functions`.

```php
use function Luminova\Funcs\func;

$normalized = func('strtoupper', 'ready');
echo $normalized; // READY
```

## Function Definition

```php
function func(string $function, mixed ...$arguments): mixed
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$function` | `callable-string` | Function name. |
| `$arguments` | `mixed` | Arguments forwarded to the function. |

**Return:**

`mixed` - Returns the function result.

**Throws:**

- [RuntimeException](/error-handling/exception-classes.md#runtimeexception) if the function is unavailable or disabled.

Use the dedicated classes for [IP addresses](/http-request-handling/client-ip-address.md), [filesystem operations](/storages-files-directories/filesystem-operations.md), and [math helpers](/utilities/math-operations.md).
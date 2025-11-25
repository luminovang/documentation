# Method-Based Routing

***

## Overview

Register HTTP routes and CLI command groups in route files. Map URI prefixes to route contexts and configure an optional error handler for each context.

***

## Introduction

Luminova **Method-Based Routing** allows you to define routes by calling methods on the `Luminova\Routing\Router` class.
Each route is mapped using an HTTP request verb (`GET`, `POST`, `PUT`, etc.) or **CLI-specific methods**, instead of using attributes.

This approach is simple, explicit, and easy to debug.

Routes are strictly defined inside the `/routes/` directory.
You can either:

* Place routes in the default files:

  * `/routes/web.php`
  * `/routes/api.php`
  * `/routes/cli.php` (for CLI commands)
* Or split routes into multiple files, where the **file name represents the URL prefix**. This improves performance by loading only what is needed.

***

## Prefix Configuration

Method-Based Routing supports **URI prefixes**.
Prefixes allow the router to load only the relevant route file instead of loading every route into memory and searching through them.

This reduces overhead and improves performance, especially in large applications.

Prefixes are configured in `/public/index.php`, using either:

* An **Array Configuration:** for simplicity and performance.
* Or **`Luminova\Routing\Prefix` objects** with named constructor arguments.

Set `feature.route.attributes = false` in `.env` and pass the context list to `Router::context()` in `public/index.php`.

***

> **Important Notes:**
>
> * The **prefix name must match the route file name** inside `/routes/`.
>  For example, a prefix of `api` must map to `/routes/api.php`.
> * Any configured error handler (such as `onApiError`) must exist in the target controller class (for example, `App\Errors\Controllers\AppError` or your custom error controller).

***

## Examples

This approach keeps your codebase clean by **separating routing concerns by context**.
Each context clearly defines its URI prefix and error handler, making the routing setup easy to scan and understand at a glance.

***

### Using the Prefix Class

When you use the `Prefix` class, any request that starts with a given prefix is automatically routed to the matching file inside `/routes/`.

For example, all requests starting with `/api` will load routes from `/routes/api.php`.

The `Prefix` class accepts a prefix, an optional error handler, and an optional command-context flag.

* **$prefix** (`string`)
  The URI prefix name.

* **$onError** (`Closure | array<int, string> | null`)
  An optional 404 error handler for this route context.

```php
// /public/index.php

use Luminova\Boot;
use Luminova\Routing\Prefix;
use App\Errors\Controllers\AppError;

Boot::http()->router->context([
    new Prefix(Prefix::WEB,   [AppError::class, 'onWebError']),
    new Prefix(Prefix::API,   [AppError::class, 'onApiError']),
    new Prefix('admin',       [AppError::class, 'onAdminError']),
    new Prefix(Prefix::CLI, isCommand: true),
    // ...
])->run();
```

> This method is explicit and easy to follow, especially when working with a small to medium number of route groups.

***

### Using Array Configuration

You can also define prefixes using associative arrays.
Pass a list of context arrays to `context()`.

Each array supports the following keys:

* **prefix** (`string`)
  The URI prefix name.

* **onError** (`Closure | array | null`)
  Optional 404 error handler for this context.

```php
// /public/index.php

use Luminova\Boot;
use App\Errors\Controllers\AppError;

Boot::http()->router->context([
    [
        'prefix' => 'web',
        'onError' => [AppError::class, 'onWebError']
    ],
    [
        'prefix' => 'api',
        'onError' => [AppError::class, 'onApiError']
    ],
    [
        'prefix' => 'admin',
        'onError' => [AppError::class, 'onAdminError']
    ],
    [
        'prefix' => 'cli',
        'isCommand' => true
    ],
    // ...
])->run();
```

***

#### Tip

* Use **Prefix objects** when you want clearer intent, type safety, and better IDE support.
* Use **array configuration** for contexts already defined as arrays.

> Both approaches work the same way at runtime—choose the one that best fits your project size and style.

***

## HTTP Request Handling

### HTTP Controller Class

You can define a controller class **without using attributes**.
[Controllers](/abstract-controller-classes/base-http-controllers.md) handle requests for a specific context or route prefix.

```php
// /app/Controllers/Http/AdminController.php
namespace App\Controllers\Http;

use Luminova\Base\Http\AbstractController;

class AdminController extends AbstractController
{
    /**
     * Optional setup when the controller is created.
     * Here, we set a subfolder for admin-related templates.
     * All templates will resolve from "/resources/Views/admin/".
     */
    protected function onCreate(): void
    {
        $this->tpl->setFolder('admin');
    }

    /**
     * Handle login requests.
     *
     * @return int Status code indicating success or failure.
     */
    public function login(): int
    {
        // Perform login logic
        return STATUS_SUCCESS;
    }

    /**
     * Display the dashboard view.
     *
     * @return int Status code
     */
    public function dashboard(): int
    {
        return $this->view('dashboard');
    }
}
```

> * Methods in the controller map to routes defined in the route file (e.g., `/routes/admin.php`).
> * `onCreate()` is optional and is useful for setup like specifying a template folder.

***

### HTTP Route Prefix Context File

After registering a route prefix in `public/index.php`, you must create a **matching route file** inside the `/routes/` directory.
The file name **must be the same as the prefix name** for the router to load it correctly.

For example, if you register the prefix `admin`, create the file `/routes/admin.php`.

```php
// /routes/admin.php
/**
 * The following variables are available in this file:
 *
 * @var \Luminova\Foundation\Core\AbstractApplication $app  The application instance.
 * @var string $prefix  The selected route context prefix.
 */
use Luminova\Routing\Router;

Router::get('/admin/', 'AdminController::login');
Router::get('/admin/dashboard', 'AdminController::dashboard');
```

**Examples:**

Once this file exists, **any request that starts with `/admin`** will automatically load and use the routes defined in `admin.php`.

* `https://example.com/admin`
* `https://example.com/admin/foo`
* `https://localhost/example.com/public/admin` (Development)

***

## CLI Command Handling

The **CLI commands** uses a dedicated controller class and route context, similar to HTTP controllers but designed for command-line usage.

***

### CLI Controller Class

A [CLI controller](/abstract-controller-classes/base-routable-cli-command-controllers.md) defines the group, command name, description, usages, and methods for handling commands.

```php
// /app/Controllers/Cli/CommandController.php
namespace App\Controllers\Cli;

use Luminova\Command\Terminal;
use Luminova\Base\Cli\AbstractController;

class CommandController extends AbstractController
{
    /**
     * CLI command group name.
     * Commands in the same group are organized together.
     */
    protected string $group = 'demo';

    /**
     * Command name.
     */
    protected string $name  = 'demo-command';

    /**
     * Usage instructions.
     * Shows users how to execute this command.
     */
    /**
     * @var array<int|string, string>|string
     */
    protected array|string $usages  = [
        'php index.php demo <command> <arguments>'
    ];

    /**
     * Command description.
     * Brief explanation of what the command does.
     */
    protected string $description = 'This CLI demo command.';

    /**
     * Display help message for the command.
     *
     * @param array<string, mixed> $helps Help arguments or options.
     * @return int STATUS_ERROR to use default CLI help behavior.
     */
    public function help(array $helps): int
    {
        return STATUS_ERROR;
    }

    /**
     * Demo "hello" command.
     *
     * @return int STATUS_SUCCESS if command succeeds, STATUS_ERROR on failure
     */
    public function hello(): int
    {
        $message = $this->input->getAnyOption('message', 'm', 'Hello World!');

        // Output message to terminal (optionally colorized)
        Terminal::write($message);

        return STATUS_SUCCESS;
    }
}
```

***

### CLI Route Prefix Context File

The `/routes/cli.php` file registers CLI commands to their controller methods using the router.

```php
// /routes/cli.php
/**
 * Available variables in this file:
 *
 * @var \Luminova\Foundation\Core\AbstractApplication $app  The application instance.
 * @var string $prefix  The selected route context prefix.
 */

use Luminova\Routing\Router;

Router::group('demo', static function(): void {
    Router::command('hello', 'CommandController::hello');
});
```

**Usage:**

The CLI command is executed using:

```bash
cd /public
php index.php demo hello --message="Command Example Message"
```

This example allows:

* Grouping related CLI commands (`demo` group in this case)
* Mapping commands to controller methods
* Automatic handling of CLI arguments and options

***

## Class Definition

* Full namespace: `Luminova\Routing\Prefix`
* This class is final.

The `Prefix` class defines a **routing context** for a specific URI prefix, linking it to a route file and optional error handler.

***

## Constants

### Predefined Prefixes

Luminova reserves some common URI prefixes. You can define your own, but these built-ins cover most standard scenarios:

| Constant  | Value     | Reserved | Description                                    |
| :-------- | :-------- | :------- | :--------------------------------------------- |
| `WEB`     | `web`     | Yes      | Default prefix for standard HTTP request URIs. |
| `CLI`     | `cli`     | Yes      | Default prefix for all CLI commands.           |
| `APP_API` | `__app+api__` | Yes | Uses the application’s configured API prefix. |
| `API`     | `api`     | No       | Suggested prefix for API routes (`/api`).      |
| `PANEL`   | `panel`   | No       | Suggested prefix for control panel routes.     |
| `ADMIN`   | `admin`   | No       | Suggested prefix for admin routes (`/admin`).  |
| `CONSOLE` | `console` | No       | Suggested prefix for console routes.           |
| `WEBHOOK` | `webhook` | No       | Suggested prefix for webhook endpoints.        |

***

### WEB

This prefix applies to all HTTP URIs without a specific prefix.

* **Reserved:** cannot be renamed
* **Route file:** `/routes/web.php` (fixed)

**Example:**
`https://example.com/` → routes handled by `/routes/web.php`.

***

### API

This handles HTTP URIs starting with `api`

* **Route file:** `/routes/api.php` when using the `api` prefix

**Example:**
`https://example.com/api/users` → routes handled by `/routes/api.php`.

> **Note:**
>
> If you want to change the API prefix, you must also set the new prefix in the environment file (`app.api.prefix`).
> This ensures that Luminova correctly detects the API prefix when calling methods like `Router::isApiPrefix()` and that API request validation works as expected.

***

### CLI

Default prefix to handle all command-line routes.

* **Reserved:** cannot be renamed
* **Route file:** `/routes/cli.php` (fixed)

**Example:**
`php index.php migrate` → routes handled by `/routes/cli.php`.

***

## Methods

### __construct

Create a route context for a prefix.

```php
public function __construct(
    string $prefix = self::WEB,
    Closure|array|null $onError = null,
    bool $isCommand = false
)
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$prefix` | `string` | Context prefix. Defaults to `Prefix::WEB`. |
| `$onError` | `Closure&#124;array{0:class-string,1:string}&#124;null` | Optional error handler. |
| `$isCommand` | `bool` | Whether the context handles CLI commands. Defaults to `false`. |

***

### with

Create a context array to pass in the list supplied to `Router::context()`.

```php
public static function with(
    string $prefix = self::WEB,
    Closure|array|null $onError = null,
    bool $isCommand = false
): array
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$prefix` | `string` | Context prefix. Defaults to `Prefix::WEB`. |
| `$onError` | `Closure&#124;array{0:class-string,1:string}&#124;null` | Optional error handler. |
| `$isCommand` | `bool` | Whether the context handles CLI commands. Defaults to `false`. |

**Return:**

`array{prefix:string,onError:Closure|array{0:class-string,1:string}|null,isCommand:bool}` - A context definition with the normalized prefix, error handler, and CLI flag.
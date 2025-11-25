# HTTP Controller Class

***

## Overview

Build HTTP controllers that handle routed requests, render views, and send responses.

***

## Introduction

The **HTTP Base Controller** is the foundation for building **HTTP controllers** in Luminova.
It supports both **MVC** (Model-View-Controller) and **HMVC** (Hierarchical MVC) structures, serving as the link between your application logic and the routing system. Its primary role is to handle incoming requests and generate the correct response back to the client.

---

### What does the Base Controller do?

* **Handles Requests** - Receives and processes incoming HTTP requests.
* **Executes Application Logic** - Works with models, services, and utilities to perform operations.
* **Generates Responses** - Returns templates using the `view()` method, raw or JSON payloads using the `send()` method, or a configurable response object using `response()`.

---

### Key Features

When you extend **Base Controller**, you get built-in features that reduce repetitive code and keep your application consistent. You spend less time on setup and more time writing your app logic.

1. **Faster with Lazy Loading**

   * Properties like `$app`, `$request`, and `$input` resolve their underlying objects when accessed, saving memory and improving performance.

2. **Works Seamlessly with Routing**

   * Automatically links to Luminova's routing system.
   * Makes it easy to handle requests, validate data, and send responses.

3. **Easy to Extend and Organize**

   * Build your own controllers on top of base controller without extra setup.
   * Supports both simple MVC and more modular HMVC structures, great for small apps or large projects.

4. **Cleaner Route Definitions with PHP Attributes**

  Define routes directly in your controller with simple annotations:

  * `Luminova\Attributes\Route` - For URI routing view handling.
  * `Luminova\Attributes\Error` - For controller scope error handling.
  * `Luminova\Attributes\Prefix` - For controller scope allowed URI prefixing.

5. **Flexible Responses**

  Easily return different formats using

  * `Luminova\Template\Response` - Great for APIs, web pages, or mixed apps
  * `Luminova\Template\View` Great for Templates, Web pages or mixed apps
  * `self::send()` - Great for quickly sending a JSON, array, object, or string payload without constructing a `Response` object

---

### Routable Methods Return Type

A routable method in a controller can return:

* An **integer status exit code** (e.g., `STATUS_SUCCESS`, `STATUS_ERROR`)
* A `Luminova\Template\Response` instance
* Any class implementing `Luminova\Interface\ContentResponseInterface` or `Psr\Http\Message\ResponseInterface`

* **`STATUS_SUCCESS` (`0`)**
  The request was handled correctly, and the response was rendered successfully.

  * Common after loading a view or completing an action.
  * In middleware, this lets the request continue to the next controller or action.

* **`STATUS_ERROR` (`1`)**
  The request could not be handled properly.

  * The routing system responds with a **404 View Not Found** error.
  * Use this when processing fails, authentication blocks access, or no valid view is found.

* **`STATUS_SILENCE` (`2`)**
  The request was processed, but nothing was explicitly returned or displayed.

  * The router takes no further action.
  * Useful for background tasks, APIs with no visible output, or cases where an empty response is expected.
  * If nothing is rendered, the user may see a blank page.

---

## Examples

In Luminova, creating a controller is simple: **extend `Luminova\Base\Http\AbstractController`**.
This gives your controller built-in framework features and ensures your methods follow the correct conventions.

> **Best Practices**:
>   - Keep your controllers thin by delegating business logic to services or models.
>   - Use dependency injection where applicable.
>   - Override `onCreate` for setup tasks specific to your controller.
>   - Place your controllers in the appropriate directory based on the architecture (MVC or HMVC).
>   - Use descriptive module names for better organization.

---

### MVC Controller

A basic MVC controller example:

```php
// /app/Controllers/Http/MainController.php

namespace App\Controllers\Http;

use Luminova\Attributes\Route;
use Luminova\Attributes\Prefix;
use App\Errors\Controllers\AppError;
use Luminova\Base\Http\AbstractController;

#[Prefix(pattern: '/(:root)', onError: [AppError::class, 'onWebError'])]
class MainController extends AbstractController
{
    /**
     * Called during initialization.
     */
    protected function onCreate(): void
    {
        // Optional: initialize data here
    }

    /**
     * Index page
     */
    #[Route('/', methods: ['GET'])]
    public function index(): int
    {
        return $this->view('index');
        // Loads /resources/Views/index.php
    }

    /**
     * About page
     */
    #[Route('/about', methods: ['GET'])]
    public function about(): int
    {
        return $this->view('about');
        // Loads /resources/Views/about.php
    }
}
```

---

### HMVC Controllers

HMVC controllers are similar to MVC, but:

* Namespaces differ
* Modules require registration in the application class
* Non-root module controllers must define their module name and controllers namespace
* Each module contains it own template view directory

**Root Module Example:**

```php
// /app/Modules/Controllers/Http/MainController.php

namespace App\Modules\Controllers\Http;

use Luminova\Attributes\Route;
use Luminova\Attributes\Prefix;
use App\Errors\Controllers\AppError;
use Luminova\Base\Http\AbstractController;

#[Prefix(pattern: '/(:root)', onError: [AppError::class, 'onWebError'])]
class MainController extends AbstractController
{
    protected function onCreate(): void
    {
        // Optional initialization
    }

    /**
     * Index page
     */
    #[Route('/', methods: ['GET'])]
    public function index(): int
    {
        return $this->view('index');
        // Loads /app/Modules/Views/index.php
    }

    /**
     * About page
     */
    #[Route('/about', methods: ['GET'])]
    public function about(): int
    {
        return $this->view('about');
        // Loads /app/Modules/Views/about.php
    }
}
```

**Custom HMVC Module Example:**

```php
// /app/Modules/Post/Controllers/Http/PostController.php

namespace App\Modules\Post\Controllers\Http;

use Luminova\Attributes\Route;
use Luminova\Attributes\Prefix;
use App\Errors\Controllers\AppError;
use Luminova\Base\Http\AbstractController;

#[Prefix(pattern: '/post/(:root)', onError: [AppError::class, 'onWebError'])]
class PostController extends AbstractController
{
    protected function onCreate(): void
    {
        // Register the module (matches directory name)
        $this->tpl->setModule('Post');

        // Optional: other initialization
    }

    /**
     * Index list all posts
     */
    #[Route('/post', methods: ['GET'])]
    public function posts(): int
    {
        return $this->view('posts');
        // Loads /app/Modules/Post/Views/posts.php
    }

    /**
     * About post
     */
    #[Route('/post/(:integer)', methods: ['GET'])]
    public function about(int $postId): int
    {
        return $this->view('post');
        // Loads /app/Modules/Post/Views/post.php
    }
}
```

#### Register Custom Module Namespace

Register namespace for **HMVC Post** module controllers:

```php
// /app/Application.php

namespace App;

use \Luminova\Foundation\Core\AbstractApplication;

class Application extends AbstractApplication
{
    protected function onCreate(): void
    {
        $this->router->addNamespace('\\App\\Modules\\Post\\Controllers\\');
    }
}
```

---

### View Template

Example of a simple template file for an index page:

```html
<!-- File: resources/View/index.php -->
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Index Example</title>
</head>
<body>
    Current Theme: <?= $this->_theme; ?>
</body>
</html>
```

---

## Template Handling

### Rendering a View

Render a template by passing its name **without the `.php` extension**:

```php
#[Route('/', methods: ['GET'])]
public function mainIndex(): int
{
    return $this->view('index', [
        'theme' => 'dark'
    ], 'html', 200);
}
```

Using the view template instance:

```php
#[Route('/', methods: ['GET'])]
public function mainIndex(): int
{
    return $this->tpl->view('index', 'html')->render([
        'theme' => 'dark'
    ], 200);
}
```

---

### Returning View Content

If you want the rendered content **without sending it directly**, use `contents()`:

```php
#[Route('/', methods: ['GET'])]
public function mainIndex(): int
{
    $content = $this->contents('index', [
        'theme' => 'dark'
    ], 'html', 200);

    // You can process or log $content here
    return $content !== null ? STATUS_SUCCESS : STATUS_SILENCE;
}
```

Equivalent using the controller’s view instance:

```php
#[Route('/', methods: ['GET'])]
public function mainIndex(): int
{
    $content = $this->tpl->view('index', 'html')->contents([
        'theme' => 'dark'
    ], 200);
    // Handle contents

    return STATUS_SILENCE;
}
```

> Useful for sending templates as emails or saving output for later.

---

## Response Handling

### Sending a Quick Response

For simple string, array, or object payloads, use `send()`. Non-string payloads are automatically JSON encoded:

```php
#[Route('/foo', methods: ['GET'])]
public function foo(): int
{
    return $this->send([
        'status' => 'ok',
        'message' => 'Account created'
    ], [], 200);
}
```

### Returning a Response Object

You can return a `Response` object directly:

```php
use Luminova\Template\Response;
use Luminova\Interface\ContentResponseInterface;

#[Route('/foo', methods: ['GET'])]
public function foo(): ContentResponseInterface
{
   return new Response(status: 200, content: ['data' => 'Hello World!']);

   // Alternative using helper:
   // return \Luminova\Funcs\response()->setContent(['data' => 'Hello World!']);
}
```

### Middleware

Return a response from middleware logic:

```php
use Luminova\Template\Response;
use Luminova\Interface\ContentResponseInterface;

#[Route('/(:root)', methods: ['ANY'], middleware: Route::BEFORE_MIDDLEWARE)]
public function middleware(): ContentResponseInterface|int
{
    // Assuming session is initialized in "App/Application" class
    if ($this->app->session->isOnline()) {
        return STATUS_SUCCESS;
    }

    return new Response(status: 401, content: ['error' => 'Access Denied!']);

    // Or return status error
    // return STATUS_ERROR;
}
```

> **Note**
>
> Returning `Response` in middleware authentication, validates HTTP status code between `200–299`
> as successful while other status code are considered as failed.

### API Response

Customize responses using `Luminova\Template\Response`:

```php
#[Route('/', methods: ['GET'])]
public function mainIndex(Luminova\Template\Response $response): int
{
    return $response->setStatus(200)
        ->setHeader('Content-Type', 'application/json')
        ->json([
            'foo' => 'Bar'
        ]);

    // Alternative using helper:
    // return Luminova\Funcs\response(200)->json(['foo' => 'Bar']);
}
```

> For more view response handling, see [View Response Handling](/templates/template-response-handling.md) documentation.

***

## Class Definition

* Full namespace: `Luminova\Base\Http\AbstractController`
* This class implements [Luminova\Interface\RoutableInterface](/interfaces/classes.md#routableinterface)
* This class is abstract.

***

## Properties

### allowIncludes

Allow direct PHP include and require statements in this controller.

When enabled, the debugger skips direct include/require enforcement for this controller during development.

```php
protected bool $allowIncludes = false;
```

Use the `Luminova\Attributes\AllowIncludes` class attribute for the class-scope equivalent.

---

### request

The instance of HTTP request object (lazy).

```php
protected readonly LazyObjectInterface $request;
```

For more information, see [HTTP Request Handling](/http-request-handling/request-object.md) documentation.

---

### input

The instance of user-input validation class (lazy).

```php
protected readonly LazyObjectInterface $input;
```

For documentation see [Input Validation Class](/security-validations/input-validation.md)

---

### app

The instance of application class (lazy).

```php
protected readonly LazyObjectInterface $app;
```

For more details, see [Core Application Class](/foundation-classes/abstract-core-application-class.md) and [Application Kernel](/foundation-classes/abstract-service-kernel.md) documentation

---

### tpl

The instance of template view class (lazy).

```php
protected readonly LazyObjectInterface $tpl;
```

For more details, see [Template View Rendering](/templates/template-view-rendering.md), documentation.

***

## Methods

### __construct

Initialize the application, request, validation, and view dependencies, then invoke `onCreate()`.

```php
public function __construct()
```

---

### response

Create a response object with an HTTP status and optional headers, minification, and compression. Use the returned object to set content and return it from a route or call `output()` to send it.

```php
protected final function response(
    int $status = 200,
    array $headers = [],
    bool $minify = false,
    bool $compress = false
): Response
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$status` | `int` | HTTP status code (default `200`). |
| `$headers` | `array<string, mixed>` | Headers keyed by name (default `[]`). |
| `$minify` | `bool` | Enable content minification (default `false`). |
| `$compress` | `bool` | Enable compression (default `false`). |

**Return:**

`Response` - The configured template response.

***

### view

Render a template and send the output.

This method will renders the given template and writes the result to the response output (browser or other runtime).

```php
protected final function view(
    string $template,
    array $options = [],
    string $type = View::HTML,
    int $status = 200
): int
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$template` | **string** | The template file name without the extension (e.g., `index`). |
| `$options` | **array<string, mixed>** | Optional scope data to pass to the template. |
| `$type` | **string** | The template content type (default: `View::HTML`). |
| `$status` | **int** | HTTP status code to response (default: `200` OK). |

**Return:**

`int` - Return one of the following status codes:
   - `STATUS_SUCCESS` if the view is rendered successfully,
   - `STATUS_SILENCE` if rendering is suppressed or fails silently.

**Examples:**

Render view within controller method:

```php
$this->view(
    'template-name',
    ['title' => 'Welcome'],
    View::HTML,
    200
);
```

Equivalent to the above example:

```php
$this->tpl->view('template-name')
    ->render(['title' => 'Welcome']);
```

***

### send

Send a response from a controller.

Accepts string, array, or object payloads. Non-string values are automatically encoded to JSON using safe encoding options.

**JSON encoding rules:**

- Throws an exception on encoding failure.
- Preserves Unicode characters.
- Preserves forward slashes.
- Includes the `JSON_BIGINT_AS_STRING` flag in the default encoder options.

**Response processing:**

- Supports optional HTML minification.
- Supports optional response compression.

```php
protected final function send(
    object|array|string $body,
    array $headers = [],
    int $status = 200,
    bool $minify = false,
    bool $compress = false
): int
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$body` | `object&#124;array<array-key, mixed>&#124;string` | Response payload. Non-string values are JSON encoded. |
| `$headers` | **array<string, mixed>** | Response headers. When `$body` is not a string, `Content-Type` defaults to `application/json` unless explicitly set. |
| `$status` | **int** | HTTP status code (default: `200`). |
| `$minify` | **bool** | Enable response content minification (default: `false`). |
| `$compress` | **bool** | Enable response compression (default: `false`). |

**Return:**

`int` - Response execution status. The `$status` argument sets the HTTP status sent with the response.

**Throws:**

- [Luminova\Exceptions\JsonException](/error-handling/exception-classes.md#jsonexception) - Thrown when JSON encoding of a non-string payload fails.

**Examples:**

```php
#[Route('/foo')]
public function fooView(): int
{
    return $this->send(
        ['status' => 'ok', 'message' => 'Account created'],
        ['Content-Type' => 'application/json'],
        200
    );
}
```

***

### contents

Render a template and return its output as a string.

Unlike the `view` method, the `contents` method will render the specified template and return the output instead of sending it to the response output.

**View Types:**

Any of these types are supported view type argument for `contents` and `view` method.

- `html` - View will render HTML content.
- `json` - View will render JSON content.
- `text` - View will render Plain text content.

See documentation for more information about [Template View Class](/templates/template-view-rendering.md).

```php
protected final function contents(
    string $template,
    array $options = [],
    string $type = View::HTML,
    int $status = 200
): ?string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$template` | **string** | The template file name without the extension (e.g., `index`). |
| `$options` | **array<string, mixed>** | Optional scope data to pass to the template. |
| `$type` | **string** | The template content type (default: `View::HTML`). |
| `$status` | **int** | HTTP status code used during rendering (default: `200` OK). |

**Return:**

`?string` - Returns the rendered template content, or `null` if nothing is produced.

**Examples:**

Process view and return contents:

```php
$content = $this->contents('view-name', ['title' => 'Welcome'], View::HTML, 200);
```

Equivalent to the above example:

```php
$content = $this->tpl->view('view-name')
   ->contents(['title' => 'Welcome'], 200);
```

***

### onCreate

The `onCreate` method in the controller serves as an alternative to `__construct`. It is invoked after the controller class has completed its initialization via the constructor method. When using this method for initialization, there is no need to explicitly call `parent::__construct()`.

```php
protected function onCreate(): void
```

***

### onDestroy

The `onDestroy` method in the controller acts as an alternative to `__destruct`. It is called after the `__destruct` method has completed its execution.

```php
protected function onDestroy(): void
```

***

### onMiddlewareFailure

Handles the failure of the `middleware` check in the controller.
Invoked when the `middleware` method returns `STATUS_ERROR`, this allows you render a custom view or display an error message.

```php
protected function onMiddlewareFailure(
    string $uri,
    array $metadata
): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$uri` | **string** | The request URI, useful for logging or triggering an error view. |
| `$metadata` | **array<string, mixed>** | Information about the class where the middleware check failed. |

**Example:**

Render View on Middleware Failure

```php
namespace App\Controllers\Http;

use Luminova\Base\Http\AbstractController;
use Luminova\Attributes\Route;
use Luminova\Attributes\Prefix;

#[Prefix('/account/(:base)')]
class AccountController extends AbstractController
{
    #[Route('/account/(:root)', methods: ['ANY'], middleware: Route::BEFORE_MIDDLEWARE)]
    public function middleware(): int
    {
        return $this->app->session->isOnline()
            ? STATUS_SUCCESS
            : STATUS_ERROR;
    }

    protected function onMiddlewareFailure(string $uri, array $metadata): void
    {
        $this->view('login');
    }
}
```
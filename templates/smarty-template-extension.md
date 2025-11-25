# Smarty Template Engine Extension

***

## Overview

Render Smarty templates with Luminova’s view context and template helpers.

***

## Introduction

Luminova’s **Smarty Template Extension** exposes view options through the Smarty template context and registers helpers such as `static`, `new`, `fn`, and `const`.

The extension uses `{{` and `}}` as its default delimiters and disables Smarty’s Auto Literal setting.

**Example**

Write `{{ foo }}` to access a template variable.

---

### Smarty Support

Luminova’s Smarty extension works with **Smarty Version: `5.7`**, if you use a newer version and your application begins to break, downgrade back to version **5.7**.
For full Smarty documentation, see the official website: [https://smarty-php.github.io/smarty](https://smarty-php.github.io/smarty)

Install Smarty with Composer:

```bash
composer require "smarty/smarty"
```

---

Select `'smarty'` in [Template Configuration](/application-configurations/template#lmv-docs-templateengine). See [Template View Rendering](/templates/template-view-rendering.md) for passing controller data to the template.

---

### Template Context Object

In **Luminova Smarty**, the template context is exposed through a single `$self` object.
This works much like Luminova’s default PHP template system, where your view options and the view object itself are isolated and accessed through `$self`.

So anything you pass from your controller—plus default view options, can be reached using `$self->property` or `$self.method()`.

**Example:**

```php
namespace App\Controllers\Http;

use Luminova\Base\Http\AbstractController;

class MainController extends AbstractController
{
    public function index(): int 
    {
        return $this->view('index', [
            'name' => 'Peter',
            'age' => 34
        ]);
    }
}
```

**Accessing passed options in the template**

```tpl
{{ $self.name }}
{{ $self.age }}
```

**Default options always available**

```tpl
{{ $self.title }}
{{ $self.asset }}
{{ $self.href }}
```

**Accessing the view object**

```tpl
{{ $self->getOptions() }}
{{ $self->getOption('title') }}
{{ $self.app.session->isOnline() }}
```

---

### Deep Object Chaining

In standard Smarty, you **cannot** freely chain through nested objects unless you first assign each level to its own Smarty variable. For example, accessing the session username normally requires multiple assignments:

```tpl
{{ $self.app assign='app' }}
{{ $app.session assign='session' }}

{{ $session->get('username') }}
```

Luminova’s Smarty Proxy removes this limitation.
You can access deep objects and call their methods directly, without assigning anything:

```tpl
{{ $self.app.session->get('username') }}
```

In regular Smarty, this direct chaining is not possible, you must assign each object to a variable before you can reach the next level.

> **Note:**
> Deep object chaining only works with **public properties and methods on the `App\Application` class**, **Exported** classes, **template options**, and the **`Luminova\Template\View` object**.
> External classes registered as globals, or standard Smarty plugins **do not use the Luminova template proxy**, so they will not support this extended chaining behavior.

---

### Exporting Properties and Classes

If you still use the older “export to view” style, you can expose any class to all templates from the controller before rendering.

```php
namespace App\Controllers\Http;

use App\Utils\Example;
use App\Utils\StaticExample;
use Luminova\Base\Http\AbstractController;

class ExportExampleController extends AbstractController 
{
    protected function onCreate(): void
    {
        $this->tpl->export(Example::class, 'example'); 
        $this->tpl->export(StaticExample::class);
    }
}
```

**Accessing exported classes in Smarty templates**

```tpl
{{ $self.example->getValue() }}
{{ $self.StaticExample::getValue() }}
```

---

### Calling Static Classes

In **Luminova Smarty**, you can call static methods in two ways:

1. **Register the class** inside `App\Config\Templates\Smarty\Extensions` → `registerClasses()`.
   This allows you to call it using an alias.

2. **Call it directly using the `static` helper** with the full namespace.
   This does not require registration, avoids unnecessary class initialization, and is usually the leaner choice.

The helper follows this signature:

```text
function static(string $class, string $member, mixed ...$arguments): mixed
```

**Parameters**

| Parameter    | Type   | Description                                     |
| ------------ | ------ | ----------------------------------------------- |
| `$class`     | string | Fully qualified class name or registered alias. |
| `$member`    | string | The static property or method name to call.     |
| `$arguments` | mixed  | Optional method arguments.                      |

> **Note**
> `static()` is not a real PHP function.
> It only exists inside Smarty templates. You cannot call it in PHP code.

**Examples:**

**Calling a registered class (from `registerClasses` in**
`/app/Config/Templates/Smarty/Extensions.php`)**

```tpl
{{ static('Example', 'getName') }}
```

**Set a value and assign it**

```tpl
{{ static('Example', 'setName', 'Peter') assign='example' }}
{{ $example->getName() }}
```

**Call a static method directly using the full namespace**

```tpl
{{ static('App\\Utils\\Example', 'getName') }}
```

```tpl
{{ static('\\App\\Utils\\Example' 'setName', 'names') assign = 'example' }}
{{ $example->getName() }}
```

---

### Instantiate a Class Object

In **Luminova Smarty**, you can create a new class instance inside a template in two ways:

1. **Register the class alias** in `App\Config\Templates\Smarty\Extensions::registerClasses()`. Use `registerObjects()` to expose an already constructed object.
   This allows you to use a short alias.

2. **Use the full namespace** with the `new` helper.
   This avoids registration and resolves the class directly if it exists. It’s also the more efficient option.

The helper follows this signature:

```text
function new(string $class, mixed ...$arguments): object
```

**Parameters**

| Parameter    | Type   | Description                                     |
| ------------ | ------ | ----------------------------------------------- |
| `$class`     | string | Fully qualified class name or registered alias. |
| `$arguments` | mixed  | Constructor arguments to pass to the class.     |

> **Note**
> `new()` is not a PHP function.
> It works only inside Smarty templates and cannot be used in PHP code.

**Examples:**

**Initialize an object using a registered alias**

```tpl
{{ new('Example', 'param') assign='example' }}
```

**Initialize an object using the full namespace**

```tpl
{{ new('\\App\\Utils\\Example') assign='example' }}
```

**Use the created object**

```tpl
{{ $example->getName() }}
```

Or access its public properties:

```tpl
{{ $example->name }}
```

---

### Call Functions

In **Luminova Smarty**, you can call functions in two ways:

1. **Register them** inside `App\Config\Templates\Smarty\Extensions` → `registerFunctions()`.
   This allows you to expose functions as filters, modifiers, plugins, or custom Smarty functions.

2. **Call them directly** using the `fn` helper.
   Luminova includes a built-in helper class,
   `Luminova\Template\Extensions\SmartyFunction`,
   which behaves much like Twig’s `\Twig\TwigFunction` to keep everything consistent.

> **Note**
> Even if you don’t wrap the function name with `fn`, Luminova will still resolve the correct function—
> including Luminova-namespaced helpers and core PHP functions.
> The `fn` helper is only needed when you explicitly want this behavior inside templates.

**Aliases:**
`func`, `function` behave exactly the same as `fn`.

The helper signature:

```text
function fn(string $function, mixed ...$arguments): mixed
```

**Parameters**

| Parameter    | Type   | Description                                                    |
| ------------ | ------ | -------------------------------------------------------------- |
| `$function`  | string | The function name (e.g., `Luminova\\Funcs\\escape`, `strlen`). |
| `$arguments` | mixed  | Optional function arguments.                                   |

> **Note**
> `fn()` is not a PHP function.
> It only works inside Smarty templates.

**Examples:**

**Call registered or global function**

```tpl
{{ myFunction() }}
{{ root('path/to/file', 'filename.json') }}
```

**Call a regular function**

```tpl
{{ fn('myFunction') }}
```

**Call a namespaced Luminova helper**

```tpl
{{ fn('Luminova\\Funcs\\root', 'path/to/file', 'filename.json') }}
```

Or call Luminova functions without namespace
```tpl
{{ fn('root', 'path/to/file', 'filename.json') }}
```

> This gives you a simple, uniform way to use PHP and Luminova helper functions directly in your templates without extra setup.

---

### Get Constants

You can access constants in Smarty using the built-in syntax:

```tpl
{{ $smarty.const.APP_NAME }}
```

Luminova also provides a `const` helper that retrieves any globally defined constant.
This helper is recommended because it keeps your templates future-proof and easier to maintain.

```text
function const(string $name): mixed
```

**Parameters**

| Parameter | Type   | Description                                                         |
| --------- | ------ | ------------------------------------------------------------------- |
| `$name`   | string | The constant name to retrieve (e.g., `APP_NAME`, `STATUS_SUCCESS`). |

**Example:**

To print your application name:

```tpl
{{ const('APP_NAME') }}
```

> Both methods work, but using the `const` helper keeps your templates consistent with other Luminova helpers.

---

## Smarty Extensions Registration Pattern

Namespace: `App\Config\Templates\Smarty\Extensions`

Luminova allows you to register custom functions for Smarty by returning an array of `SmartyFunction` objects inside your Smarty extension class. Each `SmartyFunction` maps a name used in templates to a callable handler in PHP.

### Basic Function

Here are common ways to define functions using the `Luminova\Template\Extensions\SmartyFunction` class.

**Example:**

```php
// /app/Config/Templates/Smarty/Extensions.php

namespace App\Config\Templates\Smarty\Extensions;

use Luminova\Template\Extensions\SmartyFunction;

// In registerFunctions()
return [
    new SmartyFunction('hello', static fn(string $value): string => "Hello $value")
];
```

No matter how the function is registered, it can be called in both ways:

**Function-style:** 

```tpl
{{ hello('World') }}
```

**Smarty-style:** 

```tpl
{{ hello value='World' }}
```

This will output:

```plain
Hello World
```

> The **only thing that changes** is how *your callback receives* the arguments.

---

### Functions with Parameters

Your function can receive parameters in two different ways.
It depends on how you register it and how you plan to call it.

Luminova allows you to choose between:

1. **Positional arguments** – each value is passed as a normal function argument.
2. **Named arguments** – Smarty-style: parameters arrive as one associative array.

Both styles work; you just pick what your function expects.

#### When `positional: true`

Your callback receives each parameter in order, just like a normal PHP function.

```php
// In Extensions::registerFunctions()

return [
    new SmartyFunction(
        'greet',
        function(string $name, int $age, array $tools): string {
            return "Hi, am {$name}, {$age} years. Tools: " . var_export($tools, true);
        },
        positional: true
    )
];
```

#### When `positional: false`

Your callback receives **one array** containing all parameters.

If you call the function using Smarty-style named parameters, Luminova passes them as key–value pairs.

```php
// In Extensions::registerFunctions()

return [
    new SmartyFunction(
        'greet',
        function(array $data): string {
            // You can pick values however you like:
            // Use e.g, $data['name'], $data['age'], $data['tools'] for smarty style
            [$name, $age, $tools] = array_values($data);

            return "Hi, am {$name}, {$age} years. Tools: " . var_export($tools, true);
        },
        positional: false
    )
];
```

Both result in your PHP callback receiving something like:

```php
// PHP function-style arguments
$args = ['0' => 'Peter', '1' => 20, '2' => ['PHP','JS','JAVA','SWIFT']];
```

```php
// Smarty-style arguments
$args = ['name' => 'Peter', 'age' => 20, 'tools' => ['PHP','JS','JAVA','SWIFT']];
```

**Calling function in template:**

Function-style:

```tpl
{{ greet('Peter', 20, ['PHP', 'JS', 'JAVA', 'SWIFT']) }}
```

Smarty-style:

```tpl
{{ greet name='Peter' age=20 tools=['PHP', 'JS', 'JAVA', 'SWIFT'] }}
```

Output:

```text
Hi, am Peter, 20 years. Tools: [0 => 'PHP', 1 => 'JS', 2 => 'JAVA', 3 => 'SWIFT']
```

---

### Registering a Modifiers

Modifiers work like `|upper`, `|lower`, etc.

```php
// In Extensions::registerFunctions()

return [
    new SmartyFunction('upper', 'strtoupper', SmartyFunction::MODIFIER),
    new SmartyFunction('lower', 'strtolower', SmartyFunction::MODIFIER)
];
```

Smarty template:

```tpl
{{ $self.name|upper }}
```

---

### Block Function

Block functions wrap content between opening and closing tags.

```php
// In Extensions::registerFunctions()

return [
    new SmartyFunction(
        'bold',
        static fn ($params, $content): string => $content === null ? '' : '<strong>' . $content . '</strong>',
        SmartyFunction::BLOCK
    )
];
```

Smarty template:

```tpl
{{ bold }}
This text will be bold.
{{ /bold }}
```

---

### Exposing Object Methods

If you want to expose some methods of a class for Smarty to call:

```php
// In Extensions::registerFunctions()

return [
    new SmartyFunction(
        'example',
        new App\Utils\Example(),
        type: SmartyFunction::OBJECT,
        allowedMethodsProperties: ['getName', 'setName']
    )
];
```

Template usage:

```tpl
{{ example->setName('Peter') }}
{{ $example->getName() }}
```
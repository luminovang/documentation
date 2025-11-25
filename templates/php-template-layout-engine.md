# PHP Layout Composition and Inheritance

***

## Overview

Compose PHP views from shared layouts and named sections.

***

## Introduction

Luminova’s **PHP Template Layout Engine** provides layout inheritance for views rendered by the default PHP template engine. A shared layout can define the page structure while individual templates supply or override sections such as the header or main content.

`begin()` and `end()` capture the output of a named section for the layout to render.

---

### Setup

In [Template Configuration](/application-configurations/template.md), set `enableDefaultTemplateLayout` to `true` and set [`templateEngine`](/application-configurations/template#lmv-docs-templateengine) to `'default'`. PHP templates can then access the layout through `$this->layout`. See [Template View Rendering](/templates/template-view-rendering.md) for how controllers pass data to PHP views.

**Enable Layout:**

```php
// /app/Config/Template.php

namespace App\Config;

final class Template 
{ 
  // Use PHP as the template engine
  public string $templateEngine = 'default';

  // Enable the default layout system
  public bool $enableDefaultTemplateLayout = true;
}
```

> With the layout system enabled, your PHP templates can extend layout sections in a clear and predictable way, without slowing down your application.

---

## Examples

In this example, we will create three template files inside the `/resources/Views/` directory:

* **`/layouts/scaffolding.php`** — the main layout of the application. Other templates can extend its sections.
* **`/layouts/card.php`** — a smaller reusable layout that can be imported inside the main layout.
* **`/index.php`** — the main view that a controller will render.

---

### Layout Scaffolding

The file `/resources/Views/layouts/scaffolding.php` shows how to split your layout into named sections.
These sections can then be extended or replaced by other templates.

```php
$this->layout->begin('head'); ?>
  <head>
    <link rel="stylesheet" href="<?= $this->_asset;?>css/style.css" />
    <script type="text/javascript" src="<?= $this->_asset;?>js/script.js"></script>
    <title><?= $this->_title;?></title>

    <?php $this->layout->begin('meta'); ?>
      <meta charset="utf-8"/>
      <meta name="keywords" content="php, luminova, layout"/>
    <?php $this->layout->end(); ?>
  </head>
<?php $this->layout->end(); ?>

<body>
<?php $this->layout->begin('section'); ?>
  <section>
      <p>Main Template Section</p>

      <div>
        <?= $this->layout->import('/layouts/card')->render();?>
      </div>

      <?php $this->layout->begin('aside'); ?>
        <aside>
            <h1>Right Menu</h1>
            <ul>
                <li><a href="#">Item 1</a></li>
                <li><a href="#">Item 2</a></li>
            </ul>

            <?php $this->layout->begin('button'); ?>
              <button type="button">Submit</button>
            <?php $this->layout->end(); ?>
        </aside>
      <?php $this->layout->end(); ?>
  </section>
<?php $this->layout->end(); ?>

<?php $this->layout->begin('footer'); ?>
  <footer>
      <p>&copy; Copyright 2023-2024 <a href="https://luminova.ng">Luminova</a></p>

      <?php $this->layout->begin('social'); ?>
        <ul>
          <li><a href="#">Facebook</a></li>
          <li><a href="#">Instagram</a></li>
        </ul>
      <?php $this->layout->end(); ?>
  </footer>
<?php $this->layout->end(); ?>
```

---

### Reusable Layout

This file `/resources/Views/layouts/card.php` contains a simple reusable layout.
It is imported inside the scaffolding file using `$this->layout->import()`.

```php
<table>
    <thead>
        <th>Number</th>
        <th>Description</th>
    </thead>
    <tbody>
        <?php for($i = 0; $i < 5; $i++):?>
            <tr>
                <td>#<?= $i;?></td>
                <td>This is card row <?= $i;?></td>
            </tr>
        <?php endfor; ?>
    </tbody>
</table>
```

---

### Template File

The controller-rendered template, this file `/resources/Views/index.php` extends and inherits content from both
`layouts/scaffolding.php` and `layouts/card.php`.

```php
<!DOCTYPE html>
<html>
  <?php $tpl = $this->layout->template('/layouts/scaffolding'); ?>

  <?= $tpl->extend('head'); ?>

  <body>
    <h1>On This Template:</h1>

    <?= $tpl->extend('section'); ?>
    <?= $tpl->extend('footer'); ?>
  </body>
</html>
```

#### Template Output

The above examples will generate template structure like this:

```html
<!DOCTYPE html>
<html>
  <head>
    <link rel="stylesheet" href="../public/assets/css/style.css" />
    <script type="text/javascript" src="../public/assets/js/script.js"></script>
    <title>Welcome to PHP Luminova</title>
  </head>
  <body>
    <h1>On This Template:</h1>
    <section>
        <p>Website Page Section</p>
        <div>
            <table>
                <thead>
                    <th>Number</th>
                    <th>Description</th>
                </thead>
                <tbody>
                    <tr><td>#0</td><td>This is card number 0</td></tr>
                    <tr><td>#1</td><td>This is card number 1</td></tr>
                    <tr><td>#2</td><td>This is card number 2</td></tr>
                    <tr><td>#3</td><td>This is card number 3</td></tr>
                    <tr><td>#4</td><td>This is card number 4</td></tr>
                </tbody>
            </table>            
        </div> 
    </section>
    <footer>
        <p>&copy; Copyright 2023-2024 <a href="https://luminova.ng">Luminova</a></p>
    </footer>
  </body>
</html>
```

---

### Extending Examples

You can extend the entire layout or target a specific section inside it.

#### Extend the entire layout

```php
<?= $this->layout->template('layouts/scaffolding')->render(); ?>
<?= $this->layout->import('layouts/scaffolding')->render(); ?>
```

#### Extend a specific section

Pass the section name to the `extend()` method:

```php
<?= $this->layout->template('layouts/scaffolding')->extend('section'); ?>
<?= $this->layout->import('layouts/scaffolding')->extend('section'); ?>
```

---

#### Recommendation

For large templates, it is best to organize sections in a nested structure.
You define the nesting in your layout file using `begin('name')`, and you extend nested sections using dot-notation:

* `footer`
* `footer.social`
* `footer.social.links`, etc.

When calling `end()`, you may also provide the section name. This acts as a safety check to ensure the section being closed matches the one that was opened. It helps catch mistakes early, especially in deeply nested layouts.

**Examples:**

Extending a nested section called `social`, which itself belongs to the `footer` section:

```php
<?= $this->layout->template('layouts/scaffolding')->extend('footer.social'); ?>
```

---

## Scope

### Isolation Mode

When defining **layout sections**, always use the `$this` keyword **inside layout files**, regardless of whether template isolation is enabled.

Use `$self` **only in controller-rendered templates** or when accessing the view object and application object in **isolation mode** within layout files.

**Example: Isolation Mode Enabled**

When `App\Config\Template->templateIsolation = true`:

```php
$self->app->appMethod();
$self->_title;
$self->_href;
$self->_asset;
$self->getOptions();
```

**Example: Isolation Mode Disabled**

When `App\Config\Template->templateIsolation = false`:

```php
$this->app->appMethod();
$this->_title;
$this->_href;
$this->_asset;
$this->getOptions();
```

---

### Controller-Rendered Template

A **controller-rendered template** is the template file specified when calling the `view()` method in a controller.
Its scope is tied to the `Luminova\Template\View` class, which provides access to the `$layout` property for extending layouts.

**Important:**
The `begin()` and `end()` methods of `Layout` are **protected**. You cannot call them directly from a controller-rendered template.
To define sections, you must first load a layout file using `template()` or `import()`, which executes the layout in **layout scope**.

**Template Structure:**

```text
/resources/Views/home.php             # Controller-rendered template
/resources/Views/layouts/scaffolding.php  # Layout template
```

---

### Controller Template Example

```php
namespace App\Controller\Http;

use Luminova\Base\Http\AbstractController;
use Luminova\Attributes\Prefix;
use Luminova\Attributes\Route;

#[Prefix('/(:base)')]
class MainController extends AbstractController
{
    #[Route('/')]
    public function home(): int
    {
        // Render 'home.php' template
        return $this->view('home');
    }
}
```

---

### Layout Template Extensions

Calling `begin()` or `end()` directly in a controller template will trigger an error:

```php
// /resources/Views/home.php
$this->layout->template('layouts/scaffolding')->begin('foo'); // ❌ Error
```

Correct usage: call `begin()` and `end()` **only inside the layout file**:

```php
// /resources/Views/layouts/scaffolding.php
$this->layout->begin('foo');
// layout content...
$this->layout->end();
```

Then, in the controller template, render the layout or extract sections:

```php
// /resources/Views/home.php
$this->layout->template('layouts/scaffolding')->render(); // ✅ Correct
```

---

## Placeholder Delimiter

The Layout engine includes a lightweight placeholder system.
Placeholders allow you to define dynamic values inside layout sections, and those values are replaced when the layout is resolved during `extend()` or `render()`.

Placeholders are replaced using the `$options` passed to `extend()`, `render()`, or `sections()`, combined with the  template scope options provided in controller.

---

### Defining Placeholders

Placeholders use **double curly braces**: `{{ name }}`
Spaces around the name are allowed.

```php
// /resources/Views/layouts/scaffolding.php

<?php $this->layout->begin('title'); ?>
<h1>Title On {{ year }}</h1>
<?php $this->layout->end('title'); ?>
```

---

### Replacing Placeholders

Pass an associative array to `extend()` or `render()`.
Keys must match the placeholder names.

```php
// /resources/Views/index.php

// Replace only inside a specific section
<?= $this->layout->template('layouts/scaffolding')->extend('title', ['year' => 2025]); ?>

// Replace placeholders across all sections during full render
<?= $this->layout->template('layouts/scaffolding')->render(['year' => 2025]); ?>
```

> **Note:**
> When relying on controller-level template scope options to replace placeholders, the placeholder names must follow the template's [variable-prefix configuration](/application-configurations/template#lmv-docs-variableprefixing).
> Use `{{ _title }}` when prefixing is enabled, and `{{ title }}` when it is disabled.

---

## Class Definition

* Full namespace: `Luminova\Template\Engines\Layout`
* This class implements PHP’s `Stringable` interface.
* This class is final.

---

## Properties

### app

Provides access to the application instance inside templates.
This allows calling application methods in a layout in the same way you would from a template rendered by a controller.

```php
/** @property \Luminova\Foundation\Core\AbstractApplication $app */
```

**Examples:**

In controller rendered template:

```php
// /resources/Views/home.php
// /app/Modules/<Module>/Views/home.php

<?= $this->app->appMethod(); ?>
```

Inside a layout template extended by the controller template:

```php
// /resources/Views/layouts/main.php
// /app/Modules/<Module>/Views/layouts/main.php

<?= $this->app->appMethod(); ?>
```

---

### layout

Available through magic `__get`, this property ensures consistent access to layout functionality in templates.

```php
/** @property \Luminova\Template\Engines\Layout $layout */
```

**Examples:**

Template rendered from controller class:

```php
// /resources/Views/home.php
// /app/Modules/<Module>/Views/home.php

<?= $this->layout->template('/layouts/main')->render(); ?>
```

The protected layout the `main.php` template extends:

```php
// /resources/Views/layouts/main.php
// /app/Modules/<Module>/Views/layouts/main.php

<?= $this->layout->start(); ?> // <?= $this->start(); ?>
Hello World
<?= $this->layout->end(); ?> // <?= $this->end(); ?>

<?= $this->layout->template('layouts/sub')->render(); ?> // <?= $this->template('layouts/sub')->render(); ?>
```

**Note:** 
> `$this->template()` is an alias for `$this->layout->template()`. Both work the same way in templates.

---

## Methods

### __construct

Create a new Layout instance.

```php
public function __construct(
    ?string $base = null,
    ?string $module = null,
    private ?View $view = null,
    private bool $isolation = false
)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$base` | **string\|null** | Optional base folder under the views root (e.g. `layouts`). |
| `$module` | **string\|null** | Optional module name (when HMVC is enabled). |
| `$view` | **View\|null** | Optional View instance; stored by reference (not cloned). |
| `$isolation` | **bool** | Whether template isolation is enabled. If `true`, the `$self` variable will hold the view object, otherwise `$this` is used directly in templates. |

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - When the module view root is not found, or the base folder does not exist.

**Examples:**

```php
$layout = new Layout(view: $view);

echo $layout->template('layouts/scaffolding')
    ->extend('section');
```

---

### of

Singleton method that returns a shared Layout instance.

```php
public static function of(
    ?string $base = null,
    ?string $module = null,
    ?View $view = null,
    bool $isolation = false
): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$base` | **string\|null** | Optional base folder under the views root. |
| `$module` | **string\|null** | Optional module name when HMVC is enabled. |
| `$view` | **View\|null** | Optional View instance. |
| `$isolation` | **bool** | Whether template isolation is enabled. If `true`, the `$self` variable will hold the view object, otherwise `$this` is used directly in templates. |

**Return:**

`self` - Returns a shared Layout instance configured for the provided base/module/view.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - When the module view root is not found, or the base folder does not exist.

**Examples:**

```php
$layout = Layout::of(module: 'Blog', view: $view);

echo $layout->template('layouts/scaffolding')
    ->extend('section');
```

---

### import

Import a layout file quickly (convenience wrapper).

This creates a new instance (module may be provided) and selects the template immediately.

```php
public function import(string $layout, ?string $module = null): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$layout` | **string** | Template path relative to base (e.g. `/layouts/scaffolding` or `'layouts/scaffolding.php`). |
| `$module` | **string\|null** | Optional module name when HMVC is enabled. |

**Return:**

`static` - Returns a prepared Layout instance with the template selected.

**Examples:**
```php
// Immediately prepare the layout and then render a section

echo $this->layout->import('/layouts/card')->render();

// app/resources/Views/layouts/card.php
```

HMVC Application Example:

```php
echo $this->layout->import('/layouts/card', 'Admin')->render();

// app/Modules/Admin/Views/layouts/card.php
```

> **Note:**
> To change base, you must specify call `base()` before calling `extend` or `all`.

---

### template

Select the template file to render.

The filepath may end with ".php" or not. The method resolves the absolute file path using the configured root and base. The file must exist.

```php
public function template(string $layout): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$layout` | **string** | Template path relative to base (e.g. `/layouts/scaffolding` or `layouts/scaffolding.php`). |

**Return:**

`self` - Returns this Layout instance.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - When the resolved layout file does not exist.

**Examples:**

```php
$this->layout->template('layouts/scaffolding')->extend('head');
```

Custom Object Example:

```php
$layout = new Layout(view: $view);

echo $layout->template('layouts/scaffolding')->extend('head');
```

---

### base

Set the base folder under the views root.

This method defines which directory under your view root should be treated as the layout container.

**MVC view root: `/resources/Views/`**
**HMVC view root: `/app/Modules/<Module>/`**

```php
public function base(string $base): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$base` | **string** | Folder name inside the views root (e.g. `layouts` or `partials`). |

**Return:**

`self` - Returns this Layout instance.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - When the base folder does not exist.

Pass the directory as part of the template path.

**Examples:**

```php
$this->layout->template('layouts/scaffolding');
```

---

### module

Configure module-specific views root when HMVC is enabled.

This method switches the Layout system to load templates from a specific module.
If HMVC is disabled, the method does nothing and simply returns the current instance.

**MVC view root: `/resources/Views/`**
**HMVC view root: `/app/Modules/<Module>/`**

```php
public function module(string $module = ''): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$module` | **string** | The HMVC custom module name (e.g, `Admin`, `Post`). |

**Return:**

`self` - Returns this Layout instance.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - When the module view root is not found.

**Examples:**

```php
$this->layout->module('Admin')
    ->template('/layouts/scaffolding');

// HMVC Custom Module → /app/Modules/Admin/Views/layouts/scaffolding.php
```

---

### begin

Begin capturing a layout section.

This marks the start of a named section. The section name is pushed onto the stack, and a new output buffer is started to capture everything printed until `end()` is called.

```php
protected function begin(string $name): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | The section name to begin (must not be empty). |

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If empty section name was provide. 

**Examples:**

In template layout definition.

```php
$this->layout->begin('content'); ?>
<p>Hi</p>
<?php $this->layout->end(); ?>
```

> **Note**
> Always call `end()` method where the current section ends to mark a section is completed and capture the output.

---

### end

Close the current layout section and store its buffered output.

This method ends the most recently opened section. Sections must close in the same order they were opened. If `$name` is provided, it must match the section currently being closed. 

> This helps catch mistakes in large templates where nested sections can be hard to track.

```php
protected function end(?string $name = null): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string&#124;null** | Expected section name for validation, or null to skip name checks. |

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If there is no active section to close, or if `$name` does not match the active section.

**Examples:**

```php
$this->layout->begin('title'); ?>
    <title>Page Title</title>
<?php $this->layout->end('title'); ?>
```

---

### extend

Get the content of a specific layout section.

This method ensures the template is rendered once and returns the output of the requested section. If the section does not exist, an empty string is returned.

```php
public function extend(string $section, array $options = [], bool $autoDelimiter = true): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$section` | **string&#124;null** | The name of the section to retrieve. |
| `$options` | **array<string, mixed>** | Optional data to pass into the layout scope.<br/>This `$options` is also used to replace any matching `{{ key }}` placeholders inside the resolved layout sections. |
| `$autoDelimiter` | **bool** | Whether to automatically replace all `{{ key }}` placeholders within the section output. |

**Return:**

`string` - Returns the content of the requested section, or an empty string if not found.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If the template file cannot be loaded or resolved.

**Examples:**

Render template and get the `head` section

```php
echo $this->layout->extend('head');
```

Render with options and get the `footer` section

```php
echo $this->layout->extend('footer', ['year' => 2025]);
```

> **Note:**
> The `$options` array is also used to replace any matching `{{ key }}` 
> placeholders inside the resolved layout sections. 
>
> Each key in `$options` is also extracted as a variable within the layout scope.

---

### render

Render the selected layout template and return its full output.

This method renders the layout file and returns the final combined output. It does not perform section mapping; it simply executes the template and captures the output from top to bottom. When the object is cast to a string `__toString()` will call this method.

```php
public function render(array $options = [], bool $autoDelimiter = true): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$options` | **array<string, mixed>** | Optional data passed into the layout scope. |
| `$autoDelimiter` | **bool** | Whether to automatically replace all `{{ key }}` placeholders within the section output. |

**Return:**

`string` - Returns the rendered layout output.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If the template file cannot be loaded or resolved.

**Examples:**

```php
// Direct render
$this->layout->template('/layouts/scaffolding')->render();

// Using import
$this->layout->import('/layouts/scaffolding')->render();

// String casting
echo $this->layout->template('/layouts/scaffolding');
echo $this->layout->import('/layouts/scaffolding');
```

> **Note:**
> The `$options` array is also used to replace any matching `{{ key }}` 
> placeholders inside the resolved layout sections. 
>
> Each key in `$options` is also extracted as a variable within the layout scope.

---

### resolve

Resolve the layout without performing placeholder replacement.

This method renders the layout and populates all sections, but it does **not** apply any `{{ key }}` delimiter replacements. This allows you to manually call `replace()` or `replaceAll()` afterward if you need full control over the substitution process.

```php
public function resolve(array $options = []): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$options` | **array<string, mixed>** | Optional data passed into the layout scope. |

**Return:**

`self` - Returns the Layout instance.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If the template file cannot be loaded or resolved.

**Examples:**

```php
$tpl = $this->layout->template('/layouts/scaffolding')->resolve();

echo $tpl->replaceAll([
    'name' => 'John',
    'email' => 'john@example.com'
]);

// Or single replace
echo $tpl->replace('name', 'John');
```

> **Note:**
> The `$options` array is also used to replace any matching `{{ key }}` 
> placeholders inside the resolved layout sections. 
>
> Each key in `$options` is also extracted as a variable within the layout scope.

---

### sections

Return all captured sections.

```php
public function sections(array $options = [], bool $autoDelimiter = true): array
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$options` | **array<string, mixed>** | Optional data passed into the layout scope. |
| `$autoDelimiter` | **bool** | Whether to automatically replace all `{{ key }}` placeholders within the section output. |

**Return:**

`array<string,string>` - Returns an associative array of section name => content

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If the template file cannot be loaded or resolved.

> **Note:**
> The `$options` array is also used to replace any matching `{{ key }}` 
> placeholders inside the resolved layout sections. 
>
> Each key in `$options` is also extracted as a variable within the layout scope.

---

### exists

Check if a named section exists in the layout.

This method determines whether the given section has been defined and captured.
If the section has not been resolved yet, it attempts to render the layout to populate sections.

```php
public function exists(string $section): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$section` | **string** | The name of the section to check. |

**Return:**

`bool` - Returns true if the section exists, false otherwise.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If the template file cannot be loaded or resolved.

**Examples:**

```php
$tpl = $this->layout->template('layouts/scaffolding');

if ($tpl->exists('footer')) {
    echo $tpl->extend('footer');
}
```

---

### prepend

Prepend content to a section.

```php
public function prepend(string $section, string $content): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$section` | **string** | Section name to prepend content. |
| `$content` | **string** | The content to prepend. |

**Return:**

`self` - Returns the Layout instance.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If the template file cannot be loaded or resolved.

**Examples:**

```php
echo $this->layout->template('layouts/scaffolding')
    ->prepend('meta', '<meta name="robots" content="noindex">')
    ->extend('meta');
```

---

### append

Append content to a section.

```php
public function append(string $section, string $content): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$section` | **string** | Section name to append content. |
| `$content` | **string** | The content to append. |

**Return:**

`self` - Returns the Layout instance.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If the template file cannot be loaded or resolved.

**Examples:**

```php
echo $this->layout->template('layouts/scaffolding')
    ->append('footer', '<script src="/js/footer.js"></script>')
    ->extend('footer');
```

---

### replace

Replace a named placeholder in content with the provided value.

Named placeholders are defined with double curly braces, e.g. `{{placeholder}}`. Optional spaces around the placeholder name are allowed (`{{ name }}`).

```php
public function replace(string $name, string $value, ?string $section = null): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | Placeholder name without curly braces. |
| `$value` | **string** | The replacement content. |
| `$section` | **string\|null** | Optional specific section to apply the replacement.<br/>If null, all sections are processed.  |

**Return:**

`self` - Returns the Layout instance.

**Examples:**

```php
// Replace in all sections:
$this->layout->replace('data', 'World')->render();

// Replace in a specific section:
$this->layout->replace('title', 'My Page', 'head')->extend('head');
```

---

### replaceAll

Replace multiple placeholders in layout sections using an associative array.

Each array key represents the placeholder name (without braces), and the value is the replacement content.

> Optionally, a specific `$section` can be targeted.

```php
public function replaceAll(array $replacements, ?string $section = null): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$replacements` | **array<string, string>** | Associative array of placeholder => value. |
| `$section` | **string\|null** | Optional section to replace in. If null, all sections are processed. |

**Return:**

`self` - Returns the Layout instance.

**Examples:**

```php
// Replace multiple placeholders
$this->replaceAll([
    'title' => 'My Page',
    'content' => 'Hello World'
])->render();
```

---

### setDefault

Set default content for a section if not defined.

```php
public function setDefault(string $section, string $content): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$section` | **string** | The section name. |
| `$content` | **string** | The default section content. |

**Return:**

`self` - Returns the Layout instance.

**Examples:**

```php
$this->setDefault('meta', '<meta name="robots" content="noindex">')->extend('meta');
```
# Input Escaping & Sanitization

***

## Overview

Context-specific escaping in Luminova for HTML text, HTML attributes, JavaScript, CSS, and URL components.

***

## Introduction

Luminova’s **Escaper** encodes characters that have special meaning in the output context. For example, HTML text and JavaScript strings follow different escaping rules. Choose the context based on where the value will be rendered.

## Features

- **HTML Escaping:** Prevents HTML injection attacks by escaping characters that could be interpreted as HTML tags or attributes.
- **JavaScript Escaping:** Escapes characters that might be interpreted as JavaScript code, ensuring that data is safely embedded in scripts.
- **URL Escaping:** Encodes special characters in URLs to ensure they are correctly transmitted and interpreted.
- **Attribute Escaping:** Escapes characters in HTML attributes to prevent malicious data injection.
- **Custom Escaping:** Allows for custom escaping rules and contexts as needed.

***

## Usages

### Third-Party Libraries

The `Escaper` class also supports integration with third-party libraries such as `\Laminas\Escaper\Escaper`. To utilize the methods provided by this library, you first need to install it. You can do so by running the following command:

```bash
composer require laminas/laminas-escaper
```

Once installed, whenever you call escape methods, it will use the `\Laminas\Escaper\Escaper` instead of the built-in `Escaper` class methods for enhanced escaping functionality.

***

### Initialize the Escaper

```php
use Luminova\Security\Escaper;

$escaper = Escaper::with();
```

### Global Helper Functions

More easy approach is to use the global helper function. to escape input which also supports escaping array.

```php
echo escape('<script>alert("XSS")</script>');
```
Or escaping an array.

```php
echo escape([
    'html' => '<script>alert("XSS")</script>',
    'js' => 'alert("XSS")'
]);
```

***

### Factory Helpers

Luminova provide different ways initialize the and use escape class.

```php
$escaper = factory()>escaper();
```

```php
$escaper = factory('escaper');
```

Use the Factory class loader.

```php
use Luminova\Foundation\Module\Factory;

$escaper = Factory::escaper();
```

***

## Examples

These examples demonstrates how to use the `Escaper` class to safely output user-generated content in different contexts:

Escape HTML special characters.

```php
// Safe HTML output
echo $escaper->escapeHtml('<script>alert("XSS")</script>');

// Output: &lt;script&gt;alert(&quot;XSS&quot;)&lt;/script&gt;
```

Escapes JavaScript characters.

```php
// Safe JavaScript output
echo $escaper->escapeJs('Example message');
```

Encodes special characters in a URL.

```php
// Safe URL output

echo $escaper->escapeUrl('https://example.com/?search=foo&bar=baz');

// Output: https%3A%2F%2Fexample.com%2F%3Fsearch%3Dfoo%26bar%3Dbaz
```

Escape HTML attribute values.

```php
// Safe HTML attribute output

echo $escaper->escapeHtmlAttr('" onmouseover="alert(\'XSS\')"');

// Output: &quot; onmouseover=&quot;alert('XSS')&quot;
```

Escape with custom patterns.

```php
echo $escaper->escapeWith('<div>Example</div>', [
    '/</' => '&lt;',
    '/>/' => '&gt;',
]);

// Output: &lt;div&gt;Example&lt;/div&gt;
```

***

## Class Definition

* Full namespace: `Luminova\Security\Escaper`
* This class is final.

***

## Supported Encodings

The `$supportedEncodings` array lists the character encodings supported by the system. Each entry represents a specific encoding type that the system can handle.

| Type              | Description                   |
|-------------------|-----------------------------------|
| `iso-8859-1`      | ISO 8859-1 Latin-1 (Western European) |
| `iso8859-1`       | Alternative notation for ISO 8859-1 |
| `iso-8859-5`      | ISO 8859-5 Latin/Cyrillic          |
| `iso8859-5`       | Alternative notation for ISO 8859-5 |
| `iso-8859-15`     | ISO 8859-15 Latin-9 (Western European with Euro) |
| `iso8859-15`      | Alternative notation for ISO 8859-15 |
| `utf-8`           | Unicode Transformation Format - 8 bits |
| `cp866`           | Code Page 866 (Cyrillic)           |
| `ibm866`          | IBM Code Page 866 (Cyrillic)       |
| `866`             | Alternative notation for Code Page 866 |
| `cp1251`          | Code Page 1251 (Cyrillic)          |
| `windows-1251`    | Windows Code Page 1251 (Cyrillic)  |
| `win-1251`        | Alternative notation for Windows Code Page 1251 |
| `1251`            | Alternative notation for Code Page 1251 |
| `cp1252`          | Code Page 1252 (Western European) |
| `windows-1252`    | Windows Code Page 1252 (Western European) |
| `1252`            | Alternative notation for Code Page 1252 |
| `koi8-r`          | KOI8-R (Cyrillic)                  |
| `koi8-ru`         | KOI8-RU (Cyrillic)                 |
| `koi8r`           | Alternative notation for KOI8-R    |
| `big5`            | Big5 (Traditional Chinese)         |
| `950`             | Alternative notation for Big5      |
| `gb2312`          | GB 2312 (Simplified Chinese)       |
| `936`             | Alternative notation for GB 2312   |
| `big5-hkscs`      | Big5-HKSCS (Traditional Chinese with Hong Kong Supplementary Character Set) |
| `shift_jis`       | Shift JIS (Japanese)               |
| `sjis`            | Alternative notation for Shift JIS |
| `sjis-win`        | Shift JIS (Japanese) for Windows   |
| `cp932`           | Code Page 932 (Japanese)           |
| `932`             | Alternative notation for Code Page 932 |
| `euc-jp`          | EUC-JP (Japanese)                  |
| `eucjp`           | Alternative notation for EUC-JP    |
| `eucjp-win`       | EUC-JP (Japanese) for Windows      |
| `macroman`        | MacRoman (Western European)        |

***

## Properties

### encoding

The Escaper encoding (default: `utf-8`).

```php
protected string $encoding = 'utf-8';
```

***

### encodingFlags

The Escaper encoding flags for special characters to HTML entities (default: `ENT_QUOTES|ENT_SUBSTITUTE`).

```php
protected int $encodingFlags = 0;
```

***

### supportedEncodings

The list of supported encodings for escaper.
Full supported list can be found [below](#lmv-docs-supported-encodings) in this documentation.

```php
/**
 * @var string[]
 */
protected array $supportedEncodings = [
    'utf-8',
    // Other supported encodings.
];
```

***

## Methods

### __construct

Initialize the escaper constructor.

```php
public function __construct(?string $encoding = 'utf-8')
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$encoding` | **string&#124;null** | The character encoding to use (default: 'utf-8'). |

**Throws:**

- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) - Throws if unsupported encoding or empty string is provided.

***

### with

Create a static shared escaper instance with the given encoding.

This method checks if the optional third-party escaper class is available.
If it exists, the created instance will use it internally for escaping.
Otherwise, the instance falls back to the built-in escaper logic.

```php
public static function with(?string $encoding = null): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$encoding` | **string&#124;null** | The character encoding to use (default: 'utf-8'). |

**Return:**

`Luminova\Security\Escaper` Returns shared static instance of escaper.

**Throws:**

- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) - if unsupported encoding or empty string is provided.

**Example:**

```php
$escaper = Escaper::with('UTF-8');
$escaped = $escaper->escapeHtml('<b>Hello</b>');
```

***

### escape

Escapes a user input string based on the specified context.

**Supported Context**

Context names and a brief explanation of each:

1. **`html`**:
   - **Purpose**: Escapes characters that could be interpreted as HTML tags or entities. It replaces characters like `<`, `>`, and `&` with their corresponding HTML entities (`&lt;`, `&gt;`, `&amp;`), ensuring that they are displayed as plain text and not interpreted as HTML.

2. **`js`**:
   - **Purpose**: Escapes characters that have special meanings in `JavaScript`, such as quotes and backslashes, to prevent injection attacks when inserting data into `JavaScript` strings or variables.

3. **`css`**:
   - **Purpose**: Escapes characters that could affect `CSS` styling or lead to `CSS` injection attacks, such as special characters in style attributes or css rules.

4. **`url`**:
   - **Purpose**: Escapes characters that are not valid in `URLs` or could break URL structure. This ensures that user-provided data included in `URL`s does not lead to unexpected behavior or vulnerabilities.

```php
public static function escape(string $input, string $context, ?string $encoding = null): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$input` | **string** | The input string to escape.. |
| `$context` | **string** | The escaper context (e.g, `html`, `js`, `css` or `url`). |
| `$encoding` | **string&#124;null** | The character encoding to use (default: `utf-8`). |

**Return:**

`string` Return the escaped string.

**Throws:**

- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) - If an unsupported, invalid or blank encoding is provided.

**Example:**

```php
$escaped = Escaper::escape('<b>Hello</b>', 'html');
```

***

### setEncoding

Set escaper encoding type.
If set encoding is called when using `Laminas Escaper` library, new instance of Laminas Escaper will be created.

```php
public function setEncoding(string $encoding): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$encoding` | **string** | The character encoding to use (e.g: 'utf-8'). |

**Return:**

`Luminova\Security\Escaper` Return instance of escape class.

**Throws:**

- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) - Throws if unsupported encoding or empty string is provided.

***

### getEncoding

Get the character encoding used by the escaper.

```php
public function getEncoding(): string
```

**Return:**

`string` - Return the character encoding.

***

### escapeHtml

Escapes HTML characters in a string to prevent HTML injection attacks.
Converts special characters to their HTML entities.

```php
protected function escapeHtml(string $string): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$string` | **string** | The string to be escaped. |

**Return:**

`string` - Return the escaped string.

***

### escapeHtmlAttr

Escapes characters in HTML attributes to prevent injection attacks within HTML attributes.

```php
protected function escapeHtmlAttr(string $string): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$string` | **string** | The string to be escaped. |

**Return:**

`string` - Return the escaped string.

***

### escapeJs

Escapes characters in a string that might be interpreted as JavaScript code.
Ensures that data used in JavaScript contexts is safe.

```php
protected function escapeJs(array|string $string): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$string` | `array<array-key, mixed>&#124;string` | The string or array of strings to be escaped. |

**Return:**

`string` - The escaped string or array of strings.

***

### escapeCss

Escape CSS special characters.

```php
protected function escapeCss(string $string): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$string` | **string** | The string to be escaped. |

**Return:**

`string` - Return the escaped string.

***

### escapeUrl

Encodes special characters in a URL to ensure it is correctly interpreted by browsers and servers.

```php
public function escapeUrl(string $string): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$string` | **string** |The URL to be escaped. |

**Return:**

`string` - Return the escaped URL.

***

### escapeWith

Applies custom escaping rules to the input string.
Allows for flexibility in handling various contexts.

```php
public static function escapeWith(string $input, array $rules): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$input` | **string** | The URL to be escaped. |
| `$rules` | **array<string, string>** | An associative array where keys are patterns and values are replacements. |

**Return:**

`string` - Return the escaped string.

***

### toUtf8

Convert a string to UTF-8 encoding.

```php
protected function toUtf8(string $string): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$string` | **string** | The string to be converted. |

**Return:**

`string` - Return the converted string.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - When the string is not valid UTF-8 or cannot be converted.

***

### fromUtf8

Convert a string from UTF-8 encoding.

```php
protected function fromUtf8(string $string): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$string` | **string** | The string to be converted. |

**Return:**

`string` - Return the converted string.

***

### convertEncoding

Convert a string to a different character encoding.

```php
protected function convertEncoding(array|string $string, string $to, array|string|null $from = null): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$string` | `array<array-key, mixed>&#124;string` | The string or array of strings to be converted. |
| `$to` | **string** | The target character encoding. |
| `$from` | `array<array-key, mixed>&#124;string&#124;null` | The source character encoding. Defaults to null (auto-detection). |

**Return:**

`string` - Return the converted string.
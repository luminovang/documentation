# Convert Text to Links with Linkify

***

## Overview

Convert detected URLs, email addresses, phone numbers, mentions, hashtags, and map locations to HTML or Markdown links.

***

## Introduction

Use `Linkify` for plain text that should contain clickable references. Select the types expected in your content and pass `stripTags: false` when the input is already plain text. For HTML output, keep link attributes and custom destination prefixes under application control. Escape or sanitize untrusted content for its output context. Tag stripping alone does not provide HTML sanitization.

***

## Usage

```php
use Luminova\Utility\Linkify;

echo Linkify::format(
    'Email hello@example.com or follow @amina',
    types: [Linkify::EMAILS, Linkify::MENTIONS],
    options: [Linkify::MENTIONS => ['base' => '/members/']],
    format: Linkify::FORMAT_MARKDOWN,
    stripTags: false
);
// Email [hello@example.com](/mailto:hello@example.com.md) or follow [@amina](/members/amina.md)
```

***

## Class Definition

* Full namespace: `Luminova\Utility\Linkify`
* This class is final.

***

## Constants

| Constant | Purpose |
|----------|---------|
| `FORMAT_HTML`, `FORMAT_MARKDOWN` | Select HTML or Markdown output. |
| `MODE_LINK`, `MODE_STRIP` | Convert detected values into links or remove them. |
| `URLS`, `EMAILS`, `MENTIONS`, `PHONES`, `HASHTAGS`, `MAPS` | Select the kinds of text to detect. |
| `OPTIONS` | Lists all detection types in processing order. |

***

## Link Options

Pass options directly to a single-type method. With `format()`, pass one set of options for every type or key separate sets by type, such as `Linkify::URLS => ['base' => '/out?url=']`.

| Key | Type | Purpose |
|-----|------|---------|
| `base` | `string\|null` | Prefix for the encoded destination. Email and phone links use fixed schemes. |
| `mode` | `string` | Choose `MODE_LINK` or `MODE_STRIP`. |
| `attributes` | `array<string,string>` | HTML attributes from trusted configuration. Empty strings render as boolean attributes. |
| `filter` | `array{patterns?: string[], dropUnmatched?: bool}` | Literal, wildcard, or slash-delimited regular expression filters for detected values. In link mode, `dropUnmatched` removes detected values rejected by the filters. In strip mode, rejected values remain. |

***

## Methods

### format

Normalize text and apply the selected detectors in the order defined by `OPTIONS`. When tag stripping is enabled, the underlying DOM-based normalizer can preserve its UTF-8 XML declaration in the output.

```php
public static function format(
    string $text,
    array $types = [],
    array $options = [],
    string $format = self::FORMAT_HTML,
    bool $stripTags = true,
    bool $strictWhitespace = true
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$text` | `string` | Text to process. |
| `$types` | `string[]` | Link types to process. An empty list selects every supported type (default: `[]`). |
| `$options` | `array<string,mixed>` | Global or per-type link options (default: `[]`). |
| `$format` | `string` | Output format, either `FORMAT_HTML` or `FORMAT_MARKDOWN` (default: `self::FORMAT_HTML`). |
| `$stripTags` | `bool` | Whether to strip HTML tags during initial normalization (default: `true`). |
| `$strictWhitespace` | `bool` | Whether to request strict whitespace normalization (default: `true`). |

**Return:**

`string` - Text after processing the selected matches.

***

### formatAll

Process every supported link type and apply the same target to generated HTML anchors. For supported formats, this method normalizes the text and then delegates to `format()`, which applies its own default normalization. Use `format()` directly to control normalization in one pass.

```php
public static function formatAll(
    string $text,
    string $format = self::FORMAT_HTML,
    string $target = '_self',
    bool $stripTags = true,
    bool $strictWhitespace = true
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$text` | `string` | Text to process. |
| `$format` | `string` | Output format, either `FORMAT_HTML` or `FORMAT_MARKDOWN` (default: `self::FORMAT_HTML`). |
| `$target` | `string` | HTML link target. An empty string omits the attribute (default: `'_self'`). |
| `$stripTags` | `bool` | Whether to strip HTML tags during initial normalization (default: `true`). |
| `$strictWhitespace` | `bool` | Whether to request strict whitespace normalization (default: `true`). |

**Return:**

`string` - Text after processing the selected matches.

***

### urls

Link detected HTTP, HTTPS, and `www.` references. URLs on the application host or its subdomains link directly. Other matches append the encoded value to the configured base, which defaults to `APP_URL . '?redirect='`.

```php
public static function urls(
    string $text,
    string $format = self::FORMAT_HTML,
    array $options = []
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$text` | `string` | Text to process. |
| `$format` | `string` | Output format, either `FORMAT_HTML` or `FORMAT_MARKDOWN` (default: `self::FORMAT_HTML`). |
| `$options` | `array{base?: string\|null, mode?: string, attributes?: array<string,string>, filter?: array{patterns?: string[], dropUnmatched?: bool}}` | Options for this detector (default: `[]`). |

**Return:**

`string` - Text after processing the selected matches.

**Examples:**

```php
Linkify::urls('Visit https://example.org', options: ['base' => '/out?url=']);
```

***

### maps

Link `map:` references containing a place name or a comma-separated coordinate pair. The default destination is a Google Maps search.

```php
public static function maps(
    string $text,
    string $format = self::FORMAT_HTML,
    array $options = []
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$text` | `string` | Text to process. |
| `$format` | `string` | Output format, either `FORMAT_HTML` or `FORMAT_MARKDOWN` (default: `self::FORMAT_HTML`). |
| `$options` | `array{base?: string\|null, mode?: string, attributes?: array<string,string>, filter?: array{patterns?: string[], dropUnmatched?: bool}}` | Options for this detector (default: `[]`). |

**Return:**

`string` - Text after processing the selected matches.

**Examples:**

```php
Linkify::maps('map:3.139,101.687', Linkify::FORMAT_MARKDOWN);
```

***

### emails

Link detected addresses that pass PHP email validation using the `mailto:` scheme.

```php
public static function emails(
    string $text,
    string $format = self::FORMAT_HTML,
    array $options = []
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$text` | `string` | Text to process. |
| `$format` | `string` | Output format, either `FORMAT_HTML` or `FORMAT_MARKDOWN` (default: `self::FORMAT_HTML`). |
| `$options` | `array{base?: string\|null, mode?: string, attributes?: array<string,string>, filter?: array{patterns?: string[], dropUnmatched?: bool}}` | Options for this detector (default: `[]`). |

**Return:**

`string` - Text after processing the selected matches.

**Examples:**

```php
Linkify::emails('Contact hello@example.com');
```

***

### mentions

Link usernames written with an `@` prefix. The default destination prefix is `?user=`. Filters match the username without the prefix.

```php
public static function mentions(
    string $text,
    string $format = self::FORMAT_HTML,
    array $options = []
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$text` | `string` | Text to process. |
| `$format` | `string` | Output format, either `FORMAT_HTML` or `FORMAT_MARKDOWN` (default: `self::FORMAT_HTML`). |
| `$options` | `array{base?: string\|null, mode?: string, attributes?: array<string,string>, filter?: array{patterns?: string[], dropUnmatched?: bool}}` | Options for this detector (default: `[]`). |

**Return:**

`string` - Text after processing the selected matches.

**Examples:**

```php
Linkify::mentions('Thanks @amina', options: ['base' => '/members/']);
```

***

### phones

Link matching phone numbers using the `tel:` scheme. Spaces and hyphens are removed from the generated label and destination.

```php
public static function phones(
    string $text,
    string $format = self::FORMAT_HTML,
    array $options = []
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$text` | `string` | Text to process. |
| `$format` | `string` | Output format, either `FORMAT_HTML` or `FORMAT_MARKDOWN` (default: `self::FORMAT_HTML`). |
| `$options` | `array{base?: string\|null, mode?: string, attributes?: array<string,string>, filter?: array{patterns?: string[], dropUnmatched?: bool}}` | Options for this detector (default: `[]`). |

**Return:**

`string` - Text after processing the selected matches.

**Examples:**

```php
Linkify::phones('Call +60 123-456-789');
```

***

### hashtags

Link hashtags using the default `?tag=` destination prefix or a custom base. Filters match the tag without the `#`.

```php
public static function hashtags(
    string $text,
    string $format = self::FORMAT_HTML,
    array $options = []
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$text` | `string` | Text to process. |
| `$format` | `string` | Output format, either `FORMAT_HTML` or `FORMAT_MARKDOWN` (default: `self::FORMAT_HTML`). |
| `$options` | `array{base?: string\|null, mode?: string, attributes?: array<string,string>, filter?: array{patterns?: string[], dropUnmatched?: bool}}` | Options for this detector (default: `[]`). |

**Return:**

`string` - Text after processing the selected matches.

**Examples:**

```php
Linkify::hashtags('Explore #Luminova', options: ['base' => '/tags/']);
```

***

### strip

Remove detected values for the selected types, then trim the result. For mentions and hashtags, the detector also removes the leading marker.

```php
public static function strip(
    string $text,
    array $types = []
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$text` | `string` | Text to process. |
| `$types` | `string[]` | Link types to process. An empty list selects every supported type (default: `[]`). |

**Return:**

`string` - Remaining text.

**Examples:**

```php
Linkify::strip('Contact hello@example.com', [Linkify::EMAILS]); // Contact
```

***

### stripAll

Apply `strip()` to every supported type.

```php
public static function stripAll(string $text): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$text` | `string` | Text to process. |

**Return:**

`string` - Remaining text after all supported detectors run.
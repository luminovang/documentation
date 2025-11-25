# XHTML Document Builder

***

## Overview

The XML and XHTML Markup Builder is a flexible tool for generating well-structured XML and XHTML elements dynamically within your application.

***

## Introduction

When generating dynamic `XML` or `HTML` for the frontend, the `Xhtml` (Extensible Hypertext Markup Language) builder class in Luminova simplifies the process with static methods to create markup elements. It enables you to programmatically build tags, attributes, and content with clean, efficient syntax, It supports paired and self-closing tags and lowercases tag names by default. Supply well-formed nested markup and escape any untrusted values passed as element content.

For detailed instructions on generating elements, refer to the [XHTML Examples Documentation](/examples/xhtml-builder.md) to learn how to use the class for creating various HTML elements.

***

## Class Definition

* Class namespace: `Luminova\Components\Widget\Xhtml`
* Parent class: [Luminova\Components\Widget\Document](/html-documents/document-builder.md)

***

## Properties Configuration

See the [Base Document Builder Helper Class](/html-documents/document-builder.md) for more information relating to properties configuration.

***

### template

The document element style to use (e.g, `Xhtml::HTML5`, `Xhtml::BOOTSTRAP5`).

```php
Xhtml::$template = Xhtml::HTML5;
```

***

### encoding

The encoding to use for escaping document element, contents and attributes.

```php
Xhtml::$encoding = 'UTF-8';
```

***

### xhtmlStrictTagNames

Determines whether element tag names should be automatically converted to lowercase (in strict XHTML mode) or preserved as they were passed, which can be useful for applications using custom template elements or case-sensitive tags (such as when working with XML-like data structures).

**Usage Examples:**

```php
Xhtml::$xhtmlStrictTagNames = true;

echo Xhtml::element('MyCustomTag', 'Content'); 
// Generates: <mycustomtag>Content</mycustomtag>
```

```php
Xhtml::$xhtmlStrictTagNames = false;

echo Xhtml::element('MyCustomTag', 'Content'); 
// Generates: <MyCustomTag>Content</MyCustomTag>
```

***

## Methods

### __callStatic

Dynamically generates an HTML element using static method calls.

This method allows calling methods that are not explicitly defined in the class.
The arguments are passed positionally to `element()`. Tag names follow `$xhtmlStrictTagNames`. Pass true as the second argument to render a paired tag with content.

```php
public static function __callStatic(string $method, array $arguments): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$method` | **string** | The name of the method being called, used as the HTML tag name. |
| `$arguments` | `array{0?:string\|null,1?:bool,2?:array<string,mixed>}` | The positional arguments passed to the method.<br />The arguments are unpacked as follows:<br />- string $content The string content to be passed to the element (default: '').<br />- bool $closeElement Pass true for a paired tag. The default false emits a self-closing tag.<br />- array<string,string> $attributes Additional HTML attributes for the element. |

**Return:**

`string` - Returns the generated HTML element as a string.

**Example usage:**

```php
echo Xhtml::div('Content', true, ['class' => 'my-class']);
echo Xhtml::p('Paragraph content', true, ['id' => 'my-paragraph']);
```

***

### element

Generates an HTML element with optional attributes and content.

This method creates a specified HTML tag, with the option to include
attributes and content. The tag can either be a block element (with opening and closing tags) or a self-closing tag.

```php
public static function element(string $tag, ?string $content = null, bool $closeElement = true, array $attributes = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$tag` | **string** | The HTML tag to be generated (e.g., 'div', 'span', 'p'). |
| `$content` | **string&#124;null** | Optional content to be placed inside the element (default: ''). |
| `$closeElement` | **bool** | Whether to close the tag with content or self-close it (default: true). |
| `$attributes` | `array<array-key, mixed>` | Optional associative array of attributes to be added<br />to the HTML tag (e.g., ['class' =&gt; 'my-class', 'id' =&gt; 'my-id']). |

**Return:**

`string` - Returns the generated HTML element as a string.

**Usage Examples:**

Generate a div with content.

```php
echo Xhtml::element('div', 'Hello, World!', true, ['class' => 'greeting']);
```
**Output:** 
```html 
<div class="greeting">Hello, World!</div>
```

Generate a self-closing image tag.

```php
echo Xhtml::element('img', null, false, ['src' => 'image.jpg', 'alt' => 'My Image']);
```
**Output:** 

```html 
<img src="image.jpg" alt="My Image" />
```

***

### elements

Generates multiple HTML elements based on an array of element specifications.

Each element in the array should be an associative array containing the following keys:

- **tag** (string): The HTML tag to generate (e.g., 'div', 'p', 'span').
- **content** (string): The content to be placed inside the HTML tag (default: empty string).
- **closeElement** (bool): Whether to close the tag as a block element (default: true if content is provided).
- **attributes** (array): Optional associative array of HTML attributes for the tag (default: empty array).

```php
public static function elements(array $elements): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elements` | `array<int,array{tag:string,content?:string,closeElement?:bool,attributes?:array<string,mixed>}>` | Array of elements where each element is defined with keys ('tag', 'content', 'closeElement', and 'attributes'). |

**Return:**

`string` - Returns the generated HTML elements as a string.

**Usage Examples:**

```php
$elements = [
    ['tag' => 'div', 'content' => 'Hello, World!', 'closeElement' => true, 'attributes' => ['class' => 'greeting']],
    ['tag' => 'p', 'content' => 'This is a paragraph.', 'attributes' => ['style' => 'color: blue;']],
    ['tag' => 'span', 'content' => 'Highlighted text', 'closeElement' => false, 'attributes' => ['class' => 'highlight']]
];

echo Xhtml::elements($elements);
```
**Output:**

```html
<div class="greeting">Hello, World!</div>
<p style="color: blue;">This is a paragraph.</p>
<span class="highlight">Highlighted text</span>
```

***

### tags

Generates multiple self-closing HTML elements of a specific tag, based on an array of element attributes.

Each element attribute should be an associative array containing the
attributes to apply to the generated element.

```php
public static function tags(string $tag, array $attributes): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$tag` | **string** | The HTML tag to generate (e.g., 'div', 'p', 'span'). |
| `$attributes` | **array<int, array<string, mixed>>** | Array of element attributes,<br />where each entry is an associative array of attributes for a single element. |

**Return:**

`string` - Returns the generated HTML elements as a string.

**Usage Examples:**
```php
$attributes = [
    ['class' => 'item', 'data-id' => '1'],
    ['class' => 'item', 'data-id' => '2'],
    ['class' => 'item', 'data-id' => '3']
];

echo Xhtml::tags('hr', $attributes);
```
**Output:**

```html 
<hr class="item" data-id="1" />
<hr class="item" data-id="2" />
<hr class="item" data-id="3" />
```

***

### comment

Generate an inline comment block or conditional comment with the given content.

This method creates a conditional comment for Internet Explorer based on the provided conditions. If no conditions are specified, it generates a standard HTML comment. Optionally, the comment can be marked as hidden by appending `//` at the end.

```php
public static function comment(string $content, bool $hide = false, ?string $conditions = null): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$content` | **string** | The content to include within the comment. |
| `$hide` | **bool** | Enable to hide scripts from browsers without support for scripts, so it doesn't show as plain text. |
| `$conditions` | **string\|null** | Optional conditions for generating a conditional comment (default: null). |

**Return:**

`string` - Return the generated HTML comment string.

***

### css

Generate an inline style element with the given CSS content.

This method escapes the provided CSS content to prevent XSS and returns the
generated HTML for the style element.

```php
public static function css(string $content, array $attributes = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$content` | **string** | The CSS content to be included within the style tag. |
| `$attributes` | **array<string, string>** | Additional HTML attributes for the style element (e.g., class, id). |

**Return:**

`string` - Return the generated HTML style element as a string.

***

### js

Generate an inline script element with the given JavaScript content.

This method escapes the provided JavaScript content to prevent XSS and returns the
generated HTML for the script element.

```php
public static function js(string $content, array $attributes = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$content` | **string** | The JavaScript content to be included within the script tag. |
| `$attributes` | **array<string, string>** | Additional HTML attributes for the script element (e.g., async, defer). |

**Return:**

`string` - Return the generated HTML script element as a string.

***

### hidden

Generate a hidden div element with the given content.

This method sets the display style to 'none' to hide the element from view.

```php
public static function hidden(string $content, array $attributes = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$content` | **string** | The content to be included within the div. |
| `$attributes` | **array<string, string>** | Additional HTML attributes for the div (e.g., class, id). |

**Return:**

`string` - Return the generated HTML div element as a string.

***

### invisible

Generate an invisible div element with the given content.

This method either hides the element with absolute positioning (focusable)
or sets its visibility to hidden, based on the focusable parameter.

```php
public static function invisible(string $content, bool $focusable = true, array $attributes = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$content` | **string** | The content to be included within the div. |
| `$focusable` | **bool** | Whether the element should be focusable or not. |
| `$attributes` | **array<string, string>** | Additional HTML attributes for the div (e.g., class, id). |

**Return:**

`string` - Return the generated HTML div element as a string.

***

### list

Generate an HTML list (unordered or ordered) from a set of items.

This method supports both an array of items and a single string.
If the input is an array, each item can include its content and attributes.

```php
public static function list(
    array|string $items,
    string $type = 'ul',
    array $attributes = []
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$items` | **array<int, string<array<string, string>>&#124;string** | The items to be included in the list; can be a single string or an array of items.<br />Each item can be a string or an associative array with 'content' and 'attributes'. |
| `$type` | **string** | The type of list to generate ('ul' for unordered, 'ol' for ordered). Default is 'ul'. |
| `$attributes` | **array<string, string>** | Additional HTML attributes for the list element (e.g., class, id). |

**Return:**

`string` - Return the generated HTML list as a string.

***

### ol

Generates an ordered list (ol) with items.

```php
public static function ol(string $list, array $attributes = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$list` | **string** | The HTML list items. |
| `$attributes` | `array<array-key, mixed>` | Optional HTML attributes for the list. |

**Return:**

`string` - Return the generated ordered list.

**See Also:**

* https://www.w3schools.com/TAGS/tag_ol.asp

***

### ul

Generates an unordered list (ul) with items.

```php
public static function ul(string $list, array $attributes = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$list` | **string** | The HTML list items. |
| `$attributes` | `array<array-key, mixed>` | Optional HTML attributes for the list. |

**Return:**

`string` - Return the generated unordered list.

**See Also:**

* https://www.w3schools.com/TAGS/tag_ul.asp

***

### href

Generates an anchor element. Escape untrusted link text before passing it as content.

```php
public static function href(string $url, ?string $text = null, array $attributes = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** | The URL for the link. |
| `$text` | **string&#124;null** | The visible text for the link or null to display url as text. |
| `$attributes` | `array<array-key, mixed>` | Optional HTML attributes for the link. |

**Return:**

`string` - Return the generated link.

***

### image

Generates an image element (img).

```php
public static function image(string $src, array $attributes = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$src` | **string** | The source URL for the image. |
| `$attributes` | `array<array-key, mixed>` | Optional HTML attributes for the image. |

**Return:**

`string` - Return the generated image element.

***

### picture

Generates a picture element with a fallback img.

```php
public static function picture(
    string $src,
    array|string $source,
    array $attributes = ['image' => [], 'picture' => []]
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$src` | **string** | The source URL for the image. |
| `$source` | `array<array-key, mixed>&#124;string` | The source(s) for the picture. |
| `$attributes` | `array<string, array<array-key, mixed>>` | Optional attributes for the `img` and `picture` tags.<br />- 'image'  =&gt; (array) Attributes for the fallback `&lt;img&gt;` tag (e.g., 'alt', 'style').<br />- 'picture' =&gt; (array) Attributes for the `&lt;picture&gt;` tag. |

**Return:**

`string` - Return the generated picture element.

***

### figure

Generates a figure element containing an image with an optional caption.

```php
public static function figure(
    string $src,
    string $caption,
    array $attributes = ['image' => [], 'figure' => []]
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$src` | **string** | The URL of the image. |
| `$caption` | **string** | The caption text for the image. |
| `$attributes` | `array<string, array<array-key, mixed>>` | Optional attributes for the `img` and `figure` tags.<br />- 'image'  =&gt; (array) Attributes for the `&lt;img&gt;` tag (e.g., 'alt', 'style').<br />- 'figure' =&gt; (array) Attributes for the `&lt;figure&gt;` tag. |

**Return:**

`string` - Return the generated figure element.

***

### source

Generates an HTML &lt;source&gt; element for media content, such as &lt;video&gt; or &lt;audio&gt; tags.

```php
public static function source(string $src, string $type = 'audio/mpeg', array $attributes = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$src` | **string** | The URL of the media file. |
| `$type` | **string** | The MIME type of the media file (e.g., 'video/mp4', 'audio/mpeg'). |
| `$attributes` | `array<array-key, mixed>` | Optional attributes for the source element. |

**Return:**

`string` - Return the generated HTML `&lt;source&gt;` element as a string.

**See Also:**

* https://www.w3schools.com/TAGS/tag_source.asp

***

### track

Generates an HTML &lt;track&gt; element for media content, such as &lt;video&gt; or &lt;audio&gt; tags.

```php
public static function track(string $src, string $kind = 'subtitles', array $attributes = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$src` | **string** | The URL of the media file. |
| `$kind` | **string** | Specifies the kind of text track (e.g., 'captions', 'chapters', `descriptions`, `metadata` or `subtitles`). |
| `$attributes` | `array<array-key, mixed>` | Optional attributes for the source element. |

**Return:**

`string` - Return the generated HTML `&lt;track&gt;` element as a string.

**See Also:**

* https://www.w3schools.com/TAGS/tag_track.asp

***

### param

Generates an HTML &lt;param&gt; element for media content, such as &lt;object&gt; tags.

```php
public static function param(string $name, string $value): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | The name of a parameter (e.g, `autoplay`). |
| `$value` | **string** |  |

**Return:**

`string` - Return the generated HTML `&lt;param&gt;` element as a string.

**See Also:**

* https://www.w3schools.com/TAGS/tag_param.asp

***

### video

Generates a video element.

```php
public static function video(
    array|string $source,
    array|string $tracks = [],
    array $attributes = [],
    string $placeholder = 'Your browser does not support the video tag.'
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$source` | `array<array-key, mixed>&#124;string` | The source(s) for the video. |
| `$tracks` | `array<array-key, mixed>&#124;string` | The track(s) for the video. |
| `$attributes` | `array<array-key, mixed>` | Optional attributes for the video element. |
| `$placeholder` | **string** | Fallback text if the video is unsupported. |

**Return:**

`string` - Return the generated video element.

**See Also:**

* https://www.w3schools.com/TAGS/tag_video.asp 

***

### audio

Generates an audio element.

```php
public static function audio(
    array|string $source,
    array|string $tracks = [],
    array $attributes = [],
    string $placeholder = 'Your browser does not support the audio tag.'
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$source` | `array<array-key, mixed>&#124;string` | The source(s) for the audio. |
| `$tracks` | `array<array-key, mixed>&#124;string` | The track(s) for the audio. |
| `$attributes` | `array<array-key, mixed>` | Optional attributes for the audio element. |
| `$placeholder` | **string** | Fallback text if the audio is unsupported. |

**Return:**

`string` - Return the generated audio element.

**See Also:**

* https://www.w3schools.com/TAGS/tag_audio.asp 

***

### iframe

Generates an iframe element.

```php
public static function iframe(
    string $src,
    string $placeholder = 'Your browser does not support the iframe tag.',
    array $attributes = []
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$src` | **string** | The source URL for the iframe content. |
| `$placeholder` | **string** | The fallback text or content inside the iframe element. |
| `$attributes` | `array<array-key, mixed>` | Optional HTML attributes for the iframe. |

**Return:**

`string` - Return the generated iframe element.

***

### map

Generates an HTML image map with the specified areas and attributes.

This creates an &lt;img&gt; element with a usemap attribute, along with the associated &lt;map&gt; and &lt;area&gt; tags.

```php
public static function map(
    string $src,
    string $name,
    string|array $areas,
    array $attributes = ['image' => [], 'map' => []]
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$src` | **string** | The source URL of the image to be used in the map. |
| `$name` | **string** | The name of the image map (used in the &quot;usemap&quot; attribute). |
| `$areas` | `string\|array<int,array<string,mixed>>` | Prebuilt area markup or one attribute array per area. |
| `$attributes` | `array{image:array<string,mixed>,map?:array<string,mixed>}` | Attributes for the `img` and `map` elements. If passing a custom array, include the `image` key.<br />- 'image' =&gt; array for &lt;img&gt; element attributes<br />- 'map' =&gt; array for &lt;map&gt; element attributes |

**Return:**

`string` - Return the complete HTML string for the image and the associated map element.

***

### document

Generates a full basic HTML document structure.

For `$headers` argument, each element in the array should be an associative array containing the following keys:

- **tag** (string): The HTML tag to generate (e.g., 'meta', 'link', 'script').
- **content** (string): Optional content inside the tag (e.g., for `script`).
- **closeElement** (bool): Whether to close the tag as a block element (default: true if content is provided).
- **attributes** (array): Optional associative array of HTML attributes for the tag.

```php
public static function document(
    string $content,
    string $title,
    string $doctype = 'html5',
    string|array|null $headers = null,
    array $attributes = ['html' => [], 'body' => []]
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$content` | **string** | The HTML content of the page. |
| `$title` | **string** | The title of the page. |
| `$doctype` | **string** | The HTML document type declaration (default: 'html5'). |
| `$headers` | `string&#124;array<array-key, mixed>&#124;null` | Optional elements for the document's &lt;head&gt; (e.g., &lt;meta&gt;, &lt;link&gt;, &lt;script&gt;). |
| `$attributes` | `array<string, array<array-key, mixed>>` | Optional attributes for the &lt;html&gt; and &lt;body&gt; tags.<br />- 'html' =&gt; attributes for the &lt;html&gt; tag.<br />- 'body' =&gt; attributes for the &lt;body&gt; tag. |

**Return:**

`string` - Return the generated HTML document.

***

### xml

Generates a full basic XML document structure with a flexible doctype and additional options.

```php
public static function xml(
    string $content,
    string $version = '1.0',
    string $encoding = 'UTF-8',
    bool $standalone = true,
    string $doctype = 'xhtml11',
    array $attributes = []
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$content` | **string** | The XML content of the document. |
| `$version` | **string** | The XML version (default: '1.0'). |
| `$encoding` | **string** | The character encoding of the document (default: 'UTF-8'). |
| `$standalone` | **bool** | Whether the XML document is standalone (default: true). |
| `$doctype` | **string** | The XML document type declaration (default: 'xhtml11'). |
| `$attributes` | `array<array-key, mixed>` | Optional attributes for the root element. |

**Return:**

`string` - Return the generated XML document.

***

### svg

Generates a full basic XML document structure.

```php
public static function svg(string $content, string $doctype = 'svg10', array $attributes = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$content` | **string** | The SVG content of the document. |
| `$doctype` | **string** | The SVG document type (default:`svg10`). |
| `$attributes` | `array<array-key, mixed>` | Optional attributes for the `svg` tag. |

**Return:**

`string` - Return the generated HTML document.

***

### table

Generates an HTML table with headers, body, and footers.

```php
public static function table(
    string|array $tbody,
    string|array|null $thead = null,
    string|array|null $tfoot = null,
    string|array|null $colgroup = null,
    array $attributes = [],
    ?string $caption = null
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$tbody` | `string&#124;array<array-key, mixed>` | The table body (string or array). |
| `$thead` | `string&#124;array<array-key, mixed>&#124;null` | The table headers (string or array). |
| `$tfoot` | `string&#124;array<array-key, mixed>&#124;null` | The table footers (string or array). |
| `$colgroup` | `string&#124;array<array-key, mixed>&#124;null` | Attributes for table column group (string or array). |
| `$attributes` | `array<array-key, mixed>` | Optional HTML attributes for the table. |
| `$caption` | **string&#124;null** | Optional caption for the table (default: null). |

**Return:**

`string` - Return the generated HTML table.

***

### tcol

Generates a table column group <colgroup> with type.

```php
public static function tcol(array $columns, array $attribute = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$columns` | **array<int, array<string, mixed>>** | An array of table columns attributes for each row. |
| `$attribute` | `array<array-key, mixed>` |  |

**Return:**

`string` - Return the generated colgroup and columns element.

***

### tcell

Generates a table cell with type.

```php
public static function tcell(string $parent, string $type, array $rows, array $attribute = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parent` | **string** | Table cell parent element type (e.g, `thead`, `tbody`, `tfoot`). |
| `$type` | **string** | Table cell children type (e.g, `td`, `th`). |
| `$rows` | `array<array-key, mixed>` | The rows of the table body. Each row can be:<br />- An array of strings (e.g., ['foo', 'bar'])<br />- An array of associative arrays (e.g., [['content' =&gt; 'Foo', 'attributes' =&gt; [...]], ...]) |
| `$attribute` | `array<array-key, mixed>` |  |

**Return:**

`string` - Return the generated table cell element.

***

### tbody

Generates a table body (tbody) with rows.

```php
public static function tbody(array $rows, string $type = 'td', array $attributes = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rows` | `array<array-key, mixed>` | The rows of the table body. Each row can be:<br />- An array of strings (e.g., ['foo', 'bar'])<br />- An array of associative arrays (e.g., [['value' =&gt; 'Foo', 'attributes' =&gt; [...]], ...]). |
| `$type` | **string** | The child element tag name of the table tbody (default: `td`). |
| `$attributes` | `array<array-key, mixed>` | Optional HTML attributes for the tbody. |

**Return:**

`string` - Return the generated tbody element.

***

### thead

Generates a table head (thead) with rows.

```php
public static function thead(array $rows, string $type = 'th', array $attributes = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rows` | `array<array-key, mixed>` | The rows of the table head. |
| `$type` | **string** | The child element tag name of the table thead (default: `th`). |
| `$attributes` | `array<array-key, mixed>` | Optional HTML attributes for the thead. |

**Return:**

`string` - Return the generated thead element.

***

### tfoot

Generates a table footer (tfoot) with rows.

```php
public static function tfoot(array $rows, string $type = 'td', array $attributes = []): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rows` | `array<array-key, mixed>` | The rows of the table footer. |
| `$type` | **string** | The child element tag name of the table tfoot (default: `td`). |
| `$attributes` | `array<array-key, mixed>` | Optional HTML attributes for the tfoot. |

**Return:**

`string` - Return the generated tfoot element.
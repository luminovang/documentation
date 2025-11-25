# URI Class with Internationalized Domain Name (IDN) Support

***

## Overview

The HTTP URI class provides methods for creating and managing URIs, including support for Internationalized Domain Names (IDNs), while adhering to the PSR-7 HTTP Message Interface standards.

***

## Introduction

The Luminova `Uri` class provides an implementation of the `Psr\Http\Message\UriInterface` for constructing, parsing, and manipulating Uniform Resource Identifiers (URIs). This class is designed to comply with the PSR-7 HTTP Message Interface standards and is capable of handling complex URI operations with including IDN (Internationalized Domain Name) support.

***

### Usage Examples

Constructs a new `Uri` instance with optional components.

```php
$uri = new Luminova\Http\Uri(
    'https',
    'username:password',
    'example.com',
    443,
    '/api/resource',
    'key=value',
    'section1'
);

echo $uri; 
// Output: https://username:password@example.com:443/api/resource?key=value#section1
```

---

### Create From Array

Create with an array of URI components.

```php
use Luminova\Http\Uri;

$uriComponents = [
    'scheme' => 'https',
    'host' => 'example.com',
    'path' => '/api/resource',
    'query' => 'key=value',
    'fragment' => 'section1'
];

$uri = Luminova\Http\Uri::fromArray($uriComponents);

// Output: https://example.com/api/resource?key=value#section1
echo $uri;
```

---

### Modifying Components

Each method returns a new instance with the modified component, maintaining immutability.

```php
$uri = new Luminova\Http\Uri('https', '', 'example.com', 443, '/path', '', '');

$newUri = $uri
    ->withScheme('http')
    ->withHost('test.com')
    ->withPath('/new-path')
    ->withQuery('id=123')
    ->withFragment('section');

echo $newUri;
// Output: http://test.com/new-path?id=123#section
```

---

### Adding User Info

```php
$uri = new Luminova\Http\Uri('https', '', 'example.com', 443);

$updatedUri = $uri->withUserInfo('user', 'password');

echo $updatedUri;
// Output: https://user:password@example.com:443
```

---

### IDN Support

Create a URI with an internationalized domain name

```php
use Luminova\Http\Uri;

$uri = new Uri('https', '', '例子.测试', 443, '/path', 'query=value', 'fragment');

// Convert the host to its ASCII representation
try {
    $asciiUri = $uri->toAsciiIdn();
    echo $asciiUri;
    // Output: https://xn--fsq.xn--0zwm56d:443/path?query=value#fragment
} catch (Luminova\Exceptions\ErrorException $e) {
    echo "Error converting to ASCII: " . $e->getMessage();
}
```

---

### With Options for IDN Conversion

You can customize the conversion process by passing specific options to the method. For example, using `IDNA_NONTRANSITIONAL_TO_ASCII`:

```php
use Luminova\Http\Uri;

$uri = new Uri('https', '', 'bücher.de', null, '/store', '', '');

// Convert the host using a non-transitional option
try {
    $asciiUri = $uri->toAsciiIdn(IDNA_NONTRANSITIONAL_TO_ASCII);
    echo $asciiUri;
    // Output: https://xn--bcher-kva.de/store
} catch (ErrorException $e) {
    echo "Error converting to ASCII: " . $e->getMessage();
}
```

***

## Class Definition

* Class Namespace: `Luminova\Http\Uri`
* Class implements:
`Psr\Http\Message\UriInterface`, [Luminova\Interface\LazyObjectInterface](/interfaces/classes.md#lazyobjectinterface), [Luminova\Interface\ArrayableInterface](/interfaces/classes.md#arrayableinterface), `Stringable`

***

## Methods

### constructor

Constructs a new `Uri` instance with optional components. This initializer allows you to define a URI with individual parts, providing flexibility for creating URIs programmatically.

```php
public function __construct(
    string $scheme = '',
    string $userInfo = '',
    string $host = '',
    ?int $port = null,
    string $path = '/',
    string $query = '',
    string $fragment = ''
)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$scheme` | **string** | Optional URI scheme (e.g., &quot;http&quot;, &quot;https&quot;). |
| `$userInfo` | **string** | Optional user information (e.g., &quot;username:password&quot;). |
| `$host` | **string** | Optional host (e.g., &quot;example.com&quot;). |
| `$port` | **int&#124;null** | Optional port (e.g., 80, 443, or null for default ports). |
| `$path` | **string** | Optional path (e.g., &quot;/api/resource&quot;). |
| `$query` | **string** | Optional query string (e.g., &quot;key=value&quot;). |
| `$fragment` | **string** | Optional fragment (e.g., &quot;section1&quot;). |

***

### fromArray

Creates a new Uri instance from an array of URI components.

The `fromArray` method creates a new `Uri` instance from an associative array of URI components. This static constructor is particularly useful when working with the results of functions like `parse_url`.

```php
public static function fromArray(array $parts): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parts` | **array<string, mixed>** | An associative array of URI components. |

**Return:**

`\Psr\Http\Message\UriInterface` - Return a new Uri instance populated with the provided array values.

**Supported keys in the array include:**

- **scheme**: `(string)` - The URI scheme (e.g., "http", "https").
- **user**: `(string)` - The username for authentication.
- **pass**: `(string)` - The password for authentication (appended to the user).
- **host**: `(string)` - The host portion of the URI (e.g., "example.com").
- **port**: `(int|null)` - The port number (e.g., 80, 443).
- **path**: `(string)` - The URI path (e.g., "/foo/bar").
- **query**: `(string)` - The query string (e.g., "key=value").
- **fragment**: `(string)` - The fragment identifier (e.g., "#section").

***

### fromString

Create a URI instance from a string.

Parses a URI string into its individual components (scheme, host, port,
path, and query) and returns a new Uri instance populated with those values.

This method supports both absolute URIs (e.g. `https://example.com/path`)
and relative URIs (e.g. `/login?next=/admin`). If the URI does not define a path, the path defaults to `/`.

```php
public static function fromString(string $uri): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$uri` | **string** | The URI string to parse. |

**Return:**

`static` - Returns a new Uri instance created from the parsed URI.

**Throws:**
- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) - If the URI string is invalid.

***

### getScheme

Retrieves the URI scheme component.

```php
public function getScheme(): string
```

**Return:**

`string` - Return the URI scheme (e.g., "http", "https").

***

### getAuthority

Retrieves the URI authority component.

```php
public function getAuthority(): string
```

**Return:**

`string` - Return the URI authority, including user info, host, and port.

***

### getUserInfo

Retrieves the user information component.

```php
public function getUserInfo(): string
```

**Return:**

`string` - Return the user information (e.g., "username:password").

***

### getHost

Retrieves the host component.

```php
public function getHost(): string
```

**Return:**

`string` - Return the host (e.g., "example.com").

***

### getPort

Retrieves the port component.

```php
public function getPort(): ?int
```

**Return:**

`string` - Return the port number or null if no port is specified.

***

### getPath

Retrieves the path component.

```php
public function getPath(): string
```

**Return:**

`string` - Return the path (e.g., "/api/resource").

***

### getQuery

Retrieves the query string component.

```php
public function getQuery(): string
```

**Return:**

`string` - Return the query string (e.g., "key=value").

***

### getFragment

Retrieves the fragment component.

```php
public function getFragment(): string
```

**Return:**

`string` - Return the fragment (e.g., "section1").

***

### toArray

Convert the URI into an associative array.

Returns the individual URI components as an array. Missing components are returned as empty strings or null where appropriate.

```php
public function toArray(): array
```

**Return:**

`array<string,string|int|null>` - Returns an array representation of the URI.

***

### toString

Converts the URI object to a string representation.

```php
public function toString(): string
```

**Return:**

`string` - Return the full URI as a string.

***

### toAsciiIdn

Converts the URI's host to its ASCII representation using IDN (Internationalized Domain Names) conversion.

This method converts the host component of the URI to its ASCII representation, which is necessary for proper handling of internationalized domain names. It uses the `idn_to_ascii` function with the specified options for the conversion.

```php
public function toAsciiIdn(int $option = \IDNA_DEFAULT, int $variant = \INTL_IDNA_VARIANT_UTS46): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$option` | **int** | The option flag for IDN conversion. Defaults to IDNA_DEFAULT.<br />See the PHP manual for possible values (e.g., IDNA_NONTRANSITIONAL_TO_ASCII). |
| `$variant` | `int` | IDNA variant passed to `idn_to_ascii()`. Defaults to `INTL_IDNA_VARIANT_UTS46`. |

**Return:**

`string` - Return the full URI string with the host converted to its ASCII representation.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If IDN support is unavailable or conversion fails.

***

### withScheme

Returns a new instance with the specified scheme.

```php
public function withScheme(string $scheme): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$scheme` | **string** | The new scheme (e.g., &quot;http&quot;, &quot;https&quot;). |

**Return:**

`self` - Returns a new instance with the updated scheme.

***

### withUserInfo

Returns a new instance with the specified user info.

```php
public function withUserInfo(string $user, ?string $password = null): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$user` | **string** | The username. |
| `$password` | **string&#124;null** | The password (optional). |

**Return:**

`self` - Returns a new instance with the updated user info.

***

### withHost

Returns a new instance with the specified host.

```php
public function withHost(string $host): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$host` | **string** | The new host (e.g., &quot;example.com&quot;). |

**Return:**

`self` - Returns a new instance with the updated host.

***

### withPort

Returns a new instance with the specified port.

```php
public function withPort(?int $port): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$port` | **int&#124;null** | The new port or null for no port. |

**Return:**

`self` - Returns a new instance with the updated port.

***

### withPath

Returns a new instance with the specified path.

```php
public function withPath(string $path): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$path` | **string** | The new path (e.g., &quot;/api/resource&quot;). |

**Return:**

`self` - Returns a new instance with the updated path.

***

### withQuery

Returns a new instance with the specified query string.

```php
public function withQuery(string $query): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$query` | **string** | The new query string (e.g., &quot;key=value&quot;). |

**Return:**

`self` - Returns a new instance with the updated query string.

***

### withFragment

Returns a new instance with the specified fragment.

```php
public function withFragment(string $fragment): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$fragment` | **string** | The new fragment (e.g., &quot;section1&quot;). |

**Return:**

`self` - Returns a new instance with the updated fragment.

***

### getPaths

Split the URI path into segments after trimming leading and trailing slashes.

```php
public function getPaths(): array
```

**Return:**

`string[]` - Returns the path segments. An empty path produces a list containing an empty string.

***

### jsonSerialize

Get the URI components used by `json_encode()`. This method delegates to the same component conversion as `toArray()`.

```php
public function jsonSerialize(): mixed
```

**Return:**

`array<string,string|int|null>` - Returns the URI components keyed by name.
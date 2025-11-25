# Novio HTTP Request Client

***

## Overview

Luminova's HTTP clients for network requests. You can use the lightweight Novio (cURL-based) client or switch to the advanced Guzzle client. Both share the same interface for consistent communication.

***

## Introduction

**Novio** is Luminova’s lightweight HTTP client designed for fast and reliable communication over the web. Built on PHP’s native **cURL** extension, it requires no extra dependencies and is ideal for projects that value performance and simplicity.

**Network Optimized Versatile I/O Operations**

* **N – Network**: Purpose-built for HTTP communication, leveraging native cURL.
* **O – Optimized**: Fast and efficient, minimizing overhead for high-performance apps.
* **V – Versatile**: Handles everything from single requests to concurrent multi-requests.
* **I – I/O (Input/Output)**: Manages all HTTP input/output operations with ease.
* **O – Operations**: Provides reliable request and response handling every time.

It works for everything from quick requests that return small responses to streaming large files using [File Input Stream](/http-request-handling/response-message-stream.md), and can handle single requests or run multiple requests at the same time using PHP’s **CurlMultiHandle**, making it efficient for high-performance applications.

> Luminova also supports the **Guzzle** HTTP client, giving you a consistent way to work with HTTP in PHP while following PHP-FIG standards (PSR-7). 
> You can choose between Novio and Guzzle, and both use the same interface so you can switch without changing your code.
> For a consistent implementation when switching clients, see the [Network Request Helper](/http-clients/http-clients-network-utility.md) documentation.

---

## Usages

See full documentation request [Client Options](/http-clients/http-client-options.md) here.

### Make a Single Request

```php
use Luminova\Http\Client\Novio;

// Create a Novio client and set a base URL
$novio = new Novio(['base_uri' => 'https://example.com/']);

// Send a simple GET request
$response = $novio->request('GET', 'foo', [
    'Content-Type' => 'text/html',
]);

// Print the response body
echo $response->getBody()->getContents();
```

---

### Send a Request in the Background

You can send requests without waiting for them to finish immediately. Novio uses promises, so you can define what happens when the request succeeds or fails.

```php
use Luminova\Http\Client\Novio;

$novio = new Novio(['base_uri' => 'https://example.com/']);

$novio->requestAsync('GET', 'foo', [
    'Content-Type' => 'text/html',
])
->then(function(ResponseInterface $response) {
    // This runs if the request succeeds
    echo $response->getBody()->getContents();
})
->catch(function(Exception $e) {
    // This runs if something goes wrong
    echo $e->getMessage();
})
->error(function(Exception $e) {
    // You can also handle specific errors here
    echo $e->getMessage();
});
```

---

### Run Several Requests at Once

When you need to call multiple URLs quickly, Novio can send them all at the same time using PHP’s CurlMultiHandle.

```php
use Luminova\Http\Client\Novio;

// Queue up several GET requests
$multi = Novio::multi()
    ->add('GET', 'https://example.com')
    ->add('GET', 'https://example.org')
    ->add('GET', 'https://example.net');
```

**Run them and collect all results:**

```php
$multi->run();

$responses = $multi->getResponses();

// Inspect them all at once
var_export($responses);

// Access a specific response
// echo $responses[0]->getBody()->getContents();
```

**Or handle each response as soon as it finishes:**

```php
foreach ($multi->iterator() as $result) {
    echo $result->getBody()->getContents();
}
```

---

### Guzzle Request Client

A wrapper class for **Guzzle** `Luminova\Http\Client\Guzzle`

The Guzzle client gives you more power and flexibility for handling HTTP requests. It’s built on the popular Guzzle library and works seamlessly with the same API as the Novio client, so you can switch between them without rewriting your code.

**Basic Request Example**

```php
use Luminova\Http\Client\Guzzle;

// Create a Guzzle client with a base URL
$client = new Guzzle([
    'base_uri' => 'https://example.com/'
]);
```

> **Why use the Guzzle client?**
>
> * **More features out of the box** – Handles async requests, retries, request pools, and more advanced scenarios.
> * **Easy to extend** – Works with middleware and plugins for logging, caching, authentication, and other extras.
> * **Same interface as Novio** – Swap out Novio for Guzzle (or vice versa) without changing your code structure.

***

### multi

Create a Novio client with a cURL multi handle for concurrent requests.

```php
public static function multi(array $config = []): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$config` | `array<string,mixed>` | Default client options. |

**Return:**

`self` - Returns a client in multi mode.

***

### add

Queue a request on a client created with `multi()`. Calling this on a single-request client throws `RequestException`.

```php
public function add(string $method, UriInterface|string $uri = '', array $options = []): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$method` | `string` | HTTP method. |
| `$uri` | `UriInterface\|string` | Target URI. |
| `$options` | `array<string,mixed>` | Options for this request. |

**Return:**

`self` - Returns the current client.

***

### run

Execute queued requests concurrently and collect their responses for `getResponses()`. Requires a client initialized with `multi()`.

```php
public function run(): void
```

***

### getResponses

Retrieve the responses collected by `run()`.

```php
public function getResponses(): array
```

**Return:**

`array<int,Psr\Http\Message\ResponseInterface>` - Returns responses keyed by job ID.

***

### iterator

Execute queued requests and iterate over responses as they complete. Requires a client initialized with `multi()`.

```php
public function iterator(): Generator
```

**Return:**

`Generator<int,Psr\Http\Message\ResponseInterface,void,void>` - Yields responses keyed by job ID.

***

### getConfigs

Get the default configuration passed to the client constructor.

```php
public function getConfigs(): array
```

**Return:**

`array<string,mixed>` - Returns the default options keyed by name.

***

### getMultiPart

Normalize multipart entries. A string naming a readable file is converted to a `CurlFile`. Other strings are used as form data.

```php
public static function getMultiPart(array $items): array
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$items` | `array<int,array{name:string,contents:string\|CurlFile,filename?:string}>` | Multipart form entries. Each entry requires a name and contents. |

**Return:**

`array<int,array{name:string,contents:string|CurlFile,filename?:string}>` - Returns the normalized entries. Missing names or unsupported content types raise `RequestException`.

The constructor and shared methods `getClient()`, `getConfig()`, `setOption()`, `send()`, `sendRequest()`, `sendAsync()`, `request()`, and `requestAsync()` are covered in the [HTTP Clients reference](/http-clients/http-client-drivers#lmv-docs-shared-methods).
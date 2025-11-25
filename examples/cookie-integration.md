# Write and Read Cookies

***

## Overview

Store a browser preference, read a cookie on a later request, and parse a Set-Cookie value.

***

## Introduction

The browser receives a cookie in the HTTP response and can send it back on a later request. Run the write example before sending response output, then reload the page to try the read example. See the [Reading and Setting HTTP Cookies](/cookies/cookie-handling.md).

***

### Store a Theme Preference

Use a cookie to remember a non-sensitive value such as a display theme. Setting a nonempty value in the constructor queues the cookie for the response.

```php
use Luminova\Cookies\Cookie;

new Cookie('theme', 'dark');
```

***

### Read the Preference on the Next Request

Construct the cookie with its name only. Use `has()` to check whether the browser sent it and `get()` to read its value.

```php
use Luminova\Cookies\Cookie;

$cookie = new Cookie('theme');
$theme = $cookie->has() && $cookie->get() === 'dark' ? 'dark' : 'light';

echo $theme;
```

Use `getName()`, `getPath()`, or `getOptions()` to inspect the cookie configuration.

***

### Store and Read Multiple Preferences

Pass an array to store related preferences together.

```php
use Luminova\Cookies\Cookie;

new Cookie('preferences', ['theme' => 'dark', 'density' => 'compact']);
```

On the next request, pass a key to `get()` for a single preference or call it with no arguments for the full value.

```php
use Luminova\Cookies\Cookie;

$cookie = new Cookie('preferences');

$density = $cookie->get('density'); // compact
$preferences = $cookie->get();     // ['theme' => 'dark', 'density' => 'compact']
```

***

### Create a Cookie from a Set-Cookie Value

Pass the header value without the `Set-Cookie:` prefix. This creates a cookie and sets its value, so call it before writing output.

```php
use Luminova\Cookies\Cookie;

$cookie = Cookie::newFromString('theme=dark; Path=/; HttpOnly; SameSite=Lax');
```
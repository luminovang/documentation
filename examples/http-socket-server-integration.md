# Run an HTTP Socket Server

***

## Overview

Start the HTTP socket server and register handlers for local HTTP or WebSocket communication.

***

## Introduction

Run this example as a local CLI process in its own terminal. Use a loopback address for the first test and choose an available port. Start the server before testing a handler from another terminal or a browser. See the [Real-Time Communication using HTTP Socket Server](/http-socket-server/real-time-communication.md).

***

### Getting Started

#### Prerequisites
- **Luminova Framework**: Make sure you've installed the framework and its dependencies.
- **PHP CLI with PCNTL**. Check that `php -m` lists `pcntl` before you start.

***

### Setting Up the Server

1. **Autoload Dependencies**: Before running the server, you'll need to load the composer dependencies. This is handled automatically by Luminova's `Boot.php`.

```php
use Luminova\Boot;

require __DIR__ . '/system/Boot.php';
Boot::cli();  // Initialize CLI environment
```

2. **Create the Server**: Instantiate the `Http Server` class by specifying the `IP` address and `port`. For example, we’re binding it to `127.0.0.1` on port `8081`.

```php
use Luminova\Http\Client\Server;

$server = new Server('127.0.0.1', 8081, false);
```

> **Note:** Here we passed the third parameter `$autostart` to `false`, so we can manually handle start and shutdown with commands.

3. **Server Control Commands**: In this example the script supports options to start, stop, or kill the server via command line flags.

```bash
# Start the server
php server --start

# Stop the server
php server --stop

# Force stop the server and kill the port process
php server --stop --kill
```

***

### Create the Server Script

Save the example as `server` in the project root. In a PHP file, place `<?php` before the code below.

```php
// /server
use Luminova\Boot;
use Luminova\Http\Client\Server;
use Luminova\Http\Message\Response;
use Luminova\Interface\RequestInterface;

/**
 * Autoload composer dependencies
 */
require __DIR__ . '/system/Boot.php';

// Initialize the CLI environment
Boot::cli();

// Create a new instance of the HTTP server
$server = new Server('127.0.0.1', 8081, false);
$options = getopt("", [
    "start::",
    "stop::",
    "kill::"
]);

// Enable debug mode
$server->debug();

// Enable WebSocket support
$server->websocket();

// Set up connection handler
$server->connect(function(array $client) {
    logger('debug', "Connected: ", $client);
});

// Set up disconnection handler
$server->disconnect(function(array $client) {
    logger('debug', "Disconnected: ", $client);
});

// Set up error handler
$server->error(function(RequestInterface $request, string $type) {
    return new Response(
        body: "Form submitted!",
        statusCode: 200,
        headers: ['Content-Type' => 'text/plain']
    );
});

// Set up GET route for the root URL
$server->get('/', function(RequestInterface $request) {
    return new Response(
        body: "<h1>Hello, World!</h1>",
        statusCode: 200,
        headers: ['Content-Type' => 'text/html']
    );
});

// Set up GET route for user endpoint
$server->get('/user', function(RequestInterface $request) {
    $name = $request->getGet('name', 'Guest');
    return new Response(
        body: "Hello, {$name}",
        statusCode: 200,
        headers: ['Content-Type' => 'text/plain']
    );
});

// Set up POST route for form submission
$server->post('/submit', function(RequestInterface $request) {
    return new Response(
        body: "Form submitted!",
        statusCode: 200,
        headers: ['Content-Type' => 'text/plain']
    );
});

 $server->get('/foo', function(RequestInterface $request) {
    return "HTTP/1.1 200 OK\r\nContent-Type: text/plain\r\n\r\Response string from foo!";
});

// Set up WebSocket message acceptance handler
$server->accept('/ws(?:/.*)?', function(string $message, array $payload) {
	logger('debug', "Websocket Message: {$message}", $payload);
});

// Set up socket.io message acceptance handler
$server->accept('/socket.io(?:/.*)?', function(string $message, array $payload) {
	logger('debug', "SocketIO Message: {$message}", $payload);
});

// Start the server
if(isset($options['start'])){
    $server->start()->run(sleep: 0);
}

if(isset($options['stop'])){
    $server->shutdown(isset($options['kill']));
}

// Exit the script
exit(0);
```

***

### Test the GET Route

With the server running, open a second terminal and make a request.

```bash
curl 'http://127.0.0.1:8081/user?name=Sam'
```

The response body is `Hello, Sam`. Stop the foreground server with **Ctrl+C**.
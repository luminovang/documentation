# Application Logger Helper

***

## Overview

Logger helper centralizes application logging and dispatches messages to supported channels.

***

## Introduction

The **Logger** class is a helper in Luminova for handling application logs. It provides a unified set of static, level-based methods for writing logs across multiple channels. Acting as a dispatcher, it works with any **PSR-3 compliant logger** configured in your application’s service kernel.

When [Luminova NovaLogger](/error-logging/nova-logger.md) is used as the default logger, the `dispatch()` method automatically routes **critical logs** to a **remote server, Telegram, or email** based on your environment configuration (`.env`) when running in production.

---

## Key Features

* **PSR-3 Compliant**: Accepts `LoggerInterface` for seamless integration with third-party loggers.
* **Ready by Default**: Preconfigured and enabled, ready to use.
* **Multi-Channel Logging**: Supports files, remote servers, email, and Telegram.
* **Automatic Context Injection**: Enriches logs with relevant HTTP request data for easier debugging.

---

## Customization

### Using a Custom Logger

You can replace the default logger with any PSR-compliant implementation by returning it from the `getLogger` method in your `App\Kernel` class.

```php
// /app/Kernel.php
namespace App;

use Monolog\Logger;
use Psr\Log\LoggerInterface;
use Monolog\Handler\StreamHandler;

final class Kernel implements ServiceKernelInterface
{
    public function getLogger(): ?LoggerInterface
    {
        return (new Logger('custom-channel'))
            ->pushHandler(
                new StreamHandler(root('/writeable/logs/', 'debug.log'))
            );
    }
}
```

> **Note:**
> This allows you to switch logging implementations without changing application code.
> Ensure your custom logger implements `Psr\Log\LoggerInterface`.

---

### Auto Log Context

The **Auto Log Context** feature automatically adds useful request-based information to your logs. This is helpful when tracing issues tied to specific users, clients, or requests.

#### Configuration

Set the following static properties in your logger configuration:

```php
// /app/Config/Logger.php
namespace App\Config;

use Luminova\Base\AbstractConfig;

class Logger extends AbstractConfig
{
    public static ?string $contextFieldName = 'username';
    public static ?string $contextHeaderName = 'X-API-CLIENT-ID';
}
```

* **`$contextFieldName`**: Extracts a value from request data (`GET`, `POST`, or payload).
* **`$contextHeaderName`**: Extracts a value from a specific HTTP header.

**Example:**

If a client reports an intermittent issue, including their `X-API-CLIENT-ID` or `username` ensures every related log entry carries that identifier.

> **When Enabled**,
> **core framework logs** (errors, exceptions, and system logs) automatically include these context values when available.

---

## Usages

### Global Helper Function

The global `logger()` helper provides a quick way to write logs without creating a logger instance.

```php
use function Luminova\Funcs\logger;

// Informational log
logger('info', 'This is an informational message.');

// Remote log (URL)
logger('https://example.com/api/log', 'This is a remote log message.');

// Email log
logger('peter@example.com', 'This is an email log message.');

// Telegram log
logger('123456789', 'This is a Telegram log message.');
```

---

### Using Static Methods

You can log messages directly using static methods on the `Logger` class.

```php
use Luminova\Logger\Logger;

Logger::info('This is an informational message.');
Logger::error('This is an error message.');
Logger::log('critical', 'This is a critical issue.');
```

This approach is ideal for quick logging without managing logger instances.

---

## Log Dispatching

### Automatic Dispatch in Production

The `Logger::dispatch()` method automatically sends logs to an external destination based on your environment configuration. Destinations are evaluated in the following priority order:

1. **Email** (`logger.mail.logs`)
2. **Remote URL** (`logger.remote.logs`)
3. **Telegram** (`logger.telegram.bot.token` + `logger.telegram.bot.chat.id`)
4. **Local error log** (fallback if no other destination is configured)

```php
Logger::dispatch('error', 'This is an error message.');
```

> Only one destination is used per dispatch, following the priority above.

---

### Dispatch Configuration

You can configure which log levels are eligible for dispatching and where logs are sent via your `.env` file:

```ini
# /.env

# Define log levels that should trigger remote, email, or Telegram dispatch
logger.dispatch.levels = [critical,emergency,alert,exception]

# Send logs to email
logger.mail.logs = logs@example.com

# Send logs to a remote server
logger.remote.logs = https://example.com/logs/ingest
# Shared encryption key for remote logging
logger.remote.shared.key = key:secret

# Send logs to a Telegram bot
logger.telegram.bot.token = bot:token
logger.telegram.bot.chat.id = chat:id
```

> **Notes:**
>
> * `dispatch()` is intended for **critical or high-priority logs** in production.
> * Development mode defaults to **local file logging** unless an explicit destination is provided.
> * Only **one destination** is used per dispatch call, based on the configured priority.

---

### Send Logs by Email

To send logs by email, set the `logger.mail.logs` environment variable to a valid email address.

**Manual dispatch:**

```php
Logger::dispatch('peter@example.com', 'Critical error detected.');
```

Or call the helper directly:

```php
Logger::mail('peter@example.com', 'Critical error detected.');
```

---

### Send Logs to a Remote URL

To forward logs to a remote endpoint, configure `logger.remote.logs` with the target URL.

**Manual dispatch:**

```php
Logger::dispatch('https://example.com/api/log', 'Critical error detected.');
```

Or use the shortcut method:

```php
Logger::remote('https://example.com/api/log', 'Critical error detected.');
```

---

### Send Logs to Telegram

To send logs to Telegram, configure the target chat ID using `telegram.bot.chat.id`.

**Manual dispatch:**

```php
Logger::dispatch('123456789', 'Critical error detected.');
```

Or call the Telegram method directly:

```php
Logger::telegram('123456789', 'Critical error detected.');
```

> The bot token is read from the `logger.telegram.bot.token` environment variable.

---

### Use a Different Telegram Bot Token

To send a log using a bot token other than the default (`.env`), call the logger instance directly or use `Luminova\Logger\NovaLogger` class instead.

**Example:**

```php
Logger::logger()
		->telegram('123456789', 'Bot:Token', 'Log message to Telegram');
```

**Parameters:**

* `123456789` – Target chat ID
* `Bot:Token` – Custom bot token
* `Log message to Telegram` – Log message content

---

## Repeated Logging

You can merge multiple or repeated messages into a single log entry. This improves readability and reduces write overhead.

> This approach formats each entry first, then sends everything in one log call.

---

### Literal Log Entries

Build the log content manually using `Logger::entry()`:

```php
use Luminova\Logger\Logger;
use Luminova\Logger\LogLevel;

$entry = Logger::entry(LogLevel::DEBUG, 'Debug message one');
$entry .= Logger::entry(LogLevel::DEBUG, 'Debug message two');

Logger::debug($entry);
```

---

## Log Entry Object

The **Entry** class allows you to collect multiple log messages and dispatch them in a single call.
Use it when working with structured logs, multi-line output, when attaching context per entry or reduce repeated logger calls.

---

### Log Entry Usage

```php
use Luminova\Logger\Entry;
use Luminova\Logger\LogLevel;

$entry = new Entry(LogLevel::DEBUG);

$entry->add('Debug message one', ['step' => 1]);
$entry->add('Debug message two', ['step' => 2]);

// Dispatch all entries
$entry->log();
```

---

### Log Entry Helper Methods

```php
$entry->isEmpty();     // Check if no entries exist
$entry->count();       // Get total entries
$entry->clear();       // Remove all entries
$entry->toString();    // Convert entries to string
$entry->getEntries();  // Retrieve array of entries
```

***

## Class Definition

* Class namespace: `Luminova\Logger\Logger`
* This class marked as final

***

## Methods

### logger

Return the active PSR-compliant logger instance.

Falls back to the default `NovaLogger` if no custom logger is configured in `App\Kernel->getLogger()`.

```php
public static function logger(): LoggerInterface
```

**Return:**

`LoggerInterface` - Return the active logger instance.

***

### emergency

Logs a system emergency (highest severity).

```php
public static function emergency(string $message, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$message` | **string** | The emergency message to log. |
| `$context` | `array<array-key, mixed>` | Additional context data (optional). |

***

### alert

Logs an alert that requires immediate action.

```php
public static function alert(string $message, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$message` | **string** | The alert message to log. |
| `$context` | `array<array-key, mixed>` | Additional context data (optional). |

***

### critical

Logs a critical condition that requires prompt attention.

```php
public static function critical(string $message, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$message` | **string** | The critical message to log. |
| `$context` | `array<array-key, mixed>` | Additional context data (optional). |

***

### error

Logs an error that prevents execution but does not require immediate shutdown.

```php
public static function error(string $message, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$message` | **string** | The error message to log. |
| `$context` | `array<array-key, mixed>` | Additional context data (optional). |

***

### warning

Logs a warning about a potential issue.

```php
public static function warning(string $message, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$message` | **string** | The warning message to log. |
| `$context` | `array<array-key, mixed>` | Additional context data (optional). |

***

### notice

Logs a normal but significant event.

```php
public static function notice(string $message, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$message` | **string** | The notice message to log. |
| `$context` | `array<array-key, mixed>` | Additional context data (optional). |

***

### info

Logs general informational messages.

```php
public static function info(string $message, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$message` | **string** | The info message to log. |
| `$context` | `array<array-key, mixed>` | Additional context data (optional). |

***

### debug

Logs debugging information for developers.

```php
public static function debug(string $message, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$message` | **string** | The debug message to log. |
| `$context` | `array<array-key, mixed>` | Additional context data (optional). |

***

### exception

Logs an exception with additional context.

```php
public static function exception(Throwable|string $message, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$message` | `Throwable&#124;string` | The exception message to log. |
| `$context` | `array<string&#124;int,mixed>` | Additional context data (optional). |

***

### php

Logs a PHP runtime error.
Alias for `phpError`, logs PHP-related issues.

```php
public static function php(string $message, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$message` | **string** | The php message to log. |
| `$context` | `array<array-key, mixed>` | Additional context data (optional). |

***

### metrics

Logs performance and metric data.

```php
public static function metrics(string $data, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | `string` | The profiling data to log. |
| `$context` | `array<string&#124;int,mixed>` | Additional context data (optional). |

***

### log

Write log a message at a specified log level.

```php
public static function log(string $level, string $message, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$level` | `string` | The log level (e.g., `LogLevel::INFO`, `emergency`). |
| `$message` | `string` | The log message. |
| `$context` | `array<string&#124;int,mixed>` | Additional context data (optional). |

**Throws:**

- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) - If logger does not implement LoggerInterface

***

### tracer

Sets a debug trace to the active logger, if tracing is supported.

This method forwards the given trace data to the internal logger
only when the logger instance supports tracing (NovaLogger).

If tracing is unavailable or unsupported, the call is safely ignored.

```php
public static function tracer(array $trace): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$trace` | `array<array-key,mixed>` | Debug trace data (stack trace, context, metadata). |

**Return:**

`bool` - Returns true when the trace was accepted by the logger, false when tracing is not supported or no logger is available.

***

### entry

Generates a log entry with an ISO 8601 timestamp (including microseconds).

This method is useful for logging multiple messages that share the same severity level, especially in loops or batch operations. Instead of logging each entry separately, you can construct multiple log entries and log them all at once for better efficiency.

```php
public static function entry(
    string $level,
    string $message,
    array $context = [],
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$level` | `string` | The log severity level (e.g., `LogLevel::INFO`, `LogLevel::ERROR`). |
| `$message` | `string` | The main log message. |
| `$context` | `array<string,mixed>` | Optional contextual data for the log entry (default `[]`). |

**Return:**

`string` - Return the formatted log entry in plain text, ending with a newline.

**Example:**

```php
use Luminova\Logger\Logger;
use Luminova\Logger\LogLevel;

$entry = Logger::entry(LogLevel::DEBUG, 'Debug message one');
$entry .= Logger::entry(LogLevel::DEBUG, 'Debug message two');

// Log both entries
Logger::debug($entry);
```

***

### dispatch

Dispatch a log message to a local or remote destination.

The destination is resolved from `$to`, which may be a log level, email address,
URL (Slack or generic webhook), Telegram chat ID, or `null` to use configured defaults.

**Resolution flow:**

- **Log level** → write locally unless marked dispatchable (`logger.dispatch.levels`).
- **Null** → resolve from configured destinations.
- **Email / URL / Telegram** → send to remote handler.

If resolution falls back to a log level, the message is logged locally.
An exception is thrown only when an explicit destination is provided but cannot be resolved.

  * `logger.mail.logs` → Set email address to send logs to email.
  * `logger.remote.logs` → Set URL for remote logging URL.
  * `logger.slack.webhook` → Set Slack webhook URL.
  * `logger.telegram.bot.token` → Set Telegram Bot Token.

> The `logger.dispatch.levels` option defines the log levels eligible for remote dispatch.
> Only messages matching these levels will be sent to external destinations.
> (default: `[critical, emergency, alert, exception]`)

```php
public static function dispatch(string|int|null $to, string $message, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$to` | `string&#124;int&#124;null` | Target destination or `null` for auto-resolve. |
| `$message` | `string` | The log message content.. |
| `$context` | `array<string&#124;int,mixed>` | Optional context data. |

**Throws:**

- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) - If `$to` is invalid or unsupported.
- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If a dispatch handler is unavailable or misconfigured.

> **Note:**
>
> If `logger.dispatch.levels` is not set in `.env`, the default will be used.

***

### mail

Sends a log message via email.

This method validates the email address and message, then sends the log message to the specified email address using the configured logger.

```php
public static function mail(string $email, string $message, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$email` | `string` | The email address to send the log message to. |
| `$message` | `string` | The log message content. |
| `$context` | `array<string&#124;int,mixed>` | Optional context data to append.. |

**Throws:**

- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) - If the provided email address is invalid.
- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If the logger doesn't support email functionality.

***

### remote

Sends a log message to a remote server via HTTP POST.

This function sends a log message to a specified remote server using HTTP POST. The function validates the URL and ensures that the log message is not empty.

If the URL is invalid or the log message is empty, the function returns without performing any action.

```php
public static function remote(string $url, string $message, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | `string` | The URL of the remote server to send the log message to. |
| `$message` | `string` | The log message content. |
| `$context` | `array<string&#124;int,mixed>` | Optional context data to append.. |

**Throws:**

- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) - If the provided URL is invalid.
- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If the logger doesn't support remote logging functionality.

See [HTTP Remote Logging](/error-logging/remote-logging.md) for more guides.

***

### telegram

Sends a log message to a Telegram chat using the Telegram Bot API.

```php
public static function telegram(string|int $chatId, string $message, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$chatId` | `string&#124;int` | The chat ID to send the message to. |
| `$message` | `string` | The log message content. |
| `$context` | `array<string&#124;int,mixed>` | Optional context data to append.. |

**Throws:**

- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) - If the provided chat Id is invalid.
- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If the logger doesn't support telegram logging functionality.

> **Note:**
> Set Telegram bot token in `env(`logger.telegram.bot.token`)` and provide Bot `$chatId`.

***

### slack

Send a log message to a Slack channel using an incoming webhook.

This delivers markdown formatted message to Slack via the webhook URL.

```php
public static function slack(string $webhookUrl, string $message, array $context = []): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$webhookUrl` | `string` | Slack incoming webhook URL. |
| `$message` | `string` | The log message content. |
| `$context` | `array<string,mixed>` | Optional context data to append.. |

**Throws:**

- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) - If the provided webhook URL is invalid.

***

### tryLog

Safely attempts to write a log entry without interrupting execution.

```php
public static function tryLog(
    string|int $level,
    string $message,
    array $context = []
): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$level` | `string&#124;int` | Log severity level or channel identifier. |
| `$message` | `string` | Log message to record. |
| `$context` | `array<string&#124;int,mixed>` | Optional structured context data for interpolation or metadata (default `[]`). |

**Return:**

`bool` - True if the log was successfully written, false if logging failed.

***

### tryDispatch

Safely attempts to dispatch a log message without throwing exceptions.

```php
public static function tryDispatch(
    string|int|null $to,
    string $message,
    array $context = []
): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$to` | `string&#124;int&#124;null` | Target destination (log level, email, URL, Telegram chat ID, or null for default env log destination). |
| `$message` | `string` | Log message to dispatch. |
| `$context` | `array<string&#124;int,mixed>` | Optional structured context data (default `[]`). |

**Return:**

`bool` - Returns true if dispatch completed without throwing, or false if an exception occurred.

***

### close

Close the logger or its active log streams.

```php
public static function close(bool $closeAll = true): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$closeAll` | `bool` | Whether to close all registered streams or handlers. |

***

### tail

Read log entries from a log file using different access modes.

```php
public static function tail(
    string|int $level,
    int $mode = self::READ_MODE_TAIL,
    ?int $lines = 20,
    int $offset = 0,
    float|int $sleep = 1,
    ?int $megabytes = null
): Generator|array|null
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$level` | `string&#124;int` | Log level identifier or numeric value. |
| `$mode` | `int` | Read mode: - Logger::READ_MODE_TAIL Returns latest log entries using (default behavior) - Logger::READ_MODE_STREAM Streams entire file sequentially - Logger::READ_MODE_FOLLOW Live stream of appended log entries |
| `$lines` | `?int` | Number of entries to return in (`tail` and `stream`) mode. - If null in tail mode default to `20`. - If null in stream mode, no limit will be applied. |
| `$offset` | `int` | Number of newest entries to skip (tail mode only) (default `0`). |
| `$sleep` | `float&#124;int` | Delay in seconds between polling iterations in `follow` mode (default `1`). |
| `$megabytes` | `?int` | Maximum memory allowed for tail buffering in megabytes (default `null`). |

**Return:**

`Generator|array<int,string>|null` - Returns lines in oldest-to-newest order in tail mode, a generator in stream or follow mode, or null when the file is missing.
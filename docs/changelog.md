# Luminova 3.9.5 Changelog

***

## Overview

Release changes and upgrade steps for Luminova 3.9.5, including Redis caching, task scheduling, controller and model extension points, and HTTP response APIs.

***

## Introduction

Luminova `3.9.5` adds Redis caching, updates the framework’s extension points, and introduces a new filesystem task scheduler. This release also revises controller discovery, database model APIs, HTTP response handling, structured data, and PHP stream wrappers.

---

## Added

- **Redis cache driver.** Use `RedisCache` or select the Redis provider through the service kernel. The driver supports persistent connections, single and bulk cache operations, key scanning, expiration, and delayed retrieval. It requires the PHP Redis extension and a Redis server. [Redis Cache](/caching/redis-cache.md)
- **Filesystem task scheduler.** Extend `AbstractTaskScheduler` to define recurring jobs and run them through the Novakit scheduler. The scheduler accepts cron expressions, calendar dates, intervals, and time zones. [Filesystem Task Scheduler](/background-tasks/filesystem-task-scheduling.md)
- **Shared stream wrapper base.** `AbstractStreamWrapper` provides protocol registration, discovery, and default PHP stream callbacks. `StreamWrapper` uses it for local filesystem streams, and `PhpEvalStream` uses it for framework-generated PHP source. [Stream Wrapper Base Class](/abstract-classes/base-stream-wrapper.md) · [File Stream Wrapper](/storages-files-directories/file-stream-wrapper.md) · [PHP Evaluation Stream Wrapper](/storages-files-directories/code-evaluation-stream-wrapper.md)
- **HTTP header helpers.** Added `Header::getDefault()`, `Header::getNoCacheHeaders()`, and `Header::sendNoContentHeaders()` for building response headers and sending HTTP 204 responses. [HTTP Headers](/http-request-handling/header-variables.md)
- **IP lookup cache management.** Added `IP::clearInfoCache()` to remove cached lookup data for an individual address or clear the lookup cache. [Client IP Address](/http-request-handling/client-ip-address.md)
- **Structured data builders.** Added dedicated article and product schema builders, with support for author details, images, publication dates, offers, availability, and product condition. [Structured Data](/url-audits-seo-tools/embedding-structured-data.md)

---

## Changed

### Application bootstrap and routing

- Introduced `AbstractApplication` and `AbstractKernel` as the application and service kernel extension points. `Boot::http()` now declares `AbstractApplication` as its return type. [Application Class](/foundation-classes/abstract-core-application-class.md)
- The service kernel exposes provider methods for sessions, logging, email, HTTP clients, and caching. See [Service Kernel](/foundation-classes/abstract-service-kernel.md).
- Renamed `Luminova\Routing\DI` to `Luminova\Routing\DependencyResolver`.
- Updated the attribute compiler to check that discovered controllers are instantiable and implement `RoutableInterface`. CLI discovery resolves the group from `#[Command]` or the controller’s `#[Group]` and includes command aliases. [Routing Overview](routing/routing-resolution-overview.md)
- Updated bootstrap warmup, PHPVCI shared-autoload handling, and application and framework error-template lookup.

---

### Controllers, Novakit, and scheduled tasks

- Introduced separate controller bases under `Luminova\Base\Http` and `Luminova\Base\Cli`. Routable CLI commands extend `AbstractController`, and commands registered directly with Novakit extend `AbstractConsole`.
- Updated Novakit’s console registration to check the `AbstractConsole` contract and report when a class uses the wrong base.
- Replaced the legacy cron worker and configuration with the scheduler worker and `AbstractTaskScheduler`. Scheduled jobs specify the handler class and method separately.
- Updated database task queue extensions to use `AbstractTaskQueue` and `TaskQueueTables`.

---

### Database and models

- Introduced `Luminova\Base\Database\AbstractModel` and the database-specific `AbstractConfig`. Custom PDO and MySQLi configurations and drivers use the new configuration base.
- Updated model hydration and attribute access, column allowlists, serialization, and query helpers for creating and updating records. [Database Models](/abstract-classes/base-database-models.md)
- Added `Builder::getCache()` to expose the query builder’s cache instance. [Query Builder](/database-classes/query-builder.md)
- Renamed the table definition method from `getCreateQuery()` to `getQueryDefinition()`.

---

### HTTP, templates, and error handling

- Updated `Template\Response` with explicit APIs for content, headers, compression, HTML minification, and failure status. [Template Response Handling](/templates/template-response-handling.md)
- Changed template response redirects to accept a boolean Refresh-header option. The namespaced `redirect()` and `back()` helpers use the same boolean option.
- Updated default and no-cache headers. HTTP 204 responses remove content-related headers, and secure requests receive the default HSTS header.
- Updated Novio to allow callers to suppress selected outgoing headers and to include more context in request exceptions. [Novio HTTP Client](/http-clients/novio-http-client.md)
- Changed `IP::info()` to return an associative result with `success` and either `details` or `error`.
- Updated exception formatting through `Luminova\Foundation\Error\Error::sanitize()` and `Error::toArray()`. Review the response fields if your application maps framework exceptions into a custom JSON payload. [Exception Handling](/error-handling/exception-handling.md)

---

### Utilities and integrations

- Renamed `Luminova\Utility\Util` to `Luminova\Utility\Formatter`. Moved deterministic identifier generation to `Random::identifier()` and verification to `Validator::isIdentifier()`. Both methods default to `sha256`. If you choose a different algorithm, pass it to both calls.
- Updated the namespaced `sanitize()` and `strict()` helpers to use Formatter constants. [Namespaced Helpers](/global-helpers/namespaced-helper-functions.md)
- Updated async and promise contracts to use `AwaitableInterface`. `Async::await()` accepts an `AwaitableInterface`, a `Fiber`, or a callable. The namespaced `await()` helper accepts an awaitable. [Async and Fibers](/components/async-await-fiber.md)
- Changed `Serializer::unserialize()` to return `?object` and added `Serializer::isAnonymous()`. Check that a restored object is a `Closure` before invoking it. [Anonymous Object Serialization](/utilities/anonymous-serializer.md)
- Updated `CronInterval::convert()` to accept a reference time as its second argument. Pass the time zone using the named `timezone` argument.
- Updated extension contracts for AI agents, email templates, caches, cookies, and session handlers. Google Authenticator and the rate limiter also expose cache configuration through `setCache()`.

---

## Deprecated

These compatibility classes remain available in 3.9.5. Use their replacements in new code and update existing imports and parent classes when migrating. Class names in the tables are relative to `Luminova\`.

| Deprecated class | Replacement | Documentation |
|---|---|---|
| `Foundation\Core\Application` | `Foundation\Core\AbstractApplication` | [Application Class](/foundation-classes/abstract-core-application-class.md) |
| `Foundation\Core\ServiceKernel` | `Foundation\Core\AbstractKernel` | [Service Kernel](/foundation-classes/abstract-service-kernel.md) |
| `Base\Controller` | `Base\Http\AbstractController` | [HTTP Controllers](/abstract-controller-classes/base-http-controllers.md) |
| `Base\Command` | `Base\Cli\AbstractController` | [Routable CLI Controllers](/abstract-controller-classes/base-routable-cli-command-controllers.md) |
| `Base\Console` | `Base\Cli\AbstractConsole` | [Novakit Console Controllers](/abstract-controller-classes/base-novakit-cli-console-controllers.md) |
| `Base\Model` | `Base\Database\AbstractModel` | [Database Models](/abstract-classes/base-database-models.md) |
| `Config\Configuration` | `Base\AbstractConfig` | [Application Configuration](/abstract-classes/base-configs.md) |
| `Config\DatabaseConfig` | `Base\Database\AbstractConfig` | [Database Configuration](/abstract-classes/base-database-config.md) |

---

## Removed

Update calls, imports, and type declarations that use these former APIs.

| Removed API | Replacement or migration | Documentation |
|---|---|---|
| `Routing\DI` | `Routing\DependencyResolver` | [Controller Dependency Injection](/routing/controllers-dependency-injection.md) |
| `Utility\Util` | `Utility\Formatter`, `Random::identifier()`, and `Validator::isIdentifier()` | [Value Formatting](/utilities/values-formatting.md) · [Random](/utilities/randomizer.md) · [Value Validation](/utilities/values-validation.md) |
| `Config\CronTaskConfig` and `cronTime()` | Extend `Base\AbstractTaskScheduler`, register handlers in `schedule()`, and call `expression()` for cron expressions. | [Filesystem Task Scheduling](/background-tasks/filesystem-task-scheduling.md) |
| `Base\AIAgent` | `Base\AbstractAiAgent` | [AI Agent Base Class](/abstract-classes/base-ai-agents.md) |
| `Base\Cache` | `Base\AbstractCache` | [Redis Cache](/caching/redis-cache.md) |
| `Base\Cookie` | `Base\AbstractCookie` | [Cookie](/cookies/cookie-handling.md) |
| `Base\Mailer` | `Base\AbstractEmailTemplate` | [Email Templates](/abstract-classes/base-email-templates.md) |
| `Base\SessionHandler` | `Base\AbstractSessionHandler` | [Session Handlers](/abstract-classes/base-session-storage-handlers.md) |
| `Base\Queue` and `Base\Helper\QueueTables` | `Base\AbstractTaskQueue` and `Base\Helper\TaskQueueTables` | [Database Task Queues](/abstract-classes/base-database-task-queues.md) |
| `Database\Driver\Helpers\AbstractBaseDriver` | `Database\Driver\Helpers\AbstractDatabaseDriver` | [PDO Driver](/database-classes/pdo-driver-class.md) · [MySQLi Driver](/database-classes/mysqli-driver-class.md) |
| `Interface\Arrayable` and `Interface\Awaitable` | `Interface\ArrayableInterface` and `Interface\AwaitableInterface` | [Interfaces](/interfaces/classes.md) |
| `Table::getCreateQuery()` | `Table::getQueryDefinition()` | [Table Schema Definition](/database-classes/table-schema-definition.md) |
| `Template\Response::getProtocolVersion()` | Remove calls to this method on template responses. See the current response API. | [Template Response Handling](/templates/template-response-handling.md) |

---

## Upgrade Notes

For the full upgrade sequence, see the [3.9.4 to 3.9.5 Migration Guide](/introduction/migration-guide.md).

For template responses, migrate `compress()` to `enableCompression()`, `minify()` to `enableHtmlMinifier()`, and `header()` or `headers()` to `setHeader()` or `setHeaders()`. Replace `content($body, $headers)` with `setContent($body)` and `setHeaders($headers)`. Use `asFailed()` to set the failure state and `isFailed()` to read it. `getResult()` now returns an array, and `clearRedirects()` returns `void`.

For filesystem schedules, move the definitions from `CronTaskConfig` into an `AbstractTaskScheduler` subclass. Replace `cronTime()` with `expression()`, then run `php novakit cron:create --force` once to rebuild the schedule. Rebuilding resets the task execution state. See [Filesystem Task Queue](/background-tasks/filesystem-task-queue.md).

---

## Documentation Updates

The comparisons below describe what changed in the guides.

### Common Helpers

- **Before:** Random generation listed both `int` and `integer` as digit-only modes and described `bytes` as returning the requested byte count.
- **Now:** Use `Random::generate(8, 'integer')` for digits and `Random::bytes(8)` for an exact byte count. See the class guides for barcode prefix limits, UUID timestamp units, and the colon-delimited input format for `Converter::hexToBinary()`. [Random](/utilities/randomizer.md) · [UUID](/utilities/uuid-generator.md) · [Converter](/utilities/converter.md)

---

### Events

- **Before:** The singleton reference described `getInstance()` as returning a new object. The registration reference omitted what happens when a hook is reused.
- **Now:** `getInstance()` returns the shared instance. Registering the same event and hook again replaces its callback. Emitting an unknown event or hook returns `0`. [Events](/utilities/events.md)

---

### FIFO Queue

- **Before:** The guide omitted `Queue::wait()`, described `has()` as reporting removal, and left the index used by `next()` unspecified.
- **Now:** The guide shows how to create a queue with `Queue::wait($jobs)` and start it with `run()`. It describes `has()` as a lookup, specifies that `next()` selects index `1`, and explains what the completion and response callbacks receive. [FIFO Queue](/utilities/fifo-queue.md)

---

### Math Helpers

- **Before:** The arithmetic examples called methods such as `Math::divide()` and `Math::clamp()` without corresponding reference entries.
- **Now:** The reference includes signatures, parameters, and return values for arithmetic, range clamping, greatest common divisor, least common multiple, and prime and parity checks. `Math::divide()` returns `null` for both integer and floating-point zero divisors. [Math Helpers](/utilities/math-operations.md)

---

### MIME Detection

- **Before:** The guide described the default extension as the most common match and said later database loads preserved existing mappings.
- **Now:** `Mime::findExtension()` returns the first database match by default. With `$allExtensions = true`, it returns a list that is empty when there are no matches. Later database mappings replace earlier mappings for the same extension. [MIME Detection](/utilities/mime-detection.md)

---

### Pipe Chaining

- **Before:** The reference said that `LAST_STATE` stopped execution and that stopping always made `getResult()` return `null`.
- **Now:** `LAST_STATE` keeps the current result and lets the next step run. In a synchronous step, `STOP` preserves the previous result. In an error handler, `STOP` clears it to `null`. [Pipe Chains](/utilities/pipe-function-chains.md)

---

### Process Handler

- **Before:** `isRunning()` was described as checking whether the process had finished.
- **Now:** `isRunning()` checks whether the handler has an open execution. The guide shows when to call `wait()` for output collection and when `getInfo()` can return process metadata. [Process Handler](/utilities/process.md)
# Resolve or Reject a Deferred Promise

***

## Overview

Create a pending promise, give it to the code waiting for a result, and settle it when a callback provides a value or reports a failure.

***

## Introduction

Use `Deferred` when one part of your application needs a promise before another part knows the outcome. Return `promise()` to the caller and retain the deferred object in the code that calls `resolve()` or `reject()`. For example, a wrapper around a callback-based API can resolve the promise from its success callback and reject it from its failure callback.

***

## Usage

Attach handlers to the promise, then settle it when the result is available. This example resolves it directly so you can see when the success handler runs.

```php
use Luminova\Promise\Deferred;

$deferred = new Deferred();

$deferred->promise()
    ->then(static function (string $message): void {
        echo $message;
    })
    ->catch(static function (Throwable $error): void {
        echo $error->getMessage();
    });

$deferred->resolve('Operation complete');
// Operation complete
```

On failure, call `$deferred->reject(new RuntimeException('Operation failed'))` instead of resolving it. Settle each deferred promise once.

***

## Class Definition

* Full namespace: `Luminova\Promise\Deferred`
* This class is final.

***

## Methods

### __construct

Create a deferred object with a pending promise. You can also create one with [Promise::deferred()](/promise-object-resolvers/resolving-promise#lmv-docs-deferred).

```php
public function __construct()
```

***

### promise

Retrieve the same underlying promise for the caller to observe. Attach handlers such as `then()`, `catch()`, or `finally()` to this promise.

```php
public function promise(): PromiseInterface
```

**Return:**

`PromiseInterface` - The [promise associated with this deferred object](/interfaces/classes#lmv-docs-promiseinterface).

***

### resolve

Fulfill the pending promise with a result.

```php
public function resolve(mixed $value): void
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$value` | `mixed` | Result passed to the promise’s fulfillment handler. |

***

### reject

Reject the pending promise with a failure reason.

```php
public function reject(mixed $reason): void
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$reason` | `mixed` | Failure reason. Pass an exception to preserve its error details. |
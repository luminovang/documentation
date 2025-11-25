# Data Transformation & Pipe Chain Executions

***

## Overview

Transform a value through a sequence of operations and handle errors.

***

## Introduction

Luminova’s **Pipe Execution Chain** passes the result of each operation to the next. A step can transform the current value or replace it. An error handler can stop the pipeline, retain its last successful result, or supply a value for the next step.

---

### Purpose

The **Pipe Chain** processes an initial value through a series of operations or transformations. Each operation is executed in sequence, and the output of one operation becomes the input to the next. This allows for easy chaining of operations. Additionally, the class provides built-in mechanisms to handle errors and control flow, such as stopping the pipeline or returning to a previous valid state.

---

### Features

- **Chainable Operations:** You can add multiple operations to the pipeline in sequence using the `pipe()` method.
- **Error Handling:** Errors can be captured using the `catch()` method, with the ability to control the pipeline's flow after an error (stop or continue).
- **Fiber mode:** Runs callable steps in Fibers. Each step still depends on the previous result.
- **Graceful Termination:** Provides mechanisms to stop or continue the pipeline based on error conditions or custom logic.
- **Flexible Input:** The pipeline can accept any data type (objects, arrays, primitive types) as the initial value and process them accordingly.

---

While a variable-based approach works for simple use cases, the **Pipeline class** shines in complex, reusable, and error-prone workflows by improving readability, modularity.

### When to Use the Pipe Execution

Use the **Pipeline class** when:
1. **Complex Workflows**: If you have multiple transformations or steps that need clear organization.
2. **Error Handling**: When you want a clean way to handle errors across all steps.
3. **Reusability**: If the same process needs to be applied in multiple places.
4. **Sequential Transformations**: When each step depends on the previous result.
5. **Dynamic Pipelines**: When steps may be conditionally added or configured at runtime.

---

### When Not to Use the Pipeline
1. **Simple Transformations**: For 2-3 straightforward operations, variables are sufficient.
2. **Performance-Critical Code**: While the Pipeline class is efficient, the overhead of function calls and dynamic state management might not be ideal in highly performance-sensitive scenarios.

---

### Usage Examples

#### Basic Pipeline Implementation

This example demonstrates how to start a new pipeline with an initial value and apply a series of transformations.

```php
$result = Pipeline::chain(10)
   ->pipe(fn($x) => $x + 5)  // Add 5
   ->pipe(fn($x) => $x * 2)  // Multiply by 2
   ->getResult();

echo $result;  // Output: 30
```

#### Process an Array

In this example, the pipeline processes an array by applying a series of transformations, such as filtering, mapping, and reducing.

```php
$result = Pipeline::chain([1, 2, 3, 4, 5, 6])
   ->pipe(function(array $arr): array {
      // Filter even numbers
      return array_filter($arr, fn($x) => $x % 2 === 0);
   })
   ->pipe(function(array $arr): array {
      // Multiply each number by 10
      return array_map(fn($x) => $x * 10, $arr);
   })
   ->pipe(function(array $arr): int {
      // Sum all the numbers
      return array_sum($arr);
   })
   ->getResult();

echo $result; // Output: 120 (because (2*10) + (4*10) + (6*10) = 120)
```

---

#### String Manipulation Pipeline

In this example, we manipulate a string by applying multiple transformations, including capitalizing the first letter, appending text, and wrapping the result in HTML tags.

```php
$result = Pipeline::chain('hello')
   ->pipe(fn($x) => ucfirst($x))  // Capitalize first letter
   ->pipe(fn($x) => $x . ' World')  // Append " World"
   ->pipe(fn($x) => '<p>' . trim($x) . '!</p>')  // Trim whitespace and wrap in paragraph tags
   ->getResult();

echo $result;  // Output: <p>Hello World!</p>
```

---

#### Error Handling

This example catches an exception and stops the pipeline.

```php
$result = Pipeline::chain(4)
   ->catch(function(\Throwable $e, int $result): mixed {
      echo "Error occurred: {$e->getMessage()} with last valid value {$result}";
      return Pipeline::STOP;  // Stop the pipeline execution
   })
   ->pipe(function(int $x): int {
      if ($x > 5) {
         return $x + 1;
      }

      throw new \Error("{$x} must be greater than 5");
   })
   ->getResult();

echo $result;
```

---

### Error Handling With Last Valid Result

In this example, the `catch()` method is used to manage exceptions, allowing the pipeline to either continue with the last valid result, continue with new result value or stop execution. You can explicitly return `Pipeline::LAST_STATE` or `$result` to use the last valid result from the pipeline execution.

```php
$result = Pipeline::chain(4)
   ->catch(function(\Throwable $e, int $result): mixed {
      // Return a new value or ``$result`` to allow the pipeline to continue with the value.
      // Or return Pipeline::LAST_STATE to continue with the last valid result
      return Pipeline::LAST_STATE;
   })
   ->pipe(function(int $x): int {
      if ($x > 5) {
         return $x + 1;  // Increment if greater than 5
      }

      throw new \Error("{$x} must be greater than 5");  // Trigger error if less than or equal to 5
   })
   ->pipe(function(int $x): mixed {
      return 10 - $x;  // Subtract from 10
   })
   ->getResult();

echo $result; // 6. The error handler preserves 4, then the next step subtracts it from 10.
```

> **Note:** The second parameter `$result` in the `catch()` callback handler, is the last valid result before an error occurred.

---

#### Stopping Pipeline Execution

This example demonstrates stopping the pipeline execution based on a condition, ensuring that only valid results are processed.

```php
$result = Pipeline::chain(9)
   ->pipe(function(int $x): int {
      return ($x + 1);  // Increment by 1
   })
   ->pipe(function(int $x): string|int {
      if ($x >= 10) {
         return Pipeline::STOP;  // Stop if the value reaches 10
      }

      return $x;
   })
   ->pipe(function(int $x): int {
      return ($x + 1);  // This operation will not be executed due to stopping
   })
   ->getResult();

echo $result; // Output: 10
```

---

#### Lazy Loading

This approach uses a lazy initialization pattern to defer the creation of the Pipeline object until it is actually needed. Combining `LazyObject` with Pipeline can improve performance when the pipeline construction is expensive, or when the pipeline might not always be used.

```php
use Luminova\Utility\Pipeline;
use Luminova\Components\Object\LazyObject;

$pipe = LazyObject::newObject(function(): Pipeline {
   return Pipeline::chain('  hello  ')
      ->pipe(static fn (string $value): string => trim($value))
      ->pipe(static fn (string $value): string => strtoupper($value));
});

// Trigger the lazy initialization, perform pipeline operations and return the result only when needed.
echo $pipe->getResult();
```

#### Use Cases

This approach is particularly useful when:
- **Expensive Operations**: The pipeline involves computationally expensive or resource-intensive steps.
- **Conditional Usage**: The pipeline may not always be required in the execution flow.
- **Dynamic Pipelines**: The pipeline structure or initial value depends on runtime conditions.
- **Deferred Dependencies**: Some dependencies required for constructing the pipeline may not be available at the point of initialization.

Using `LazyObject` to wrap a `Pipeline` is a solid approach when deferred initialization is beneficial. However, if the pipeline is lightweight or always used, this may introduce unnecessary complexity. The decision should be guided by your application's performance and maintainability needs.

---

#### Advantages of Lazy Loading

1. **Lazy Initialization**
   - The `Pipeline` object is created only when it is actually needed. If the pipeline is never used, the resources required to construct it are saved.

2. **Improved Performance**
   - In scenarios where initialization is expensive or dependent on external resources, this approach avoids unnecessary overhead during the early stages of execution.

3. **Clean Separation of Concerns**
   - The construction of the pipeline logic is encapsulated in the callback function. This makes it easier to manage or modify the pipeline logic without affecting other parts of the code.

4. **Reusability**
   - The same initialized pipeline can be reused multiple times without re-creating it, except explicitly called `$pipe->newLazyInstance(...)` to create new childe object of lazy loaded class.

5. **Flexibility**
   - You can replace the pipeline construction logic dynamically at runtime by swapping out the callback function if needed.

---

#### Considerations

1. **Overhead of LazyObject**
   - If the cost of wrapping the `Pipeline` object in a `LazyObject` is higher than the cost of creating the pipeline itself, this might introduce unnecessary complexity.

3. **Readability**
   - While lazy initialization improves performance, it can make the code slightly harder to follow. Developers must be aware that `$pipe` is not the actual `Pipeline` object but a proxy that initializes it lazily.

4. **State Persistence**
   - If `Pipeline` is modified after initialization (e.g., adding more `pipe` calls), you need to ensure that `LazyObject` preserves state correctly or re-initializes the pipeline as expected.

---

## Class Definition

* Full namespace: `Luminova\Utility\Pipeline`
* This class implements [Luminova\Interface\LazyObjectInterface](/interfaces/classes.md#lazyobjectinterface).
* This class is final.

---

## Constants

| Constant   | Type   | Value                      | Description                                                                                   |
|:-----------|:-------|:---------------------------|:----------------------------------------------------------------------------------------------|
| `STOP`     | string | `'__PIPELINE_STOP__'`       | This constant is used to indicate that the pipeline execution should stop immediately.        |
| `LAST_STATE` | string | `'__PIPELINE_LAST_STATE__'` | Preserves the current result and allows subsequent steps to run. |

---

## Methods

### __construct

Initializes the pipeline with an optional initial value.

If `$async` is `true` and the handler is a callable, the handler will execute in a Fiber.
It is invoked in a Fiber (PHP 8.1+). If Fiber is available, otherwise, it will throw an exception.

```php
public function __construct(mixed $initializer = null, bool $async = false)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$initializer` | `mixed` | The initial value to be processed through the pipeline (default: `null`). |
| `$async` | `bool` | Whether to execute the handler asynchronously in a Fiber (default: `false`). |

---

### chain

Creates a new instance of the Pipeline class with the provided initial value.

This method is used to start a new pipeline chain with an initial value. The initial value can be any type of data, including objects, arrays, or primitive values.

```php
public static function chain(mixed $initializer = null, bool $async = false): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$initializer` | `mixed` | The initial value to begin the pipeline with (default: `null`). |
| `$async` | `bool` | Whether to execute the handler asynchronously in a Fiber (default: `false`). |

**Return:**

`self` - Return a new instance of the Pipeline.

---

### pipe

Adds a value or callable to the pipeline.

If the provided value is callable, it will be invoked with the current value, and its result will be stored. Otherwise, the value itself replaces the current value.

```php
public function pipe(mixed $handler): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$handler` | `mixed` | A callable or a static value to process. |

**Return:**

`self` - Returns the current Pipeline instance.

**Throws:**

- [RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If a callable throws an exception during execution.
For asynchronous operations, if `Fiber` is not available.

> **Note:** The pipe method can be chained multiple times for different transformations.
> In Fiber mode, use handlers that return without suspending. Put stop and last-state decisions in synchronous steps or in the registered error handler.

---

### catch

Adds an error handler to handle exceptions during pipeline execution.

- If an exception occurs, the error handler determines the pipeline's behavior:
  - Returning `Pipeline::STOP` stops execution, and `getResult` will return `null`.
  - Returning `Pipeline::LAST_STATE` keeps the last valid result and allows subsequent steps to run.
  - Returning any other value allows the pipeline to continue execution with that value as the new result.
- If no error handler is defined, the exception is rethrown.

```php
public function catch(callable $onError): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$onError` | `callable` | A callable to handle the error. |

**Return:**

`self` - Returns the current Pipeline instance for chaining.

> **Note:** The return value controls what happens next. Return `Pipeline::STOP` to halt, `Pipeline::LAST_STATE` to keep the current result, or another value to replace it. A callback with no explicit return replaces the result with `null`.
>> The `catch` method can only be invoked once and does not support multiple calls or exception type-hinting.
>>
>> The `catch` method should be called before invoking the `pipe` method, for it to be ready to handle exceptions.

---

### getResult

Retrieves the final result after processing through the pipeline.

```php
public function getResult(): mixed
```

**Return:**

`mixed` - The current pipeline result. A synchronous step that returns `Pipeline::STOP` preserves the previous result. An error handler that returns `Pipeline::STOP` clears the result to `null`.
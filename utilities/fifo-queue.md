# FIFO Tasks Queue Execution

***

## Overview

Run tasks in FIFO order and inspect their results.

***

## Introduction

Luminova’s **FIFO Queue** runs tasks in the order they were added. Each item can carry an identifier for lookup. Remove items by queue index or matching string value. The queue operates within the current process.

---

## Usage Examples

### Run queued jobs

Enqueue tasks directly during initialization.

```php
use Luminova\Utility\Queue;

$jobs = [
    // Tasks with custom identifiers
    ['task' => fn($queue): string => "Executed Task 1\n", 'id' => 1001],
    ['task' => fn($queue): string => "Executed Task 2\n", 'id' => 1002],
    ['task' => fn($queue): string => "Executed Task 3\n", 'id' => 1003],
    ['task' => fn($queue): array => ["Executed Array Task 4"], 'id' => 1004],

    // Tasks without an identifiers
    fn($queue): array => ["Executing Array Task 5"],
    static fn (): string => 'Processed item 6',
    'Executed String Task String 7',
    static fn (): array => ['processed' => true],
    function($queue): void {
        echo "Executed Void Return Task\n";
    }
];

$queue = new Queue($jobs);

// Run the queue
$queue->run(function(mixed $result) {
    var_export($result);
});
```

### Pushing Tasks to the Queue

You can dynamically add tasks to the queue after initialization.

```php
// Enqueue a task with an identifier
$queue->push(function() {
    // Task 1: Perform some operation
}, 1001);

// Alternatively, enqueue a simple string task
$queue->push("Task 2");

// Enqueue any callable item, such as a method from a class
$queue->push(static fn (): string => strtoupper('queued'));
```

### Removing Tasks from the Queue
You can remove specific tasks based on different criteria.

```php
// Remove a task by its string value
$queue->remove("Task 2");

// Remove a task by its numeric queue index.
$queue->remove(0);

// Remove a task by its index in the queue
$queue->remove(1);
```

### Running Specific Tasks
You can create a new queue from a job at a specific index.

```php
use Luminova\Utility\Queue;

$queue = new Queue(['First', 'Second', 'Third'], eReporting: Queue::E_SUPPRESS);

// Run the job at index 2 in a separate queue.
$queue->getInstance(2)->run();

// Run the current task
$queue->current()->run();

// Run the next task in the queue
$queue->next()->run();

// Run the last task in the queue
$queue->last()->run();
```

---

## Class Definition

* Full namespace: `Luminova\Utility\Queue`
* This class is final.
* This class implements: `\Countable`

---

## Constants

These constants are used to control how messages from the queue are reported during execution.

| Constant | Type | Value | Description |
|:---------|:-----|:------|:------------|
| `E_LOG`  | int  | 1     | Log errors and execution messages using log level `debug`. |
| `E_OUTPUT`| int  | 2     | Display errors and messages directly to the output. |
| `E_SUPPRESS` | int | 0  | Suppress all error and execution messages. |

---

## Methods

### __construct

Initializes asynchronous queue with optional jobs, output settings, and error reporting mode.

```php
public function __construct(
    array $jobs = [],
    bool $output = false,
    int $eReporting = self::E_OUTPUT
)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$jobs` | `array<int,callable\|string\|array<string,mixed>>` | Tasks or job definitions with an identifier (default: `[]`). |
| `$output` | **bool** | Whether to display the result of executed jobs if they return a string (default: false). |
| `$eReporting` | **int** | Determines how execution messages and errors are handled (default: `Queue::E_OUTPUT`). |

---

### wait

Create a queue from an existing list of jobs. Call `run()` on the returned instance to execute them.

```php
public static function wait(
    array $jobs,
    bool $output = false,
    int $eReporting = self::E_OUTPUT
)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$jobs` | `array<int,callable\|string\|array<string,mixed>>` | Tasks or job definitions with identifiers. |
| `$output` | `bool` | Print string results (default: `false`). |
| `$eReporting` | `int` | Message reporting mode (default: `Queue::E_OUTPUT`). |

**Return:**

`Queue` - A new queue with the supplied jobs.

---

### push

Push a new job queue, either closure, any callable or string to be executed.

```php
public function push(callable|string $item, string|int|null $id = null): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$item` | `callable\|string` | The item to enqueue. |
| `$id` | `string\|int\|null` | Optional job identifier (default: null). |

**Return:**

`void` - This method does not return a value.

---

### run

Run the configured jobs. Each callable receives the queue instance.

If Fibers are supported, it will be used for asynchronous execution.
If Fibers are not available, it attempts process forking (if supported)
or executes jobs directly in a blocking manner.

```php
public function run(?callable $callback = null, int $timeout = 0): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$callback` | `callable\|null` | Optional callback function executed after the queue finishes processing (default: `null`). |
| `$timeout` | `int` | Maximum time to wait for execution in seconds (default: 0 for no timeout). |

**Return:**

`void` - This method does not return a value.

---

### onResponse

Registers a callback to handle the response of each executed task.

This method allows you to specify a callback function that will be called whenever a task completes. The callback receives three parameters:

- **$result**: `mixed` - The result of the most recently completed task.
- **$previous**: `mixed` - Variable containing the cumulative results of all previously completed tasks up to that point.
- **$queue**: `Luminova\Utility\Queue` - The current instance of the queue class, allowing access to its properties and methods.

```php
public function onResponse(callable $callback): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$callback` | `callable` | The callback function to be invoked on task completion. |

**Return:**

`void` - This method does not return a value.

**Examples:**

```php
use Luminova\Utility\Queue;

$queue->onResponse(function (mixed $result, mixed $previous, Queue $queue) {
	echo "Task completed:\n";
    var_dump($result);
    echo "Current cumulative results:\n";
    var_dump($previous);
});
```

> **Note:** The `onResponse` method should be invoked **before** calling the `$queue->run()` method.
> The callback runs before the latest result is added to the aggregate. Use it to report progress or inspect results.

---

### cancel

Manually cancel all running jobs.

```php
public function cancel(): bool
```

**Return:**

`bool` - Return true on success, false on failure or if no active running job to cancel.

---

### getResult

Get executed job result.

```php
public function getResult(): array|string
```

**Return:**

`array<array-key,mixed>|string` - The accumulated array or string result. Call after a run that produces a string or array. Multiple results may combine into an array.

---

### getStartTime

Get execution start time in seconds.

```php
public function getStartTime(): float
```

**Return:**

`float` - Return the start execution time in seconds.

---

### getWaitingTime

Get execution waiting time.

```php
public function getWaitingTime(): float
```

**Return:**

`float` - Return the time waited for jobs to complete in seconds.

---

### isRunning

Check if queue is running any job.

```php
public function isRunning(): bool
```

**Return:**

`bool` - Return true if the queue is running, otherwise false.

---

### isEmpty

Check if the queue is empty.

```php
public function isEmpty(): bool
```

**Return:**

`bool` - Return true if the queue is empty, otherwise false.

---

### has

Check a job is in the queue.

```php
public function has(string|int $id): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | `string\|int` | The job identifier or string value to remove. |

**Return:**

`bool` - True if the identifier or queue index matches a job, otherwise false.

---

### hasQueue

Check if the queue has registered callable jobs.

```php
public function hasQueue(): bool
```

**Return:**

`bool` - Return true if the queue has registered callable jobs.

---

### count

Get the size of jobs in queue.

```php
public function count(): int
```

**Return:**

`int` - Return the size of the queue.

---

### delete

Delete the current task from the queue.

```php
public function delete(): void
```

**Return:**

`void` - This method does not return a value.

---

### remove

Remove an job from the queue.

```php
public function remove(string|int $id): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | `string\|int` | The job identifier or string value to remove. |

**Return:**

`bool` - Return true if the job was removed, false otherwise.

---

### free

Free all resources by clearing the queue.

```php
public function free(): void
```

**Return:**

`void` - This method does not return a value.

---

### reindex

Reindexes the tasks array to remove any gaps in the array keys.

This method is useful after tasks have been removed from the queue, ensuring that the remaining tasks are indexed sequentially.

```php
public function reindex(): bool
```

**Return:**

`bool` - True if the nonempty queue was reindexed, otherwise false.

---

### getInstance

Create a separate queue for the job at an existing index.

```php
public function getInstance(int $index): Queue
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | `int` | An existing index in the queue. |

**Return:**

`Queue` - Return new Queue instance.

---

### current

Get new instance of current (first) job from queue.

```php
public function current(): Queue
```

**Return:**

`Queue` - Return new Queue instance.

---

### next

Create a separate queue for the job at index `1`.

```php
public function next(): Queue
```

**Return:**

`Queue` - Return new Queue instance.

---

### last

Create a separate queue for the job at index `count() - 1`. Reindex sparse queues first.

```php
public function last(): Queue
```

**Return:**

`Queue` - Return new Queue instance.

---

### id

Get the job identifier from returned job queue instance.

```php
public function id(): string|int|null
```

**Return:**

`string|int|null` - Return the current job queue identifier if available.
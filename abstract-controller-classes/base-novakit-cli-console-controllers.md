# Novakit CLI Console Controller

***

## Overview

Create standalone Novakit commands with command metadata, parsed input, and custom help.

***

## Introduction

The **Base Console** is a lightweight CLI helper for building command-line tools in Luminova using **`novakit`** as the PHP executor. It runs independently of the routing system, unlike `Luminova\Base\Cli\AbstractController`.

It offers a fast, direct way to define developer commands. While `Luminova\Base\Cli\AbstractController` relies on the routing layer and executes through `cd /public` and `php index.php`, the **Console** runs commands straight through the `novakit` handler (for example, `php novakit hello`).

> The result is simpler execution with less overhead—exactly what you want for direct CLI tasks like **Cron Jobs**.

---

## Key Features

* **Lightweight and fast:** No routing or HTTP kernel required. Uses [Novakit Command Executor Directly](/cli-tools/novakit-cli-executions.md).
* **No need for `cd /public`:** Runs directly from project root.
* **Straightforward API:** Implements a simple `run()` method to handle execution.
* **Custom command parsing:** Gives you full control over parsing command options.
* **Better performance for pure CLI apps.**
* **Compatible with `BaseCommand` logic but optimized for CLI-only use.**

---

### BaseConsole vs BaseCommand

| Feature                 | `Luminova\Base\Cli\AbstractConsole`              | `Luminova\Base\Cli\AbstractController`                          |
| ----------------------- | -------------------------- | -------------------------------------- |
| CLI execution           | Uses `php novakit`         | Uses `php index.php` or routed command |
| Routing required        | No                       | Yes                                  |
| Public directory access | Not needed               | Required                             |
| Command registration    | Manual via console file | Automatic via attributes               |
| Performance             | Faster                  | Slightly slower (routing overhead)  |
| Usage style             | Direct run method          | Controller-like structure              |

---

## Examples

### Controller

To define a new CLI command, extend the base console class and implement the `run()` method to handle all commands.

```php
// /app/Console/HelloCommand.php

namespace App\Console;

use Luminova\Command\Terminal;
use Luminova\Base\Cli\AbstractConsole;

class HelloCommand extends AbstractConsole
{
   // Command metadata
    protected string $name = 'hello';
    protected string $group = 'Demo';
    protected string $description = 'Greets a user by name.';
    /**
     * @var array<int|string, string>|string
     */
    protected array|string $usages = [
        'php novakit hello --name=Peter',
        'php novakit hello --help'
    ];
    /**
     * @var array<int|string, string>
     */
    protected array $options = [
        '-n, --name' => 'The name of the user to greet.'
    ];

    // Handle command execution
    public function help(array $helps): int
    {
        return STATUS_ERROR;
    }

    public function run(?array $params = null): int
    {
        $name = $this->input->getAnyOption('name', 'n');

        Terminal::writeln("Hello {$name}!");
        
        return STATUS_SUCCESS;
    }
}
```

> **Important:**
> When using **Base Console**, routing is not automatically handled.
> If your application uses one console controller to handle multiple commands, you'll need to manually route and dispatch based on input data.
> * The `run()` method is the entry point for the command logic.

---

### Command Registration

Once your command class is implemented, you need to register it so it can be executed via the `novakit` CLI tool.

The `.novakit-console.php` file located in the `/bin/` directory is used to register all your custom console commands for terminal usage.

> You can register commands using either the `Novakit::command()` method or by returning an associative array of command names mapped to their handler classes.

**Using `Novakit::command()` (Recommended)**

This method allows you to register commands one by one with full support for metadata such as description, options, usages, and examples.

```php
// /bin/.novakit-console.php

use Luminova\Command\Novakit;
use App\Console\HelloCommand;
use App\Console\ExampleCommand;

// Basic command registration
Novakit::command('hello', HelloCommand::class);

// Registering with metadata
Novakit::command('example', ExampleCommand::class, [
    'group' => 'Bar',
    'description' => 'Executes console example command.',
    'usages' => [
        'php novakit example'
    ],
    'options' => [
        '-t, --test' => 'Run the command with test option'
    ],
    'examples' => [
        'php novakit example --test="Test"' => 'Executes example with "Test" as value'
    ]
]);
```

---

**Using an Array (Simplified)**

This method returns a plain associative array where command names are mapped to their class names.

```php
// /bin/.novakit-console.php

return [
   'hello'     => App\Console\HelloCommand::class,
   'example'   => App\Console\ExampleCommand::class
];
```

> This format is **simple** but does **not** support registering metadata like description, options, usages, or examples.
> Metadata will be read from controller class as needed.

***

## Class Definition

* Full namespace: `Luminova\Base\Cli\AbstractConsole`
* This class is abstract.

***

## Properties

### app

Provides access to the core application instance.
It is **lazy-loaded**, meaning it’s only initialized when accessed, helping to reduce memory usage.

```php
protected readonly LazyObjectInterface $app;
```

***

### input

Executed command input object.

```php
protected readonly Luminova\Command\Input $input;
```

See the **[Command Input class](/cli-tools/commands-inputs.md)** documentation for details.

***

### group

Category used to organize the command in Novakit help.

```php
protected string $group = '';
```

***

### aliases

Alternative names for the command.

```php
/**
 * @var string[]
 */
protected array $aliases = [];
```

***

### name

The execution command name for the current controller class. This name is used internally to build information about your command, which can be utilized in displaying command help.

```php
protected string $name = '';
```

***

### usages

A description of your command usages. This can be either a `string` or an `array` of usage examples.

```php
/**
 * @var array<int|string, string>|string
 */
protected array|string $usages = '';
```

***

### options

A more expressive way to describe your command options and their descriptive messages. The array key represents the command option, while the value is a description of the option (e.g., `['-f, --foo' => 'Foo description']`).

```php
/**
 * @var array<string, mixed>
 */
protected array $options = [];
```

***

### Examples Property

Examples of how to use the command. This allows you to provide full examples demonstrating command usage.

```php
/**
 * @var array<string, mixed>
 */
protected array $examples = [];
```

***

### description

A detailed description of your command to help users understand its purpose and functionality.

```php
protected string $description = '';
```

***

### users

Defines a list of allowed system users who can execute the command. If the array is empty, all users are allowed by default.

```php
/**
 * @var array<int, string>
 */
protected array $users = [];
```

**Example:**

Only the following users are permitted to run this command:

```php
/**
 * @var string[]
 */
protected array $users = ['www-data', 'ubuntu', 'admin'];
```

> **Note:** This is useful for restricting sensitive commands to specific system-level users.

---

### authentication

The `authentication` property allows you to configure login protection for CLI commands using either passwords or public/private key authentication.

**Supported Array Keys / Database Column Names:**

- **`auth`** `(string)` – Type of authentication, such as `password` or `key`.
- **`content`** `(string)` – The hashed password (for password login), public key content, or path to a public key file. Leave empty for public access without a password.
- **`updated_at`** `(datetime)` – Records the last time authentication was used or updated.

```php
/**
 * @var array<string, mixed>|null
 */
protected ?array $authentication = null;
```

**Properties**

| Name | Type | Description |
|---|---|---|
| `storage` | `string` | Authentication storage. Examples use `database` or `filesystem`. |
| `tableName` | `string` | Table name when using database storage. |
| `storagePath` | `string` | Path to the PHP file returning users when using filesystem storage. |

---

**Examples**

You can load authentication data from a database or a PHP file:

**From Database:**
```php
[
   'storage' => 'database',
   'tableName' => 'foo_cli_users'
]
```

**From Filesystem (e.g., `auths.php`):**
```php
[
   'storage' => 'filesystem',
   'storagePath' => 'writeable/auth/cli_users.php'
]
```

> **Note:** When using the filesystem, your PHP file must return an array of users.

***

## Methods

### parse

Assign the command input on first use and replace the stored input data on later calls. When input is first assigned, the console registers the option names from `$options`.

```php
public final function parse(Input|array $command): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$command` | `Input&#124;array<string, mixed>` | Parsed command input or its source data. |

**Return:**

`self` - The console instance.

---

### __construct

Initializes the console command controller.

The constructor initializes the terminal, resolves the shared application, and invokes `onCreate()`. Command input is assigned later when Novakit parses the command.

```php
public function __construct()
```

---

### onCreate

An optional method that acts as a post-construction hook.

You can override this method to perform any setup tasks that would normally go in the constructor.
This approach allows you to keep the constructor clean and maintain separation of logic.

```php
protected function onCreate(): void
```

**Usage Example:**

```php
protected function onCreate(): void
{
   Terminal::writeln('Console command initialized.');
}
```

> If `onCreate()` is defined in your command class, it will be called automatically during construction, after the application is available.

---

### help

The `help()` method allows you to override the default help output for a command.

When implemented, this method gives you full control over how help information is displayed for your command.
Return `STATUS_SUCCESS` to confirm that your custom help was displayed successfully, or return `STATUS_ERROR` to fall back to the default help renderer.

---

```php
abstract public function help(array $helps): int
```

**Parameters:**

| Name     | Type                   | Description                                                         |
| -------- | ---------------------- | ------------------------------------------------------------------- |
| `$helps` | **array<string, mixed>** | An associative array containing detailed help data for the command. |

**Return:**

`int` — Return `STATUS_SUCCESS` to confirm custom help was displayed, or `STATUS_ERROR` to fall back to the default implementation.

**Help Array Keys**

Below are the available keys in the `$helps` array:

| Key           | Type     | Description                                    |
| ------------- | -------- | ---------------------------------------------- |
| `class`       | **string** | The fully-qualified class name of the command. |
| `group`       | **string** | The group/category of the command.             |
| `name`        | **string** | The name/identifier of the command.            |
| `description` | **string** | A short description of what the command does.  |
| `usages`      | **string\|array**  | A list of example usage strings.               |
| `options`     | **array**  | Key-value pairs of supported CLI options.      |
| `examples`    | **array**  | Key-value pairs of example input and purpose.  |

**Example:**

To display help from the terminal, use:

```bash
php novakit commandName -help
```

Or short named alias

```bash
php novakit commandName -h
```

***

### run

The `run()` method is the entry point for executing your console command logic.
Every console controller class must implement this method to handle how the command should behave when invoked.

```php
abstract public function run(?array $params = null): int
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$params` | **array<string, mixed>\|null** | The parsed arguments and options passed to the command at runtime. |

**Return:**

`int` -  Return exit code `STATUS_SUCCESS` on success, or `STATUS_ERROR` if the execution fails or aborted.

#### Handling Multiple Commands

To support multiple subcommands within the same controller, use the `getArgument()` method to determine which command was called after the base command name.

For example:
```bash
php novakit my-command foo --flag
php novakit my-command bar --flag
```

You can handle them like this:

```php
public function run(?array $params = null): int
{
   $command = $this->input->getCommand();
   echo $command; // Outputs: my-command

   $called = trim($this->input->getArgument(0) ?? '');
   echo $called; // Outputs: foo or bar

   // Return: true if --flag, -f is used or value if has value
   $flag = $this->input->getAnyOption('flag', 'f');
   if ($flag) {
       Terminal::writeln('Flag is set.');
   }

   return STATUS_SUCCESS;
}
```

> This approach allows you to route different behaviors based on subcommand names.
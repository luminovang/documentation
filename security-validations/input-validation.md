# Rule-Based Input Data Validation

***

## Overview

Field validation in Luminova for request data and arrays, including rule definitions, custom checks, and field-level errors.

***

## Introduction

The **Input Validation** class checks user's supplied request data against defined rules assigned to each field. Define the expected type, format, or range, then validate the input before processing or storing it.

When validation fails, the validator records errors by field. Custom messages allow you to explain what the user needs to correct.

***

## Validation Rules

Luminova provides a comprehensive set of built-in rules such as `required`, `min`, `max`, `email`, `integer`, `alpha`, and `url`.

These rules enforce consistent input validation and help prevent invalid data from entering your application.

For the complete list of rules and their parameters, see:

* [Validation Rule Builder](/security-validations/input-validation-rules.md)
* [Validation String Rules (Legacy)](/security-validations/input-string-validation-rules.md)

***

## Usage

### Defining Validation Rules

Rules are assigned per field using either **string syntax** or **fluent rules (recommended)**.

***

#### String Rules (Legacy)

Use pipe-separated rules. Pass parameters inside parentheses `()`.

```php
$this->input->rules = [
    'username' => 'required|min(3)|max(20)|alphanumeric',
    'email'    => 'required|email',
    'age'      => 'integer(positive)',
];
```

***

#### Fluent Rules (Recommended)

Use the `Rule` class for a structured and IDE-friendly approach.

```php
use Luminova\Security\Rule;

$this->input->rules = [
    'username' => [
        Rule::required(),
        Rule::min(3),
        Rule::max(20),
        Rule::alphanumeric()
    ],
    'email' => [
        Rule::required(),
        Rule::email()
    ],
    'age' => [
        Rule::integer('positive')
    ],
];
```

**Note:**
>
> Rules can also be define using the `setRules()` method.

***

### Adding Individual Field Rules

You can add or update validation rules for a single field at runtime using the `addField()` method.
Custom error messages can be provided per rule.

***

#### String Rules (Legacy)

```php
$this->input->addField(
    'username',
    'required|alphanumeric|max(20)',
    [
        'required'     => 'Username is required.',
        'alphanumeric' => 'Username must contain only letters and numbers.',
        'max'          => 'Username cannot exceed 20 characters.'
    ]
);
```

***

#### Fluent Rules (Recommended)

```php
use Luminova\Security\Rule;

$this->input->addField(
    'username',
    [
        Rule::required(),
        Rule::alphanumeric(),
        Rule::max(20)
    ],
    [
        'required'     => 'Username is required.',
        'alphanumeric' => 'Username must contain only letters and numbers.',
        'max'          => 'Username cannot exceed 20 characters.'
    ]
);
```

> This approach allows you to adjust validation dynamically without redefining the entire rule set,
> while keeping structure clear and maintainable.

***

### Defining Error Messages

You can define custom error messages in two ways:

* **Centralized mapping** using `$messages` or `setMessages()`
* **Inline (fluent rules only)** by passing the error message directly to the rule

***

#### Using the `$messages` Property

```php
$this->input->messages = [
    'username' => [
        'required'     => 'Username is required.',
        'alphanumeric' => 'Username must be alphanumeric.',
        'max'          => 'Username is too long.'
    ],
    'email' => [
        'required' => 'Email is required.',
        'email'    => 'Invalid email format.'
    ],
];
```

***

#### Using the `setMessages()` Method

```php
$this->input->setMessages([
    'username' => [
        'required'     => 'Username is required.',
        'alphanumeric' => 'Username must be alphanumeric.',
        'max'          => 'Username is too long.'
    ],
    'email' => [
        'required' => 'Email is required.',
        'email'    => 'Invalid email format.'
    ],
]);
```

***

### Inline Messages (Fluent Rules)

Fluent rules allow defining error messages directly within each rule.

```php
use Luminova\Security\Rule;

$this->input->rules = [
    'username' => [
        Rule::required('Username is required.'),
        Rule::alphanumeric('Username must be alphanumeric.'),
        Rule::max(20, 'Username cannot exceed 20 characters.')
    ],
    'email' => [
        Rule::required('Email is required.'),
        Rule::email(['example.com'], true, 'Invalid email format.')
    ],
];
```

> This keeps validation and its error message in one place, reducing the need for separate message mapping.

***

### Message Formatting

Custom validation messages support dynamic placeholders for more contextual feedback.

| Placeholder | Description                         |
| ----------- | ----------------------------------- |
| `{field}`   | Field name being validated          |
| `{value}`   | Actual value that failed validation |
| `{rule}`    | Validation rule that was violated   |

These placeholders help generate precise and readable error messages without hardcoding field values.

***

#### Example (Using `$messages` Property)

```php
$this->input->messages = [
    'email' => [
        'required' => 'The {field} field is required.',
        'email'    => 'The value "{value}" is not a valid {rule}.'
    ]
];
```

***

### Custom Validation

You can define custom validation rules using callback functions or callable methods.

**Supported callable formats:**

- Closure:              `fn($value, $field): bool`
- Plain function name:  `'myFunction'`
- Instance method:      `'MyClass@method'`
- Static method string: `'MyClass::method'`
- Static array:         `[MyClass::class, 'method']`

A custom rule must return a boolean value:

* `true` → validation passed
* `false` → validation failed

Each callback receives two arguments:

| Parameter | Type   | Description                           |
| --------- | ------ | ------------------------------------- |
| `$value`  | **mixed**  | The value being validated             |
| `$field`  | **string** | The name of the field being validated |

***

#### Named Function Rule

Define a reusable validation function:

```php
// app/Utils/Global.php

function myCustomRule(mixed $value, string $field): bool
{
    return $value === 'expected_value';
}
```

Use it in string-based rules:

```php
$this->input->rules = [
   'custom_field' => 'required|callback(myCustomRule)',
];
```

***

#### Fluent Callback Rule

You can also define validation logic directly inside the rule set:

```php
use Luminova\Security\Rule;

$this->input->rules = [
    'custom_field' => [
        Rule::required(),
        Rule::callback(function (mixed $value, string $field): bool {
            return $value === 'expected_value';
        })
    ],
];
```

***

### Validating Input

After defining validation rules, call `validate()` to check incoming data.
If validation fails, you can retrieve the first error message or inspect all errors.

```php
// Create a new Validation instance
$input = new Validation();

// Request object
$request = new Request(
   method: 'POST',
   uri: '/',
   body: [
      'username' => 'peter123',
      'email'    => 'peter@example.com',
      'age'      => '25',
      'tags'     => 'php,luminova',
      'role'  => ''
   ]
);

// Validation rules
$rules = [
    'username' => 'username(false)',               // Lowercase username, no reserved words
    'email'    => 'required|email',                // Must be present and valid
    'age'      => 'required|integer(positive)|between(18,60)', // Integer between 18-60
    'tags'     => 'is_list(1)',                     // Comma-separated list, minimum 1 item
    'role'     => 'default(users)'                 // Set default role to user if not specified
];

$input->setRules($rules);
$input->setRequest($request);

if (!$input->validate()) {
    print_r([
        'message' => $input->getErrorMessage(),
        'error'   => $input->getError(),
        'errors'  => $input->getErrors(),
    ]);
}
```

If validation passes, the input is considered safe to process.

***

### Controller Validation (Fluent Rules)

Full example using fluent validation rules with inline structure and custom messages.

```php
// /app/Controllers/Http/SignUpController.php

namespace App\Controllers\Http;

use App\Models\User;
use Luminova\Security\Rule;
use function Luminova\Funcs\response;
use Luminova\Attributes\Route;
use Luminova\Attributes\Prefix;
use App\Errors\Controllers\AppError;
use Luminova\Base\Http\AbstractController;

#[Prefix(pattern: '/api/(:root)', onError: [AppError::class, 'onApiError'])]
class SignUpController extends AbstractController
{
    protected function onCreate(): void
    {
        $this->input->rules = [
            'email' => [
                Rule::required('Email is required.'),
                Rule::email(error: 'Invalid email address.')
            ],
            'phone' => [
                Rule::required('Phone number is required.'),
                Rule::phone(10, 12, 'Invalid phone number.')
            ],
            'name' => [
                Rule::required('Name is required.'),
                Rule::alphabet('Name contains unsupported characters.')
            ],
        ];
    }

    #[Route('/api/signup/', methods: ['POST'])]
    public function signup(User $user): int
    {
        if (!$this->input->validate()) {
            return response()->json([
                'message' => $this->input->getErrorMessage(),
                'error'   => $this->input->getError(),
                'errors'  => $this->input->getErrors(),
            ]);
        }

        $result = $user->createAccount($this->request);

        return response()->json([
            'status' => 'ok',
            'result' => $result,
        ]);
    }
}
```

***

## Class Definition

* Full namespace: `Luminova\Security\Validation`
* This class implements [Luminova\Interface\InputValidationInterface](/interfaces/classes.md#inputvalidationinterface), [Luminova\Interface\LazyObjectInterface](/interfaces/classes.md#lazyobjectinterface)
* This class is final.

***

## Properties

### rules

Validation rules for input fields.

Keys are the field names, and values are the rules applied as:

- `string` - Multiple rules can be combined with pipe `|` separators.
- `array` - Each rule as an array entry using `Luminova\Security\Rule`.

```php
/**
 * @var array<string, string>
 */
public array $rules = [];
```

**Examples:**

```php
$input->rules = [
    'username' => 'required|alphanumeric|max(20)',
    'email'    => 'required|email([example.com], true)',
];
```

Fluent Rules:

```php
use Luminova\Security\Rule;

$input->rules = [
    'username' => [
         Rule::required(),
         Rule::alphanumeric(),
         Rule::max(20)
     ],
    'email' => [
         Rule::required(),
         Rule::email(['example.com'], true),
     ]
];
```

***

### messages

Custom validation error messages.

Keys are field names, and values are arrays mapping rule names to messages.
Placeholders like `{field}`, `{value}`, `{rule}` can be used for dynamic messages.

```php
/**
 * @var array<string, array<string, string>>
 */
public array $messages = [];
```

**Example:**

```php
$input->messages = [
    'username' => [
        'required'    => 'Username is required',
        'alphanumeric'=> 'Username must be alphanumeric',
        'max'         => 'Username cannot exceed 20 characters',
    ],
    'email' => [
        'required' => 'Email is required',
        'email'    => 'Invalid email address',
    ],
];
```

***

## Methods

### validate

Validate input data against defined rules.

Uses rules defined via `$this->rules`, {@see setRules()}, or {@see addField()}.
Input data is resolved from the provided request or from previously set body data.

**Behavior:**

- If no rules are defined, validation passes immediately.
- Rules may be defined as pipe-separated strings or structured arrays.
- Empty rules are skipped. A `nullable` rule skips subsequent rules when the value is empty.
- Validation failures are collected and reset on each call.

```php
public function validate(
    RequestInterface|LazyObjectInterface|null $request = null,
    bool $stopOnFailure = false
): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$request` | `RequestInterface&#124;LazyObjectInterface&#124;null` | Optional request to validate. Defaults to `null`. |
| `$stopOnFailure` | `bool` | Return after the first failure. Defaults to `false`. |

**Return:**

`bool` - Returns true if validation passes (no errors), false otherwise.

**Throws:**

[Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If:
- A LazyObject does not resolve to a RequestInterface
- No request is provided and no input body has been set

**Examples:**

```php
$request = new Luminova\Http\Request();

$isValid = $input->validate($request);
```

In HTTP Controllers.

```php
// /app/Controller/Http/*

$isValid = $this->input->validate($this->request);
```

Validate From Input Array:

```php
// /app/Controller/Http/*

$body = ['email' => 'peter@example.com'];

$this->input->setRules(['email' => 'required|email']);
$this->input->setBody($body);

$isValid = $this->input->validate();
```

***

### isPassed

Determine if validation passed.

```php
public function isPassed(): bool
```

**Return:**

`bool` - Returns true if no validation errors exist, false otherwise.

***

### isUsername

Validate a username against format, length, and reserved constraints.

This method performs a strict validation check to ensure a username follows
acceptable system rules. It returns early on the first failure encountered.

**Validation behavior:**

- Enforces length between 3 and 64 characters (UTF-8 safe).
- Allows ASCII letters and digits by default, with underscores, hyphens, and dots. Set `allowUnicode: true` to accept Unicode letters and numbers.
- Rejects any whitespace characters.
- Controls uppercase usage:
  - If $allowUppercase is false, any uppercase letter will fail validation.
  - If $allowUppercase is true, usernames cannot be entirely uppercase.
- Prevents use of reserved usernames (case-insensitive match).
- Applies pattern-based restrictions:
  - Cannot be all numbers.
  - Cannot start or end with dot (.) or hyphen (-).
  - Cannot contain consecutive dots (..), hyphens (--), or underscores (__).

```php
public static function isUsername(
    string $username,
    bool $allowUppercase = true,
    bool $allowUnicode = false,
    array $reservedUsernames = []
): array
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$username` | **string** | The input username to validate. |
| `$allowUppercase` | **bool** | Whether to allow uppercase characters (default: true). |
| `$allowUnicode` | `bool` | Allow Unicode letters and numbers. Defaults to `false`. |
| `$reservedUsernames` | **array<int, string>** | List of reserved usernames (case-insensitive). |

**Return:**

`array{0: bool, 1: string|null}` - Returns validation result containing:
   - (bool) Whether the username is valid
   - (string|null) Error message if invalid

**Example:**
```php
[$valid, $error] = Validation::isUsername('admin', reservedUsernames: ['admin']);

if(!$valid){
   echo $error;
}
```

***

### setBody

Set the input body to validate from array.

When the body is passed by reference, any fields modified by `default` or `fallback` rules
are written back to the original array.

```php
public function setBody(array &$body): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$body` | **array<string, mixed>** | The input data to validate passed by reference. |

**Return:**

`self` - Return instance of validation object.

**Example:**

Normal usage.

```php
$body = [
    'name' => 'Peter',
    'email' => 'peter@example.com'
];

$isValid = $input->setBody($body)->validate();
```

Optional: pass by reference to allow body mutation

```php
$input->setRules([
     'name' => [Rule::default('John')],
]);

$body = [
    'name' => '',
    'email' => 'peter@example.com'
];

$input->setBody($body);

$isValid = $input->validate();

echo $body['name']; // John
```

***

### setRequest

Set the HTTP request instance used for validation.

This allows the validator to resolve input data from a request object
without passing it into {@see validate()} each time.

If a request is already set, it will be replaced.

```php
public function setRequest(RequestInterface|LazyObjectInterface $request): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$body` | **RequestInterface\|LazyObjectInterface** | The HTTP request instance. |

**Return:**

`self` - Return instance of validation object.

**Throws:**

[Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If a LazyObject cannot be resolved into a RequestInterface.

**Example:**

Normal usage.

```php
use Luminova\Http\Request;

$request = new Request();

$isValid = $input->setRequest($request)->validate();
```

Optional: pass by reference to allow body mutation

```php
$input->setRules([
     'name' => [Rule::default('John')],
]);

$isValid = $input->validate();

echo $request->post('name'); // John
```

***

### setRules

Set validation rules for input fields.

Each key represents a field name, and the value defines its validation rules.
Rules can be provided as:
- A pipe-separated string (e.g. "required|email")
- An array of rule definitions

Rule definitions may be:
- A string rule (e.g. "required", "min(3)")
- An array returned by {@see Rule} static methods

Both formats can be mixed across fields.

```php
public function setRules(array $rules): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rules` | **array<int, string\|array>** | Validation rules mapped by field name. |

**Return:**

`self` - Return instance of the Validation class.

```php
$input->setRules([
    'email' => 'required|email',
    'name'  => 'required',
]);
```
Fluent rule builder.

```php
use Luminova\Security\Rule;

$input->setRules([
   'email' => [
        Rule::required(),
        Rule::email(),
   ],
   'name' => [
        Rule::required(),
   ],
]);
```

***

### setMessages

Set custom validation error messages.

Messages are defined per field and per rule. When validation fails,
the message for the matching field/rule pair is used. If no custom
message is defined, a default message is returned.

**Supported placeholders:**
- `{field}` → Field name
- `{rule}`  → Rule name
- `{value}` → Field value at time of validation

```php
public function setMessages(array $messages): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$messages` | **array<string, array<string, string>>** | Custom messages mapped by field and rule.. |

**Return:**

`self` - Return instance of the Validation class.

**Example:**

```php
$input->setMessages([
   'email' => [
      'required' => 'Email is required.',
      'email'    => 'Invalid email address: {value}',
   ],
   'name' => [
      'required' => 'Name is required.',
   ],
]);
```

***

### addField

Add a field with its validation rules and optional custom messages.

Use this convenience method to apply `setRules()` and `setMessages()` to a single field.

Rules can be provided as:
- A pipe-separated string (e.g. "required|string|email")
- An array of rule definitions

Messages are defined per rule using the rule name as the key or using fluent rule builder.
If a message is not provided, the default message for the rule is used.

```php
public function addField(string $field, array|string $rules, array $messages = []): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$field` | **string** | The form input field name (e.g, `name`, `email`). |
| `$rules` | `array<int, string&#124;array>&#124;string` | The field validation rules (e.g, `required|string|email`). |
| `$messages` | **array<string, string>** | Optional custom messages per rule. |

**Return:**

`self` - Return instance of the Validation class.

**Example:**

```php
use Luminova\Security\Rule;

$input->addField(
    'email',
    [Rule::required(), Rule::email()],
    [
        'required' => 'Email is required.',
        'email'    => 'Invalid email address.',
    ]
);
```

***

### getErrors

Get all validation error messages.

```php
public function getErrors(): array
```

**Return:**

`array<string, array<int, array{message:string, rule:string, field:string}>>` - Return array of errors grouped by field name. Returns an empty array if none exist.

***

### getError

Get a validation error message.

Retrieves an error message by field name or by index. If no field is specified,
the first field with an error is used. If the field has multiple errors, the
message is selected by its index.

```php
public function getError(string|int $field = 0, int $error = 0): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$field` | **string\|int** | Field name or field index (default: `0` first field with error). |
| `$error` | **int** | Error index within the field (default: `0` first error). |

**Return:**

`string` - Return the error message, or an empty string if not found.

**Examples:**

Get first error (default)

```php
$input->getError();
```

Get first error for a specific field
```php
$input->getError('email');
```

Get second error for a field
```php
$input->getError('email', 1);
```

***

### getErrorMessage

Get the first validation error message for a field.

If an integer is provided, the field is resolved by its position in the
error list. If a string is provided, it is treated as the field name.

```php
public function getErrorMessage(string|int $field = 0): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$field` | **string\|int** | Field name or index (default: `0` first field with error). |

**Return:**

`string` - Return an error message, or an empty string if not found.

***

### getField

Get the name of a field with a validation error.

If an integer is provided, the field is resolved by its position in the
error list. If a string is provided, it is treated as the field name.

```php
public function getField(string|int $field = 0): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$field` | **string\|int** | Field name or index (default: `0` first field with error). |

**Return:**

`string` - Return the field name that has a validation error, or an empty string if not found.

***

### getFields

Get validation errors for a field by name or index.

If an integer is provided, the field is resolved by its position in the
error list. If a string is provided, it is treated as the field name.

Once retrieved, the field’s errors are removed from the internal failure list.

- If `$field` is an integer, the corresponding field name is resolved by position.
- If `$field` is a string, the method fetches the error data for that field.

```php
public function getFields(string|int $field = 0): array
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$field` | **string\|int** | Field name or index (default: `0` first field with errors). |

**Return:**

`array<int,array{message:string,rule:string,field:string}>` - Returns an array list of error entries for the field.

**Example:**

Get first field errors:

```php
$errors = $input->getFields();
```

Get errors by field name:

```php
$errors = $input->getFields('email');
```

> **Note:**
>
>  Once retrieved, the field's error data is removed from `$this->failures`.
***

### clearErrors

Remove all recorded validation failures.

```php
public function clearErrors(): void
```

***

### removeError

Remove the recorded failures for a field.

```php
public function removeError(string|int $field): bool
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$field` | `string&#124;int` | Field name or zero-based position in the error collection. |

**Return:**

`bool` - True if removed or if there are no failures. False if the specified field cannot be resolved.

***

### toArguments

Parse comma-separated rule arguments, preserving nested arrays and objects.

```php
public static function toArguments(array|string|null $value, ?array $default = null): array
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$value` | `array<array-key,mixed>&#124;string&#124;null` | Existing array or arguments to parse. |
| `$default` | `array<array-key,mixed>&#124;null` | Fallback when the input is empty. |

**Return:**

`array<array-key,mixed>` - Parsed arguments, supplied array, or fallback.
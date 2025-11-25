# Class-Based Input Validation Rules

***

## Overview

Fluent validation rules in Luminova for field types, ranges, formats, and custom checks, with arguments and error messages.

***

## Introduction

The **Input Validation Rules** allows you to define a structured validation rules when validating user's input using the [Input Validator](/security-validations/input-validation.md). Each definition contains a rule name, optional arguments, and an error message. The validator applies these definitions to the fields they are assigned to.

Typed arguments and editor autocomplete make the definition useful when rules take several options. The validator also accepts [String-based Validation Rules](/security-validations/input-string-validation-rules.md).

***

## Rule Structure

Each `Rule` method returns a structured array:

| Index | Type       | Description              |
| ----- | ---------- | ------------------------ |
| `0`   | **string** | Rule name                |
| `1`   | **array\|null** | Rule arguments (if any) |
| `2`   | **string** | Validation error message |

**Example:**

```php
Rule::minLength(5, 'Minimum 5 characters required.');
```

Resolves internally to:

```php
['minlength', [5], 'Minimum 5 characters required.'];
```

***

## Usages

### Defining Rules

Rules are assigned per field using an array:

```php
$validation->rules = [
    'username' => [
        Rule::required('Username is required.'),
        Rule::minLength(3, 'Must be at least 3 characters.'),
    ],
];
```

Each field can contain multiple rules, executed in order.

***

### Applying Rules

You can define validation rules directly within your controller or service class:

```php
$this->input->setRules([
    'email' => [
        Rule::required(),
        Rule::email(),
    ],

    'username' => [
        Rule::required(),
        Rule::alphanumeric(),
        Rule::minLength(3),
        Rule::maxLength(20),
    ],

    'age' => [
        Rule::required(),
        Rule::between(18, 50),
    ],
]);
```

***

### Passing Arguments

Some rules accept parameters to refine validation behavior.

**Examples:**

Ensures the value contains at least **6 characters**.

```php
Rule::minLength(6);
```

**With comparison:**

Ensures the field value is not equal to another field.

```php
Rule::notEqual('password');
```

***

## Custom Messages

Each rule can define its own error message:

```php
Rule::required('Email is required.');
```

If no message is provided, the validator will fallback to a default message (depending on rule-type).

***

## Class Definition

* Full namespace: `Luminova\Security\Rule`
* This class is final.

***

## Methods

### for

Build a validation rule definition.

```php
public static function for(string $rule, ?array $argument = null, ?string $error = null): array
```

This method creates a structured rule array used by the validation engine.
It supports passing optional arguments and a custom error message.

If no error message is provided, a default message is generated using:
`The {field} is invalid ({rule}).`

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rule` | **string** | Rule name (e.g. `required`, `minlength`, `not_equal`). |
| `$argument` | `array<array-key, mixed>&#124;null` | Optional rule arguments (e.g. `[5]`, `['a','b']`). |
| `$error` | **string&#124;null** | Custom validation error message. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

**Throws:**
- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) - If invalid rule name.

***

### isRule

Check if a validation rule exists.

```php
public static function isRule(string $name): bool
```

This method does not perform validation. It only verifies whether
the given rule name is supported by the validator.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | The rule name to validate. |

**Return:**

`bool` - Return true if rule exists, false otherwise.

***

### required

Require that the field is not empty or null.

```php
public static function required(?string $error = null): array
```

Rule name: `required`

Fails when the value is an empty string, `null`, or otherwise
considered empty by the validator's internal `isEmpty` check.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### nullable

Indicate that the field can be empty or null.

```php
public static function nullable(): array
```

Rule name: `nullable`

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### isString

Require that the value is a PHP string.

```php
public static function isString(?string $error = null): array
```

Rule name: `string`

Fails when `is_string($value)` returns `false`.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### numeric

Require that the value is numeric.

```php
public static function numeric(?string $error = null): array
```

Rule name: `numeric`

Delegates to PHP's `is_numeric()`, so integer strings and
float strings both pass.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### boolean

Require that the value is a valid boolean representation.

```php
public static function boolean(?array $booleans = null, ?string $error = null): array
```

Rule name: `boolean`

Accepts `true`, `false`, `1`, `0`, `"true"`, `"false"`, `"yes"`,
`"no"`, etc., as determined by the validator.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$booleans` | `array<int,mixed>&#124;null` | Optional list of accepted boolean representations. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### integer

Require that the value is an integer.

```php
public static function integer(?string $type = 'unsigned', ?string $error = null): array
```

Rule name: `integer`

An optional type qualifier constrains the integer further:
- `positive` — value must be greater than zero.
- `negative` — value must be less than zero.
- `unsigned` — value must be greater or equals to zero.
- `null`     — any valid integer.

Values containing a decimal point (`.`) are always rejected.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **string&#124;null** | Optional sub-type: `'positive'`, `'negative'`, `unsigned`, or `null` for any. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### digit

Require that the value consists of decimal digits only.

```php
public static function digit(?string $error = null): array
```

Rule name: `digit`

Delegates to `ctype_digit()`. Floats, negative numbers, and
leading/trailing spaces will fail.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### isFloat

Require that the value is a floating-point number.

```php
public static function isFloat(?string $type = 'unsigned', ?string $error = null): array
```

Rule name: `float`

An optional type qualifier constrains the float:
- `positive` — value must be greater than zero.
- `negative` — value must be less than zero.
- `unsigned` — value must be greater or equals to zero.
- `any`      — any float (default).

Values containing scientific notation (e.g. `1e5`) are rejected.
Integer values without a decimal point are also rejected.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **string&#124;null** | Optional sub-type: `positive`, `negative`, `unsigned`, or `null` for any. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### decimal

Require that the value is a decimal number (must contain a decimal point).

```php
public static function decimal(?string $type = 'unsigned', ?string $error = null): array
```

Rule name: `decimal`

Behaves like `self::float()` but additionally requires the value
to contain a `.` character, ruling out plain integers.

An optional type qualifier constrains the result:
- `positive` — value must be greater than zero.
- `negative` — value must be less than zero.
- `unsigned` — value must be greater or equals to zero.
- `null`     — any decimal (default).

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **string&#124;null** | Optional sub-type: `positive`, `negative`, `unsigned`, or `null` for any. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### alphanumeric

Require that the value is alphanumeric.

```php
public static function alphanumeric(?string $error = null): array
```

Rule name: `alphanumeric`

Delegates to `ctype_alnum()`. The value must be a non-empty string
containing only ASCII letters (`A-Z`, `a-z`) and digits (`0-9`).

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### alphabet

Require that the value contains alphabetic characters only.

```php
public static function alphabet(?string $error = null): array
```

Rule name: `alphabet`

Delegates to `ctype_alpha()`. Digits, spaces, and special characters
will cause validation to fail.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### email

Require that the value is a valid e-mail address.

```php
public static function email(
    array $rejectDomains = [],
    bool $allowIdn = false,
    ?string $error = null
): array
```

Rule name: `email`

Optionally reject specific domains and/or allow internationalized
domain names (IDN).

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rejectDomains` | `array<array-key, mixed>` | List of domain strings to reject (e.g. `['example.com']`). |
| `$allowIdn` | **bool** | Whether to accept IDN e-mail addresses (default `false`). |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### url

Require that the value is a valid URL.

```php
public static function url(bool $allowIdn = false, bool $httpOnly = true, ?string $error = null): array
```

Rule name: `url`

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$allowIdn` | **bool** | Whether to allow internationalized domain names. |
| `$httpOnly` | **bool** | Restrict to http/https schemes only. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### json

Require that the value is a valid JSON string.

```php
public static function json(?string $error = null): array
```

Rule name: `json`

Delegates to PHP's `json_validate()`. The value must be a string.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### isArray

Require that the value is an array or a JSON-encoded array string.

```php
public static function isArray(?string $error = null): array
```

Rule name: `array`

Passes when `is_array($value)` is `true`, or when the value is a
string that decodes to an array via `json_decode()`.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### binary

Require that the value is a valid binary representation.

```php
public static function binary(
    bool $strict = true,
    bool $allowPrintable = false,
    ?string $error = null
): array
```

Rule name: `binary`

Behavior is controlled by the two flags, matching the validator's

- `$strict = true`  (default) — only characters `0` and `1` are accepted.
- `$strict = false`           — PHP-style binary literals (e.g. `0b1010`) are also accepted.
- `$allowPrintable = true`    — when non-strict, printable ASCII strings are accepted as a fallback.
- `$allowPrintable = false`   — printable ASCII fallback is disabled (default).

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$strict` | **bool** | Whether to enforce strict binary-digit-only validation (default `true`). |
| `$allowPrintable` | **bool** | Whether to accept printable ASCII as a fallback when non-strict (default `false`). |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### hexadecimal

Require that the value is a valid hexadecimal string.

```php
public static function hexadecimal(?string $error = null): array
```

Rule name: `hexadecimal`

Delegates to `ctype_xdigit()`. The value must not be an array.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### min

Require that the value is greater than or equal to a minimum.

```php
public static function min(float|int $value, ?string $error = null): array
```

Rule name: `min`

Universal rule — type is auto-detected:
- Numeric: the numeric value is compared.
- String:  the character length is compared.
- Array:   the element count is compared.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **float&#124;int** | The minimum allowed value, length, or count. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### max

Require that the value is less than or equal to a maximum.

```php
public static function max(float|int $value, ?string $error = null): array
```

Rule name: `max`

Universal rule — type is auto-detected:
- Numeric: the numeric value is compared.
- String:  the character length is compared.
- Array:   the element count is compared.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **float&#124;int** | The maximum allowed value, length, or count. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### fixed

Require that the value is exactly equal to the given number.

```php
public static function fixed(float|int $value, ?string $error = null): array
```

Rule name: `fixed`

Universal rule — type is auto-detected:
- Numeric: the numeric value is compared.
- String:  the character length is compared.
- Array:   the element count is compared.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **float&#124;int** | The exact value, length, or count the field must equal. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### between

Require that the value falls within a range (inclusive).

```php
public static function between(float|int $min = 1, float|int $max = 100, ?string $error = null): array
```

Rule name: `between`

Works with both numbers and strings:
- Numeric values: the number is compared directly.
- Strings: the character length is compared.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$min` | **float&#124;int** | The minimum value or character length (default `1`). |
| `$max` | **float&#124;int** | The maximum value or character length (default `100`). |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### length

Require that the string length is exactly `$length` characters.

```php
public static function length(int $length, ?string $error = null): array
```

Rule name: `length`

Type-specific: only applied to string values.
Maps to the `'fixed'` comparator internally.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$length` | **int** | The required exact character length. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### minLength

Require that the string length is at least `$length` characters.

```php
public static function minLength(int $length, ?string $error = null): array
```

Rule name: `minlength`

Type-specific: only applied to string values.
Maps to the `'min'` comparator internally.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$length` | **int** | The minimum character length. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### maxLength

Require that the string length does not exceed `$length` characters.

```php
public static function maxLength(int $length, ?string $error = null): array
```

Rule name: `maxlength`

Type-specific: only applied to string values.
Maps to the `'max'` comparator internally.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$length` | **int** | The maximum character length. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### limit

Require that the numeric value equals exactly `$value`.

```php
public static function limit(float|int $value, ?string $error = null): array
```

Rule name: `limit`

Type-specific: only applied to numeric values.

Similar to `fixed()` but operates in the `limit` context
used by the validator for numeric fields.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **float&#124;int** | The required exact numeric value. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### minLimit

Require that the numeric value is at least `$value`.

```php
public static function minLimit(float|int $value, ?string $error = null): array
```

Rule name: `minlimit`

Type-specific: only applied to numeric values.
Maps to the `min()` comparator internally.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **float&#124;int** | The minimum numeric value. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### maxLimit

Require that the numeric value does not exceed `$value`.

```php
public static function maxLimit(float|int $value, ?string $error = null): array
```

Rule name: `maxlimit`

Type-specific: only applied to numeric values.
Maps to the `max()` comparator internally.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **float&#124;int** | The maximum numeric value. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### size

Require that the array contains exactly `$count` elements.

```php
public static function size(int $count, ?string $error = null): array
```

Rule name: `size`

Type-specific: only applied to array values.
Maps to the `fixed()` comparator internally.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$count` | **int** | The required exact element count. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### minSize

Require that the array contains at least `$count` elements.

```php
public static function minSize(int $count, ?string $error = null): array
```

Rule name: `minsize`

Type-specific: only applied to array values.
Maps to the `'min'` comparator internally.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$count` | **int** | The minimum element count. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### maxSize

Require that the array does not exceed `$count` elements.

```php
public static function maxSize(int $count, ?string $error = null): array
```

Rule name: `maxsize`

Type-specific: only applied to array values.
Maps to the `'max'` comparator internally.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$count` | **int** | The maximum element count. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### latitude

Require that the value is a valid geographic latitude coordinate.

```php
public static function latitude(bool $strict = false, int $precision = 6, ?string $error = null): array
```

Rule name: `latitude`

Accepts values in the range −90 to +90.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$strict` | **bool** | Whether to enable strict format checking (default `false`). |
| `$precision` | **int** | Maximum number of decimal digits to allow (default `6`). |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### lat

Short alias for `latitude()`.

```php
public static function lat(bool $strict = false, int $precision = 6, ?string $error = null): array
```

Rule name: `lat`

Useful for shorter rule expressions while retaining the same behavior.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$strict` | **bool** | Whether to enable strict format checking (default `false`). |
| `$precision` | **int** | Maximum number of decimal digits to allow (default `6`). |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### longitude

Require that the value is a valid geographic longitude coordinate.

```php
public static function longitude(bool $strict = false, int $precision = 6, ?string $error = null): array
```

Rule name: `longitude`

Accepts values in the range −180 to +180. Delegates to `Math::isLng()`.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$strict` | **bool** | Whether to enable strict format checking (default `false`). |
| `$precision` | **int** | Maximum number of decimal digits to allow (default `6`). |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### lng

Alias for `longitude()`.

```php
public static function lng(bool $strict = false, int $precision = 6, ?string $error = null): array
```

Rule name: `lng`

Useful for shorter rule expressions while retaining the same behavior.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$strict` | **bool** | Whether to enable strict format checking. |
| `$precision` | **int** | Maximum number of decimal digits to allow. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### latLng

Require that the value is a valid `latitude,longitude` coordinate pair.

```php
public static function latLng(bool $strict = false, int $precision = 6, ?string $error = null): array
```

Rule name: `latlng`

The field value must be a comma-separated string (e.g. `"51.5074,-0.1278"`).
The lat and lng parts are split from the value, `$strict` and `$precision`
are applied to validation.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$strict` | **bool** | Whether to enable strict format checking (default `false`). |
| `$precision` | **int** | Maximum number of decimal digits to allow (default `6`). |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### ip

Require that the value is a valid IP address.

```php
public static function ip(int $version = 0, ?string $error = null): array
```

Rule name: `ip`

Pass `4` for IPv4-only, `6` for IPv6-only,
or `0` to accept any version. When no argument is given the validator
defaults to `0` (any version).

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$version` | **int** | IP version to validate: `4`, `6`, or `0` for any (default `0`). |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### uuid

Require that the value is a valid UUID string.

```php
public static function uuid(int $version = 4, ?string $error = null): array
```

Rule name: `uuid`

Validates the string format against the specified UUID version.
When no argument is given the validator defaults to version `4`.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$version` | **int** | UUID version to validate (default `4`). |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### phone

Require that the value is a valid phone number.

```php
public static function phone(int $min = 10, int $max = 15, ?string $error = null): array
```

Rule name: `phone`

The digit count of the number (after stripping formatting characters) must fall between `$min`
and `$max` inclusive.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$min` | **int** | Minimum digit count (default `10`). |
| `$max` | **int** | Maximum digit count (default `15`). |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### path

Require that the value is a valid file-system path.

```php
public static function path(?string $access = null, ?string $error = null): array
```

Rule name: `path`

The optional `$access` argument controls what "valid" means:
- `null`     — the value must match a well-formed absolute path pattern (default).
- `readable` — the path must exist and be readable (`is_readable()`).
- `writable` — the path must exist and be writable (`is_writable()`).

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$access` | **string&#124;null** | Access mode:  `readable`,  or `writable`. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### scheme

Require that the value is a string with a valid URI scheme.

```php
public static function scheme(?string $protocol = null, ?string $error = null): array
```

Rule name: `scheme`

When `$protocol` is empty (default) any syntactically valid scheme is
accepted (e.g. `http://`, `ftp://`, `mailto:`).
When `$protocol` is provided (e.g. `'https'`) the value must begin
with exactly that scheme followed by `:`.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$protocol` | **string** | Expected scheme without `://` (e.g. `'https'`), or `null` for any. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### equals

Require that the value equals the value of another field in the same request body.

```php
public static function equals(string $field, ?string $error = null): array
```

Rule name: `equals`

Useful for "confirm password" style checks where two fields must match.
Comparison is strict (`===`) after both values are normalized through `toValue()`.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$field` | **string** | The name of the other field to compare against. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### notEqual

Require that the value does not equal the value of another field in the same request body.

```php
public static function notEqual(string $field, ?string $error = null): array
```

Rule name: `not_equal`

Comparison is strict (`!==`) after both values are normalized.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$field` | **string** | The name of the other field to compare against. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### isValue

Require that the value is exactly a specified literal value.

```php
public static function isValue(mixed $value, ?string $error = null): array
```

Rule name: `is_value`

Unlike `equals()`, which compares against another field's
runtime value, this compares the field against a hard-coded literal
that is embedded directly in the rule expression.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **mixed** | The exact literal value the field must equal. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### regex

Build the `regex` rule. The validator currently treats the supplied expression as literal text.

```php
public static function regex(string $pattern, ?string $error = null): array
```

Rule name: `regex`

Supply the literal text to search for.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pattern` | **string** | Text to look for in the field. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### inArray

Require that the value is present in a given list.

```php
public static function inArray(array $values, bool $strict = false, ?string $error = null): array
```

Rule name: `in_array`

When `$strict` is `false` (default) the comparison is type-coercing (`==`).
When `$strict` is `true` strict type-safe comparison (`===`) is used.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$values` | `array<array-key, mixed>` | The list of accepted values. |
| `$strict` | **bool** | Whether to use strict (`===`) comparison (default `false`). |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### isList

Require that the value is a comma-separated list with a minimum number of items.

```php
public static function isList(int $min = 1, ?string $error = null): array
```

Rule name: `is_list`

The value must be a string. Items are split by `,`, trimmed, and empty
segments are discarded before the count is compared against `$min`.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$min` | **int** | Minimum number of non-empty list segments required (default `1`). |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### keyExists

Require that at least one of the given keys exists in the array value.

```php
public static function keyExists(array $keys, ?string $error = null): array
```

Rule name: `key_exists`

Passes when the intersection of `$keys` and the field value's array keys
is non-empty. Fails if the field value is not an array, or if none of
the specified keys are present.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$keys` | `array<array-key, mixed>` | List of keys of which at least one must be present. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### keysExists

Require that all specified keys exist in the array value.

```php
public static function keysExists(array $keys, bool $strict = false, ?string $error = null): array
```

Rule name: `keys_exists`

When `$strict` is `false` (default) only a subset check is performed,
extra keys in the value are allowed.
When `$strict` is `true` the value must contain *exactly* `$keys` and
no additional keys (bidirectional diff check).

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$keys` | `array<array-key, mixed>` | The list of keys that must all be present. |
| `$strict` | **bool** | When `true`, no keys outside of `$keys` may exist (default `false`). |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### username

Require that the value is a valid username.

```php
public static function username(
    bool $allowUppercase = true,
    bool $allowUnicode = false,
    array $reservedUsernames = [],
    ?string $error = null
): array
```

Rule name: `username`

Validates:
- Length: 3–64 UTF-8 characters.
- Allowed characters: letters, numbers, `_`, `-`, `.` (`[\p{L}\p{N}_.-]`).
- No whitespace.
- No all-uppercase (even when `$allowUppercase` is `true`).
- No all-numbers string.
- No leading/trailing hyphens or dots.
- No consecutive hyphens (`--`), underscores (`__`), or dots (`..`).

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$allowUppercase` | **bool** | Whether uppercase letters are permitted (default `true`).<br />When `true`, all-uppercase strings are still rejected.<br />When `false`, any uppercase letter causes failure. |
| `$allowUnicode` | `bool` | Allow Unicode letters and numbers. Defaults to `false`. |
| `$reservedUsernames` | `array<array-key, mixed>` | List of reserved names that must not be used (case-insensitive). |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### callback

Validate the field value with a custom callable.

```php
public static function callback(callable|array|string $fn, ?string $error = null): array
```

Rule name: `callback`

The callable receives `($fieldValue, $fieldName)` and must return
a truthy value to indicate success or a falsy value for failure.

Supported callable formats:
- Closure:              `fn($value, $field): bool`
- Plain function name:  `'myFunction'`
- Instance method:      `'MyClass@method'`
- Static method string: `'MyClass::method'`
- Static array:         `[MyClass::class, 'method']`

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$fn` | `callable&#124;array<array-key, mixed>&#124;string` | The custom validation callback. |
| `$error` | **string&#124;null** | Optional error message if validation failed. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### default

Assign a default value to the field when it is empty or missing.

```php
public static function default(mixed $value): array
```

Rule name: `default`

When the field value is empty the validator replaces it with `$value`
in the validated body and on the request object (when available).
No validation error is recorded for this rule.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **mixed** | The default value to assign to the field. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.

***

### fallback

Alias for `default()`.

```php
public static function fallback(mixed $value): array
```

Rule name: `fallback`

Identical behavior, handled by the same `case 'fallback':` branch
in the validator. Use whichever name reads more naturally in context.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **mixed** | The fallback value to assign when the field is empty. |

**Return:**

`array{0: string, 1: ?array, 2: string}` - Return an array that resolve to rule.
***

### nullbyte

Reject null bytes by default. Set `allow` to require one instead.

```php
public static function nullbyte(bool $allow = false, ?string $error = null): array
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$allow` | `bool` | Whether a null byte must be present. |
| `$error` | `?string` | Optional custom message. |

**Return:**

`array{0:string,1:array,2:string}` - The rule name, arguments, and error message.

***

### luhn

Check that a number passes the Luhn checksum.

```php
public static function luhn(?string $error = null): array
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$error` | `?string` | Optional custom message. |

**Return:**

`array{0:string,1:array,2:string}` - The rule name, arguments, and error message.

***

### name

Check a name against the allowed character and length rules.

```php
public static function name(
    bool $forceFirstName = false,
    int $min = 2,
    int $max = 150,
    ?string $error = null
): array
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$forceFirstName` | `bool` | Require at least two name components. |
| `$min` | `int` | Minimum length. Defaults to `2`. |
| `$max` | `int` | Maximum length. Defaults to `150`. |
| `$error` | `?string` | Optional custom message. |

**Return:**

`array{0:string,1:array,2:string}` - The rule name, arguments, and error message.

***

### contains

Create a substring rule. The current validation check requires the substring when `allow` is true and rejects it when false.

```php
public static function contains(
    string $needle,
    bool $allow = false,
    ?string $error = null
): array
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$needle` | `string` | Substring to check. |
| `$allow` | `bool` | Require the substring when true. |
| `$error` | `?string` | Optional custom message. |

**Return:**

`array{0:string,1:array,2:string}` - The rule name, arguments, and error message.

***

### formatField

Format an input field name for use in an error message.

```php
public static function formatField(string $field): string
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$field` | `string` | Field name to format. |

**Return:**

`string` - The formatted field name.
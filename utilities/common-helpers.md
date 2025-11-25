# Common Helpers

***

## Overview

Find the Luminova utility class for text cleanup, value checks, masking, conversions, or identifiers.

***

## Introduction

## Class Guides

| Guide | Use it to |
|-------|-----------|
| [Text](/utilities/text-normalizer.md) | Normalize text, extract parts of a string, and truncate multibyte strings. |
| [Validator](/utilities/values-validation.md) | Verify identifiers and check email addresses, URLs, phone values, numbers, and coordinates. |
| [Formatter](/utilities/values-formatting.md) | Format phone numbers, extract domains, and filter input strings. |
| [Mask](/utilities/values-masking.md) | Hide parts of values before display. |
| [Converter](/utilities/converter.md) | Convert units and format values. |
| [Encoder](/utilities/encoder.md) | Encode and decode values or compress data. |
| [Random](/utilities/randomizer.md) | Generate deterministic identifiers, random strings, bytes, numbers, and barcode candidates. |
| [UUID](/utilities/uuid-generator.md) | Generate and validate UUIDs. |
| [Password](/security-validations/password-security#lmv-docs-strength) | Check password strength. |

***

## Example

Normalize a display name, validate an email address, and mask the address for display.

```php
use Luminova\Utility\Mask;
use Luminova\Utility\Text;
use Luminova\Utility\Validator;

$name = Text::normalize('  Amina   Yusuf  ');
$email = 'amina@example.com';

if (Validator::isEmail($email)) {
    echo $name . ' (' . Mask::email($email) . ')';
}
```
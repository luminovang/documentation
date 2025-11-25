# Send Firebase Cloud Messages with Luminova

***

## Overview

Send push notifications to device tokens, topics, or topic conditions with Firebase Cloud Messaging. Manage topic subscriptions and inspect Firebase responses.

***

## Introduction

Use `Luminova\Notifications\Firebase\Notification` to send messages through Firebase Cloud Messaging (FCM). Build a [Message](/notifications/message.md) with the destination and content, then call the method for that destination. The same client also manages topic subscriptions. For storing and retrieving JSON data, see [Firebase Realtime Database](/notifications/realtime-database.md).

***

## Set Up Firebase

Install the Firebase Admin SDK for PHP in your project.

```bash
composer require kreait/firebase-php
```

Create or select a project in the [Firebase console](https://console.firebase.google.com/) and obtain its service account credentials. Keep the JSON file outside the public web root. The examples use `writeable/credentials/ServiceAccount.json`, the default location.

```php
use Luminova\Notifications\Firebase\Notification;

$notification = new Notification();
```

Pass a different filename, service account JSON or array, or an initialized `Kreait\Firebase\Factory` when you need a different configuration. Use a separate `Notification` instance for each Firebase project you work with.

***

## Choose a Destination

| Destination | Message field | Method |
| --- | --- | --- |
| One device | `token` | `send()` |
| A list of devices | `tokens` | `broadcast()` |
| Subscribers to a topic | `topic` | `channel()` |
| Devices matching a topic expression | `conditions` | `condition()` |

This example supplies a complete topic payload and asks Firebase to validate it. Pass `validateOnly: false` to deliver it.

```php
use Luminova\Notifications\Models\Message;
use Luminova\Notifications\Firebase\Notification;

$message = Message::fromArray([
    'raw' => true,
    'topic' => 'announcements',
    'notification' => [
        'title' => 'Service update',
        'body' => 'The maintenance window is complete.',
    ],
]);

$report = (new Notification())->channel($message, validateOnly: true)->getReport();
```

A report describes Firebase’s response to the request. When sending to multiple device tokens, check each result before treating the batch as successful.

***

## Platform Examples

These examples use raw FCM payloads so you can specify the exact fields Firebase receives. For device sends, replace the sample token with the FCM registration token issued to your app. Add `validateOnly: true` to `send()` or `channel()` to validate a payload without delivering it. See the [FCM message reference](https://firebase.google.com/docs/reference/fcm/rest/v1/projects.messages) for platform field definitions.

***

### Send an APNs Delivery Update

Send an alert to one iOS device when an order ships. The `aps` payload sets the alert, badge count, and sound. Configure APNs credentials for your iOS app in Firebase before sending.

```php
use Luminova\Notifications\Models\Message;
use Luminova\Notifications\Firebase\Notification;

$message = Message::fromArray([
    'raw' => true,
    'token' => 'IOS_FCM_REGISTRATION_TOKEN',
    'data' => ['order_id' => '1042'],
    'apns' => [
        'headers' => [
            'apns-push-type' => 'alert',
            'apns-priority' => '10',
        ],
        'payload' => [
            'aps' => [
                'alert' => [
                    'title' => 'Order shipped',
                    'body' => 'Your order #1042 is on its way.',
                ],
                'badge' => 1,
                'sound' => 'default',
            ],
        ],
    ],
]);

$report = (new Notification())->send($message)->getReport();
```

***

### Send an Android Appointment Reminder

Send a reminder to one Android device. The app must create the `reminders` notification channel before receiving messages that use that channel ID.

```php
use Luminova\Notifications\Models\Message;
use Luminova\Notifications\Firebase\Notification;

$message = Message::fromArray([
    'raw' => true,
    'token' => 'ANDROID_FCM_REGISTRATION_TOKEN',
    'data' => ['appointment_id' => '482'],
    'android' => [
        'ttl' => '3600s',
        'notification' => [
            'title' => 'Appointment reminder',
            'body' => 'Your appointment starts in one hour.',
            'channel_id' => 'reminders',
        ],
    ],
]);

$report = (new Notification())->send($message)->getReport();
```

***

### Send a Cross-Platform Service Announcement

Send the same announcement to Android, iOS, and web clients subscribed to `service-updates`. Put the shared title and body in `notification`, then add only the settings that differ by platform. The Web Push link opens the status page when a reader clicks the notification.

```php
use Luminova\Notifications\Models\Message;
use Luminova\Notifications\Firebase\Notification;

$message = Message::fromArray([
    'raw' => true,
    'topic' => 'service-updates',
    'notification' => [
        'title' => 'Scheduled maintenance',
        'body' => 'Maintenance starts at 22:00 UTC tonight.',
    ],
    'data' => ['event' => 'scheduled_maintenance'],
    'android' => ['ttl' => '3600s'],
    'apns' => [
        'headers' => ['apns-push-type' => 'alert'],
        'payload' => ['aps' => ['sound' => 'default']],
    ],
    'webpush' => [
        'fcm_options' => ['link' => 'https://status.example.com/maintenance'],
    ],
]);

$report = (new Notification())->channel($message)->getReport();
```

***

## Class Definition

* Full namespace: `Luminova\Notifications\Firebase\Notification`
* This class implements [Luminova\Interface\LazyObjectInterface](/interfaces/classes.md#lazyobjectinterface).

***

## Methods

### __construct

Create a messaging client with Firebase service account credentials.

```php
public function __construct(Factory|string|array $account = 'ServiceAccount.json')
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$account` | `Factory&#124;string&#124;array<string,mixed>` | An initialized factory, service account JSON, configuration array, or filename. Defaults to `ServiceAccount.json`. |

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception)
  The account value is empty or the file cannot be found.

***

### getInstance

Get the shared client. The account only applies when first creating the instance.

```php
public static function getInstance(Factory|string|array $account = 'ServiceAccount.json'): self
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$account` | `Factory&#124;string&#124;array<string,mixed>` | An initialized factory, service account JSON, configuration array, or filename. Defaults to `ServiceAccount.json`. |

**Return:**

`self` - The shared notification instance.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception)
  The account value is empty or the file cannot be found.

***

### factory

Create a Firebase factory with a service account. A filename is checked as supplied and then resolved under `writeable/credentials/`.

```php
public static function factory(string|array $account = 'ServiceAccount.json'): Factory
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$account` | `string&#124;array<string,mixed>` | Service account filename, JSON string, or configuration array. Defaults to `ServiceAccount.json`. |

**Return:**

`Kreait\Firebase\Factory` - The configured factory.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception)
  The account value is empty or the file cannot be found.

***

### getFactory

Get the Firebase factory for this instance.

```php
public function getFactory(): Factory
```

**Return:**

`Kreait\Firebase\Factory` - The configured factory.

***

### send

Send to one registration token.

```php
public function send(Message|array $config, bool $validateOnly = false): self
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$config` | `Message&#124;array<string,mixed>` | A [Message](/notifications/message.md) or its configuration array. In standard mode, supply `token`. |
| `$validateOnly` | `bool` | Ask Firebase to validate without delivering. Defaults to `false`. |

**Return:**

`self` - The notification instance.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception)
  The destination or payload is invalid, or the Firebase operation fails.

***

### channel

Send to devices subscribed to a topic.

```php
public function channel(Message|array $config, bool $validateOnly = false): self
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$config` | `Message&#124;array<string,mixed>` | A [Message](/notifications/message.md) or its configuration array. In standard mode, supply `topic`. |
| `$validateOnly` | `bool` | Ask Firebase to validate without delivering. Defaults to `false`. |

**Return:**

`self` - The notification instance.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception)
  The destination or payload is invalid, or the Firebase operation fails.

***

### condition

Send to devices whose topic subscriptions match the expression. For example, use `'news' in topics && 'sports' in topics`.

```php
public function condition(Message|array $config, bool $validateOnly = false): self
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$config` | `Message&#124;array<string,mixed>` | A [Message](/notifications/message.md) or its configuration array. In standard mode, supply `conditions`. |
| `$validateOnly` | `bool` | Ask Firebase to validate without delivering. Defaults to `false`. |

**Return:**

`self` - The notification instance.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception)
  The destination or payload is invalid, or the Firebase operation fails.

***

### broadcast

Send to each registration token individually. The report contains the response array or exception for each attempt, in input order.

```php
public function broadcast(Message|array $config, bool $validateOnly = false): self
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$config` | `Message&#124;array<string,mixed>` | A [Message](/notifications/message.md) or its configuration array. In standard mode, supply `tokens`. |
| `$validateOnly` | `bool` | Ask Firebase to validate without delivering. Defaults to `false`. |

**Return:**

`self` - The notification instance.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception)
  The payload is invalid or all sends fail.

***

### subscribe

Subscribe one device to a topic.

```php
public function subscribe(string $token, string $topic): self
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$token` | `string` | Device registration token. |
| `$topic` | `string` | Topic name. |

**Return:**

`self` - The notification instance.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception)
  Firebase rejects the request or the subscription operation fails.

***

### subscribers

Subscribe each device to each supplied topic.

```php
public function subscribers(array $topics, array $tokens): self
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$topics` | `string[]` | Topic names. |
| `$tokens` | `string[]` | Device registration tokens. |

**Return:**

`self` - The notification instance.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception)
  Firebase rejects the request or the subscription operation fails.

***

### unsubscribe

Remove one device from a topic.

```php
public function unsubscribe(string $token, string $topic): self
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$token` | `string` | Device registration token. |
| `$topic` | `string` | Topic name. |

**Return:**

`self` - The notification instance.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception)
  Firebase rejects the request or the subscription operation fails.

***

### unsubscribeFromAllTopics

Remove the devices from every topic they subscribe to.

```php
public function unsubscribeFromAllTopics(array $tokens): self
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$tokens` | `string[]` | Device registration tokens. |

**Return:**

`self` - The notification instance.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception)
  Firebase rejects the request or the subscription operation fails.

***

### unsubscribeFromTopics

Remove the devices from the specified topics.

```php
public function unsubscribeFromTopics(array $topics, array $tokens): self
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `$topics` | `string[]` | Topic names. |
| `$tokens` | `string[]` | Device registration tokens. |

**Return:**

`self` - The notification instance.

**Throws:**

- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception)
  Firebase rejects the request or the subscription operation fails.

***

### isDone

Check whether the last operation produced a report.

```php
public function isDone(): bool
```

**Return:**

`bool` - True for an array report, including an empty one, or for a multicast report with at least one success. False when no report is available.

***

### getReport

Read the report for the most recent send or topic operation.

```php
public function getReport(): MulticastSendReport|array|null
```

**Return:**

`Kreait\Firebase\Messaging\MulticastSendReport|array<string,mixed>|array<int,array<string,mixed>|Throwable>|null` - The Firebase response, a list of responses and exceptions for a standard broadcast, or `null` when there is no report. Subscription report keys depend on the Firebase operation.
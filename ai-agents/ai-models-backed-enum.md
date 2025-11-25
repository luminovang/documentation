# AI Models BackedEnum Helper

***

## Overview

Use the optional string-backed model enum to look up AI model identifiers and inspect their provider and capabilities.

***

## Introduction

The [Luminova\AI\Model](https://github.com/luminovang/php-ai-models-enum) is an optional Luminova enum component. Each enum case has a readable PHP identifier, and its `->value` holds the exact model identifier passed to the AI agent.

The enum provides PHP’s built-in `from()`, `tryFrom()`, and `cases()` methods, plus helpers for filtering cases by provider and capability.

---

## Class Definition

* Full namespace: `Luminova\AI\Model`
* This is a string-backed enum implementing PHP’s `BackedEnum` interface.

---

## Installation

The enum is maintained as a separate package. Add it to the application with Composer if the package is available in your configured repositories:

```bash
composer require luminovang/php-ai-models-enum
```

> The enum requires PHP 8.1 or higher. If Composer cannot resolve the package, check the [upstream repository](https://github.com/luminovang/php-ai-models-enum) for availability.

[Luminova\AI\Model](https://github.com/luminovang/php-ai-models-enum) — a final PHP enum class with constant-like behavior.

---

## Naming Conventions

| Rule                                      | Example                                             |
| ----------------------------------------- | --------------------------------------------------- |
| Replace hyphens and dots with underscores | `gpt-4.1-mini` → `GPT_4_1_MINI`                     |
| Append size tags (`:8b`)                  | `llama3.1:8b` → `LLAMA_3_1_8B`                      |
| Append MoE tags (`8x7b`)                  | `mixtral:8x7b` → `MIXTRAL_8X7B`                     |
| Versioned snapshots                       | `claude-opus-4-5-20251101` → `CLAUDE_OPUS_4_5_SNAP` |
| Clean alias for snapshot                  | `claude-opus-4-5` → `CLAUDE_OPUS_4_5`               |

---

## Usages

### Setting Model

Pass the case’s `->value` as the model identifier. This keeps the identifier usable anywhere the agent expects a string.

```php
use Luminova\AI\Agent;
use Luminova\AI\Model;

$reply = Agent::with('openai')->message('Hello!', [
    'model' => Model::GPT_4_1_MINI->value,
]);
```

---

## Built-in Enum Methods

These are standard PHP 8.1 backed-enum methods available on every string-backed enum automatically.

### from

Resolve a case from its API string value. **Throws `\ValueError`** when the string is not a known case — use this when the input is trusted.

```php
use Luminova\AI\Model;

$model = Model::from('gpt-4.1-mini');  // Model::GPT_4_1_MINI
$model = Model::from('unknown');        // throws \ValueError
```

---

### tryFrom

Resolve a case from its API string value. **Returns `null`** when the string is not known — use this for user or config input.

```php
use Luminova\AI\Model;

$model = Model::tryFrom('gpt-4.1-mini'); // Model::GPT_4_1_MINI
$model = Model::tryFrom('unknown');       // null
```

---

### cases

Return all cases as an array of enum instances. The order matches declaration order in the source file.

```php
use Luminova\AI\Model;

foreach (Model::cases() as $model) {
    echo $model->name . ' => ' . $model->value . PHP_EOL;
}
// GPT_5 => gpt-5
// GPT_5_MINI => gpt-5-mini
// ...
// ALL_MINILM => all-minilm
```

> **Note:**
> `cases()` returns only enum cases, never private constants like `PROVIDER_MAP` or `CAPABILITY_MAP`.

---

## Instance Methods

Called directly on a case — no arguments needed.

### client

Return the client short-name. Matches the key registered in `Agent::$clients`: `'openai'`, `'anthropic'`, or `'ollama'`.

```php
use Luminova\AI\Model;

Model::GPT_4_1_MINI->client();      // 'openai'
Model::CLAUDE_SONNET_4_6->client(); // 'anthropic'
Model::LLAVA->client();             // 'ollama'
Model::DEEPSEEK_R1->client();       // 'ollama'
```

---

### capabilities

Return all capability tags this case supports.

**Available tags:** `chat`, `vision`, `image`, `embedding`, `speech`, `transcription`, `reasoning`, `coding`, `fine-tuning`, `moderation`.

```php
use Luminova\AI\Model;

Model::O3->capabilities();
// ['chat', 'vision', 'reasoning', 'coding']

Model::GPT_4_1_MINI->capabilities();
// ['chat', 'vision', 'coding', 'fine-tuning']

Model::NOMIC_EMBED_TEXT->capabilities();
// ['embedding']

Model::DALL_E_3->capabilities();
// ['image']

Model::WHISPER_1->capabilities();
// ['transcription']
```

---

### isVision

Whether this case accepts image input.

```php
use Luminova\AI\Model;

Model::GPT_4_1->isVision();          // true
Model::WHISPER_1->isVision();        // false
```

---

### isReasoning

Whether this is a reasoning / chain-of-thought model.

```php
use Luminova\AI\Model;

Model::O3_PRO->isReasoning();        // true
Model::GPT_4_1_MINI->isReasoning();  // false
```

---

### isEmbedding

Whether this case produces vector embeddings.

```php
use Luminova\AI\Model;

Model::TEXT_EMBEDDING_3_SMALL->isEmbedding(); // true
Model::GPT_4_1->isEmbedding();               // false
```

---

### isChat

Whether this case supports chat / completion.

```php
use Luminova\AI\Model;

Model::GPT_4_1_MINI->isChat(); // true
Model::WHISPER_1->isChat();    // false
```

---

### isCoding

Whether this case is optimized for code generation or completion.

```php
use Luminova\AI\Model;

Model::DEEPSEEK_CODER->isCoding();   // true
Model::LLAVA->isCoding();            // false
```

---

### isFineTunable

Whether this case supports fine-tuning via the client API.

```php
use Luminova\AI\Model;

Model::GPT_4_1->isFineTunable();      // true
Model::CLAUDE_SONNET_4_6->isFineTunable(); // false
```

---

## Static Methods

### forClient

Return all cases belonging to a specific client as an array of enum instances.

```php
use Luminova\AI\Model;

$cases = Model::forClient('openai');
// [Model::GPT_5, Model::GPT_5_MINI, ..., Model::TEXT_MODERATION]

$cases = Model::forClient('anthropic');
// [Model::CLAUDE_OPUS_4_6, Model::CLAUDE_SONNET_4_6, ...]

$cases = Model::forClient('ollama');
// [Model::LLAMA_3, Model::LLAMA_3_1, ..., Model::ALL_MINILM]

foreach (Model::forClient('ollama') as $model) {
    echo $model->name . ' = ' . $model->value . PHP_EOL;
}
```

---

### forCapability

Return all cases that support a given capability tag as an array of enum instances.

**Available tags:** `chat`, `vision`, `image`, `embedding`, `speech`, `transcription`, `reasoning`, `coding`, `fine-tuning`, `moderation`.

```php
use Luminova\AI\Model;

$visionModels    = Model::forCapability('vision');
$embeddingModels = Model::forCapability('embedding');
$reasoningModels = Model::forCapability('reasoning');
$codingModels    = Model::forCapability('coding');
$imageModels     = Model::forCapability('image');

foreach (Model::forCapability('reasoning') as $model) {
    echo $model->value . ' (' . $model->client() . ')' . PHP_EOL;
}
// o3 (openai)
// o3-pro (openai)
// deepseek-r1 (ollama)
// claude-sonnet-3-7 (anthropic)
// ...
```

---

### resolve

A readable alias for `Model::tryFrom()`. Returns the matching case or `null` — never throws. Intended to make call-site intent explicit when validating external input.

```php
use Luminova\AI\Model;

$model = Model::resolve('gpt-4.1-mini');  // Model::GPT_4_1_MINI
$model = Model::resolve('bad-string');     // null

// Safe fallback pattern
$model = Model::resolve($config['model']) ?? Model::GPT_4_1_MINI;
```

---

### Resolving from Config or User Input

```php
use Luminova\AI\Model;

// From a config file
$configured = env('ai.model', 'gpt-4.1-mini');
$model = Model::resolve($configured) ?? Model::GPT_4_1_MINI;

echo "Using: {$model->value} ({$model->client()})";

// From a web request — reject unknown values
$userModel = $_POST['model'] ?? '';
$model = Model::tryFrom($userModel);

if ($model === null) {
    http_response_code(400);
    exit("Unknown model: {$userModel}");
}

$reply = $ai->message($prompt, ['model' => $model->value]);
```

---

### Exhaustive Match on Cases

A `match` expression without a matching arm or a default throws `UnhandledMatchError` when evaluated. Include a default arm when assigning tiers to only some cases.

```php
use Luminova\AI\Model;

$model = Model::CLAUDE_SONNET_4_6;

$tier = match ($model) {
    Model::GPT_5, Model::CLAUDE_OPUS_4_6, Model::O3_PRO     => 'flagship',
    Model::GPT_4_1, Model::CLAUDE_SONNET_4_6, Model::O3     => 'standard',
    Model::GPT_4_1_MINI, Model::CLAUDE_HAIKU_4_5, Model::O4_MINI => 'efficient',
    default => 'other',
};
```

---

### Routing by Provider

```php
use Luminova\AI\Agent;
use Luminova\AI\Model;

function chat(string $prompt, Model $model): array
{
    return match ($model->client()) {
        'openai'    => Agent::with('openai')->message($prompt, ['model' => $model->value]),
        'anthropic' => Agent::with('anthropic')->message($prompt, ['model' => $model->value]),
        'ollama'    => Agent::with('ollama')->message($prompt, ['model' => $model->value]),
    };
}

chat('Tell me a joke.', Model::GPT_4_1_MINI);      // OpenAI
chat('Tell me a joke.', Model::CLAUDE_SONNET_4_6); // Anthropic
chat('Tell me a joke.', Model::LLAMA_3_2);         // Ollama
```

---

### Building UI Select Lists

```php
use Luminova\AI\Model;

// All available models grouped by client for a settings page
$grouped = [];

foreach (Model::cases() as $model) {
    $grouped[$model->client()][] = [
        'value' => $model->value,
        'label' => str_replace('_', ' ', ucfirst(strtolower($model->name))),
        'tags'  => $model->capabilities(),
    ];
}

// Only offer vision-capable models in a vision task dropdown
$visionOptions = array_map(
    fn(Model $m): array => ['value' => $m->value, 'label' => $m->name],
    Model::forCapability('vision')
);
```
# Default Directory Permissions

***

## Overview

Set the default Unix mode used when Luminova creates a directory.

***

## Introduction

The [Security configuration](/application-configurations/security.md) provides the default directory mode used by `make_dir()` when you omit the permissions argument. The framework also uses it when creating destination directories for filesystem copy operations.

***

## Class Definition

* Full namespace: `App\Config\Security`
* File path: `/app/Config/Security.php`
* This configuration derives from [Luminova\Base\AbstractConfig](/abstract-classes/base-configs.md).
* This class is final.

---

## Properties

### dirPermissions

Set Unix directory permission, to use while creating a new directory.

```php
public static int $dirPermissions = 0755;
```
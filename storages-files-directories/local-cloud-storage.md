# Integrating Third-Party Cloud Storage Services

***

## Overview

File Storage allows you to seamlessly integrate various storages like AWS S3, Azure Blob,  into your PHP application, providing flexibility and convenience in handling file and directory operations.

***

## Introduction

The Storage class provides an interface for interacting with various storage adapters such as local file storage, FTP servers, in-memory storage, and cloud storage services like AWS S3, Azure Blob, and Google Cloud Storage. This class serves as an extension of the powerful PHP library [League Filesystem](https://github.com/thephpleague/flysystem), which offers convenient methods for common file and directory operations.

To get started with the Storage class, ensure that you have installed the filesystem package by running the Composer command.

```bash
composer require league/flysystem:^3.0
```

Additionally, make sure to install the required dependencies for the chosen storage driver. You can refer to the configuration for the required drivers depending on the storage you want in the League [Storage Filesystem Configuration](/application-configurations/storage.md) documentation.

***

### Examples

Base usage, write to local storage.

```php
use Luminova\Storage\Storage;

Storage::context(Storage::LOCAL)
    ->write('example.txt', 'Hello, World!');
```

***

To save file and generate a symbolic public URL on the go, use `toLink` method.

```php
use Luminova\Storage\Storage;

echo Storage::context(Storage::LOCAL)
    ->write('example.txt', 'Hello, World!')
    ->toLink();
```

> **Note:** This method is only for `local` storage context, for other cloud storage use `url` method.

***

To change directory, create the folder and write file to it.

```php
use Luminova\Storage\Storage;

Storage::context(Storage::LOCAL)
    ->disk('foo')
    ->write('example.txt', 'Hello, World!');
```

> Use the `disk` method to change directory and create a new directory.

***

If you want to change directory without creating the folder use `chdir` method.

```php
use Luminova\Storage\Storage;

Storage::context(Storage::LOCAL)
    ->chdir('foo/bar/baz')
    ->mkdir(null); /* Pass null since we already prepare the dir */
```

> **Note:** The `chdir` method doesn't change your directory remotely, it only prepare the directory for next execution.

***

Upload file to server, you can optionally set file configuration using `setConfig` method.

```php
$file = $request->getFile('file');
$file->setConfig([
    'max_size' =>  1024,
    'min_size' =>  500,
]);

$uploaded = Storage::context(Storage::LOCAL)->upload($file);

if($uploaded){
    echo 'Upload was successful';
}
```

***

## Class Definition

* Class namespace: `Luminova\Storage\Storage`
* Parent class: `Luminova\Storage\Adapters\Adapters`

***

### Constants

Available storage contexts.

| Name                   | Value            | Description                                                                                      |
| ------------------------------- | ---------------- | ------------------------------------------------------------------------------------------------ |
| `LOCAL`        | `'local'`        | Local filesystem storage. Used for reading and writing files on the server's disk.               |
| `FTP`          | `'ftp'`          | FTP-based storage for remote file access via File Transfer Protocol.                             |
| `MEMORY`       | `'memory'`       | In-memory temporary storage. Files are lost when the process ends. Ideal for caching or testing. |
| `AWS_S3`       | `'aws-s3'`       | Amazon S3 cloud storage using synchronous operations.                                            |
| `AWS_ASYNC_S3` | `'aws-async-s3'` | Amazon S3 storage with asynchronous support for background uploads.                              |
| `AZURE_BLOB`   | `'azure-blob'`   | Microsoft Azure Blob Storage for scalable cloud file storage.                                    |
| `GOOGLE_CLOUD` | `'google-cloud'` | Google Cloud Storage (GCS) for storing and managing data in the Google Cloud ecosystem.          |
| `SFTP_V3`      | `'sftp-v3'`      | Secure File Transfer Protocol version 3. Provides encrypted SSH file transfers.                  |
| `WEB_DEV`      | `'web-dev'`      | WebDAV protocol-based storage. Useful for web-based file access and management.                  |
| `ZIP_ARCHIVE`  | `'zip-archive'`  | ZIP archive storage for writing and managing files inside compressed `.zip` files.               |

---

## Methods

### constructor

Constructs a new `Storage` instance using the specified storage adapter.

This initializes the storage system with the given adapter and its configuration.

**Supported Adapters:**

- `local`
- `ftp`
- `memory`
- `aws-s3`
- `aws-async-s3`
- `azure-blob`
- `google-cloud`
- `sftp-v3`
- `web-dev`
- `zip-archive`

```php
public function __construct(string $adapter)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$adapter` | `string` | The name of the storage adapter to use. |

***

### context

Creates a new `Storage` instance for the given adapter context.

Provides a convenient way to instantiate the `Storage` class with a specific storage.

```php
public static function context(string $adapter = parent::LOCAL): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$adapter` | `string` | The storage adapter context. Defaults to `local`. |

**Return:**

`self` - Return a new instance of the `Storage` class.

***

### getClient

Get the storage client instance.

```php
public function getClient(): ?object
```

**Return:**

`object|null` - The client instance.

***

### disk

Sets the working directory and creates it if it doesn't exist.

This method changes the current working directory to the specified `$location`. If the directory does not exist, it will be automatically created.

```php
public function disk(string $location): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$location` | `string` | The target disk path or directory name. |

**Return:**

`self` - Returns the instance of storage class.

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If the path is invalid or the directory creation fails.

> **Note:** `$location` must not be blank or a relative symbol (`.`, `./`).

***

### chdir

Changes the current working storage directory.

If the provided `$directory` is an empty string, `.` or `./`, it resets back to the main storage root.

```php
public function chdir(string $directory = './'): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$directory` | `string` | The new relative directory path. |

**Return:**

`self` - Returns the instance of storage class.

> Use an empty string, `.` or `./` to return to root.

***

### url

Get remote file symbolic url.

```php
public function url(string $file): ?string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$file` | `string` | The file name and path to remove file. |

**Return:**

`string|null` - Return remote url to file otherwise null.

***

### tempUrl

Get a temporal remote url.

```php
public function tempUrl(string $file, int $minutes = 1): ?string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$file` | `string` | The file name and path to remove file. |
| `$minutes` | `int` | Expiry duration in minutes. |

**Return:**

`string|null` - Return remote url to file otherwise null.

***

### symbolic

Create a symlink to a target file or directory.

```php
public function symbolic(string $target, string $link): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$target` | `string` | The targe file or directory to link from. |
| `$link` | `string` | The location of the link. |

**Return:**

`bool` - Return true if the link was successfully created false otherwise.

***

### write

Writes contents to a file in current working directory.

```php
public function write(string $filename, mixed $contents, bool $steam = false): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `string` | The name of the file. |
| `$contents` | `mixed` | The contents to write string or resource for stream large uploads. |
| `$steam` | `bool` | The type of write operation (default: false). <br />- Passed true when writing using stream. |

**Return:**

`self` - Class instance.

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the write operation.

***

### upload

Upload file in working directory.

```php
public function upload(File $file): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$file` | `File` | Instance of file being uploaded. |

**Return:**

`bool` - Return true if upload was successful false otherwise.

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the upload operation.

***

### toLink

Create a symbolic link after writing file to disk.

```php
public function toLink(): string|bool
```

**Return:**

`string|bool` - The symbolic link location or false on failure.

> This method is only available on local filesystem.
>
> Also it should only be called after method `write` has been called otherwise it will return false.

***

### checksum

Get the checksum for a file.

```php
public function checksum(string $path, array $options = []): string|bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$path` | `string` | The path to the file. |
| `$options` | `array<array-key,mixed>` | Optional file options. |

**Return:**

`string|bool` - Return file checksum, otherwise false.

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the write operation.

***

### read

Reads the contents of a file from the current working directory.

```php
public function read(string $filename, bool $steam = false): mixed
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `string` | The name of the file. |
| `$steam` | `bool` | The type of read operation (default: false).<br />- Passed true when reading large files. |

**Return:**

`mixed` - The file contents.

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the read operation.

***

### download

Download file from the current working directory.

```php
public function download(string $filename, ?string $name = null, bool $steam = false, array $headers = []): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `string` | The name of the file. |
| `$name` | `?string` | Download file name (default `null`). |
| `$steam` | `bool` | The type of read operation (default: false).<br />- Passed true when downloading large files. |
| `$headers` | `array<array-key,mixed>` | Optional download headers. |

**Return:**

`bool` - Return true if download was successful, otherwise false.

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the read operation.

***

### delete

Deletes a file or directory in current working directory.

```php
public function delete(string $filename, string $type = 'file'): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `string` | The name of the file or directory. |
| `$type` | `string` | The type of deletion operation (file or dir). |

.

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the deletion operation.

***

### list

Lists the contents of a directory in the current working directory.

```php
public function list(?string $directory = null, string $return = 'files', bool $recursive = false): array
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$directory` | `?string` | Optional directory path or it will list all in current directory (default `null`). |
| `$return` | `string` | The type of result to return (files, dirs, or all) (default `'files'`). |
| `$recursive` | `bool` | Whether to list recursively. |

**Return:**

`array<int,array<string,mixed>>` - Returns serialized file or directory attributes from the adapter.

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the listing operation.

***

### fileExist

Checks if a file exists in the current working directory.

```php
public function fileExist(string $filename): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `string` | The name of the file. |

**Return:**

`bool` - True if the file exists, false otherwise.

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the existence check.

***

### dirExist

Checks if a directory exists in current working directory.

```php
public function dirExist(string $path): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$path` | `string` | The directory path. |

**Return:**

`bool` - True if the directory exists, false otherwise.

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the existence check.

***

### exist

Checks if a file or directory exists based on the provided type.

```php
public function exist(string $filename, string $type = 'file'): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `string` | The name of the file or directory. |
| `$type` | `string` | The type of entity to check (file or dir). |

**Return:**

`bool` - True if the file or directory exists, false otherwise.

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the existence check.

***

### has

Checks if a file or directory exists based on the provided URL or path.

```php
public function has(string $filename): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `string` | The name of the file or directory, which can also be a URL. |

**Return:**

`bool` - True if the file or directory exists, false otherwise.

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the existence check.

***

### modified

Retrieves the last modified timestamp of a file.

```php
public function modified(string $filename): int
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `string` | The name of the file. |

**Return:**

`int` - The UNIX timestamp of the last modification time.

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the retrieval.

***

### mime

Retrieves the MIME type of a file.

```php
public function mime(string $filename): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `string` | The name of the file. |

**Return:**

`string` - The MIME type of the file.

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the retrieval.

***

### size

Retrieves the size of a file.

```php
public function size(string $filename): int
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `string` | The name of the file. |

**Return:**

`int` - The size of the file in bytes.

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the retrieval.

***

### visibility

Retrieves or sets the visibility of a file or directory.

```php
public function visibility(string $filename, ?string $visibility = null): bool|string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `string` | The name of the file or directory. |
| `$visibility` | `?string` | Optional. The visibility to set ('public', 'private', or null to retrieve). Default is null. |

**Return:**

`bool|string` - If $visibility is null, returns the current visibility as a string ('public' or 'private'). If $visibility is provided update visibility and returns the visibility that was set. Otherwise returns false if operation failed.

If $visibility is provided update visibility and returns the visibility that was set.
Otherwise returns false if operation failed.

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the operation.

***

### mkdir

Create a directory in the current working path.

If no path is provided, the method will use the value set via `chdir()`.

```php
public function mkdir(?string $path = null): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$path` | `?string` | Optional directory path to create.<br/>If null, the previously set working path is used. |

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the creation.

***

### move

Moves a file or directory from the current working directory to a new location.

```php
public function move(string $source, string $destination): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$source` | `string` | The current path of the file or directory. |
| `$destination` | `string` | The new path for the file or directory. |

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the move operation.

***

### copy

Copies a file or directory from the current working directory to a new location.

```php
public function copy(string $source, string $destination): void
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$source` | `string` | The path of the original file or directory. |
| `$destination` | `string` | The path of the destination file or directory. |

**Throws:**

- [Luminova\Exceptions\StorageException](/error-handling/exception-classes.md#storageexception) - If an error occurs during the copy operation.
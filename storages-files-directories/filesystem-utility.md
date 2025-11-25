# Local Files Directories Operations

***

## Overview

Read, write, and stream files, work with directories, and manage filesystem permissions and locks.

***

## Introduction

Use the **Filesystem** class for local files and directories. Create an instance to inspect one path through PHP’s `SplFileInfo`. Call the static methods to read or write data, copy and move files, create directories, or resolve paths. To send a file as an HTTP attachment, use [File Downloader](/http-request-handling/file-downloader.md).

***

## Examples

### Creating a Filesystem Instance

```php
use Luminova\Storage\Filesystem;

// Using constructor
$fs = new Filesystem('/path/to/file.txt');

// Using static info method
$fs = Filesystem::info('/path/to/file.txt');

// Using Factory Helper
$fs = Luminova\Foundation\Module\Factory::filesystem('/path/to/file.txt');

// Using Helper Function
$fs = Luminova\Funcs\factory('filesystem', false, '/path/to/file.txt');
```

***

### Access Application Paths

Read an application directory as an instance property or look it up with `Filesystem::path()`. The result is an absolute path based on your application root.

```php
echo $fs->views;
echo Filesystem::path('views');
```

***

### Setting or Updating the File

```php
$fs->setFilename('/new/path/to/file.txt');
```

After setting the path, use the instance to check the file and read its metadata.

***

#### Check Whether a File or Directory Exists

```php
if ($fs->exists()) {
    echo "File exists!";
} else {
    echo "File does not exist!";
}
```

***

#### Read File Metadata

```php
echo $fs->size;       // File size in bytes
echo $fs->extension;  // File extension
echo $fs->pathname;   // Full path
echo $fs->filename;   // file.txt
echo $fs->realPath;   // /full/path/to/file.txt
echo $fs->owner;      // UID of owner
```

Calls to methods such as `getFilename()` are forwarded to the underlying `SplFileInfo` object.

```php
echo $fs->getFilename(); // Same as $fs->filename
```

***

### Reading File Contents

```php
$content = Filesystem::contents('/path/to/file.txt');

if ($content !== false) {
    echo $content;
}
```

Read only a portion of the file:

```php
$content = Filesystem::contents('/path/to/file.txt', 100, 50);
// Reads 100 bytes starting at offset 50
```

***

### Write a String

```php
Filesystem::write('/path/to/file.txt', 'Hello World!');
```

***

### Append to a File

```php
Filesystem::write('/path/to/file.txt', "\nNew line", FILE_APPEND | LOCK_EX);
```

***

### Write from a Stream

```php
$stream = fopen('php://memory', 'rb+');
fwrite($stream, 'Stream content');
rewind($stream);

try {
    Filesystem::write('/path/to/file.txt', $stream, FILE_APPEND | LOCK_EX);
} finally {
    fclose($stream);
}
```

***

### Streaming Large Files

```php
$bytesSent = Filesystem::read('/path/to/largefile.zip', length: 1024 * 1024);
```

* Reads in chunks up to the requested total length.
* Returns the number of bytes sent, or `false` on failure.

***

### Creating Directories

```php
Filesystem::mkdir('writeable/storages/images', 0755);
```

* Automatically creates parent directories if they don’t exist.

***

### Copying Files or Directories

```php
$copied = 0;
Filesystem::copy('source/folder', 'dest/folder', skipIfExists: true, copied: $copied);

echo "Copied $copied files.";
```

***

### Moving Files or Directories

```php
$moved = 0;
Filesystem::move('source/folder', 'dest/folder', skipIfExists: true, moved: $moved);

echo "Moved $moved files.";
```

***

### Deleting Files or Directories

```php
$deleted = Filesystem::delete('writeable/storages/temp', deleteBase: true);

echo "Deleted $deleted items.";
```

***

### Creating a Symbolic Link

```php
Filesystem::symbolic('/path/to/target', '/path/to/symlink');
```

* Use a link path where you want the symbolic link created.

***

### Measure a File or Directory

```php
echo Filesystem::size('/path/to/file.txt'); // Returns bytes
echo Filesystem::size('folder');            // Returns total folder size
```

***

## Working with Permissions

### Convert Permissions to a Symbolic String

```php
echo Filesystem::permissions(0755); // Output: rwxr-xr-x
```

### Convert Symbolic Permissions to Octal Digits

```php
echo Filesystem::toUnixPermission('rw-r--r--'); // Output: 0644
```

### Set File or Directory Permissions

```php
Filesystem::setPermission('/path/to/file.txt', 0644);
```

***

## Class Definition

* Full namespace: `Luminova\Storage\Filesystem`
* This class implements PHP’s built-in `Stringable` interface.

***

## Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `FILE_BINARY` | `2691` | Flag value recognized by `write()` when choosing binary mode. |

***

## Read-Only Path Properties

Read these paths on a `Filesystem` instance, or pass the property name to `Filesystem::path()`. The framework resolves paths relative to the application root.

***

### app

Path to the application directory.

**Type:** `string`

***

### modules

Path to the application modules.

**Type:** `string`

***

### system

Path to the framework source directory.

**Type:** `string`

***

### plugins

Path to the system third-party plugins.

**Type:** `string`

***

### library

Path to the libraries and third-party modules.

**Type:** `string`

***

### services

Path to the serialized shared services.

**Type:** `string`

***

### controllers

Path to the application controllers.

**Type:** `string`

***

### writeable

Path to the application’s writable runtime directory.

**Type:** `string`

***

### logs

Path to the error logs.

**Type:** `string`

***

### caches

Path to the application caches.

**Type:** `string`

***

### public

Path to the public document root.

**Type:** `string`

***

### assets

Path to the public assets directory.

**Type:** `string`

***

### views

Path to the view templates.

**Type:** `string`

***

### routes

Path to the application routes.

**Type:** `string`

***

### languages

Path to the translation files.

**Type:** `string`

***

## Methods

### __construct

Create a filesystem helper, optionally associated with a file path for instance methods and file properties.

```php
public function __construct(?string $filename = null)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `?string` | File path for instance operations (default `null`). |

***

### setPermission

Set permissions for a file or directory.

```php
public static function setPermission(string $location, int $permission): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$location` | `string` | The path to the file or directory. |
| `$permission` | `int` | The permission to set (Unix file permissions e.g, `0777`). |

**Return:**

`bool` - Returns true on success, false on failure.

***

### permissions

Converts Unix file permission code to its string representation.

```php
public static function permissions(int $permission): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$permission` | `int` | The unix file permission (e.g, `0777`). |

**Return:**

`string` - Return permission string representation.

***

### write

Write or append data to a file.

Write a string, stream resource, or `SplFileObject`. The default mode opens the file for replacement before trying to acquire a lock, so the existing contents can be truncated even if locking fails. Use `atomicWrite()` when replacing a file must preserve the previous contents if the write fails.

```php
public static function write(
    string $filename,
    mixed $content,
    int $flags = 0,
    int $retryLock = 1,
    float|int $delay = 0,
    mixed $context = null,
    int &$bytes = 0
): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `string` | Path to the file to write. |
| `$content` | `mixed` | The data to write as a string, stream resource, or `SplFileObject`. Seekable inputs are rewound when needed. |
| `$flags` | `int` | Optional file flags (e.g., `FILE_APPEND`, `FILE_USE_INCLUDE_PATH`, `LOCK_EX`) (default `0`). |
| `$retryLock` | `int` | Maximum lock attempts when both `LOCK_EX` and `LOCK_NB` are set (default: `1`). |
| `$delay` | `float&#124;int` | Delay in seconds between data chunks (default: `0`). The non-blocking lock retry uses the separate `waitForLock()` delay. |
| `$context` | `mixed` | Optional stream context created via `stream_context_create()` (default `null`). |
| `$bytes` | `int` | The number of bytes written, or 0 if writing fails (default `0`). |

**Return:**

`bool` - Whether at least one byte was written. An empty write can return `false`.

**Throws:**

- [Luminova\Exceptions\FileException](/error-handling/exception-classes.md#fileexception) if opening, locking, or writing the file fails.
- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) if the content or stream context is invalid.

**Examples:**

Write string:

```php
Filesystem::write('/path/to/file.txt', 'Hello World', FILE_APPEND | LOCK_EX);
```

Write from stream:

```php
$stream = fopen('php://memory', 'rb+');
fwrite($stream, 'Hello Stream');
rewind($stream);

try {
    Filesystem::write('/path/to/file.txt', $stream, FILE_APPEND | LOCK_EX);
} finally {
    fclose($stream);
}
```

***

### mkdir

Create a directory if it does not exist.

This method attempts to create the directory with the specified permissions.
Supports recursive creation of nested directories.

```php
public static function mkdir(
    string $path,
    int $permissions = 0775,
    bool $recursive = true
): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$path` | `string` | The directory path to create. |
| `$permissions` | `int` | Unix permission bits (default: `0775`), subject to the process umask. |
| `$recursive` | `bool` | Whether to create nested directories recursively (default: `true`). |

**Return:**

`bool` - Returns true if the directory already exists or was successfully created, false otherwise.

**Throws:**

[Luminova\Exceptions\FileException](/error-handling/exception-classes.md#fileexception) - If unable to create the directory due to filesystem errors.

**Examples:**

```php
Filesystem::mkdir('writeable/storages/images', 0755);
```

***

### copy

Recursively copy files and directories from a source to a destination.

Optionally skip files or directories that already exist in the destination.

```php
public static function copy(
    string $origin,
    string $dest,
    bool $skipIfExists = false,
    int &$copied = 0
): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$origin` | `string` | The source directory or file path to copy. |
| `$dest` | `string` | The destination directory path. |
| `$skipIfExists` | `bool` | Whether to skip already existing files or directories (default: `false`). |
| `$copied` | `int` | Reference to store the number of successfully copied items (default `0`). |

**Return:**

`bool` - Whether at least one file or symbolic link was copied. An empty directory can be created even when the method returns `false`.

**Throws:**

* [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If source directory does not exist or is not readable.
* [Luminova\Exceptions\FileException](/error-handling/exception-classes.md#fileexception) - If unable to create destination directory due to filesystem errors.

***

### move

Recursively move files and directories from a source to a destination.

Optionally skip files or directories that already exist in the destination.

```php
public static function move(
    string $origin,
    string $dest,
    bool $skipIfExists = false,
    int &$moved = 0
): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$origin` | `string` | The source directory or file path to move. |
| `$dest` | `string` | The destination directory path. |
| `$skipIfExists` | `bool` | Whether to skip already existing files or directories (default: `false`). |
| `$moved` | `int` | Reference to store the number of successfully moved items (default `0`). |

**Return:**

`bool` - Whether at least one file or symbolic link was moved. An empty directory can be created at the destination even when the method returns `false`.

**Throws:**

* [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) - If the source does not exist or is not readable.
* [Luminova\Exceptions\FileException](/error-handling/exception-classes.md#fileexception) - If unable to create destination directory due to filesystem errors.

***

### size

Determine the size in bytes of a file, directory, or stream. String inputs are treated as filesystem paths.

**Supported sources:**

- File path: returns file size.
- Directory path: returns cumulative size of all files recursively.
- Stream resource: returns size using `fstat()` (if available).
- Luminova stream object or stream interface: uses the object’s size method. A stream interface with an unknown size returns zero.

```php
public static function size(mixed $source): ?int
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$source` | `mixed` | File or directory path, stream resource, or stream object. |

**Return:**

`int|null` - Returns the size in bytes, or null if the stream size cannot be determined.

**Throws:**

[Luminova\Exceptions\FileException](/error-handling/exception-classes.md#fileexception) - If the source is invalid or does not exist.

***

### read

Streams a file resource to output in chunks.

Reads text or binary files in chunks to limit memory use. The method closes streams it opens from file paths. The caller closes any resource it supplies.

```php
public static function read(
    mixed $source,
    int $offset = 0,
    int $length = (1 << 21),
    float|int $delay = 0,
    float|int $timeout = 30,
    bool $blocking = true,
    ?int $filesize = null
): int|false
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$source` | `mixed` | File stream or file path. |
| `$offset` | `int` | Starting byte offset (default `0`). |
| `$length` | `int` | Maximum total bytes to read (default 2 MiB). Use zero to read through EOF or until the timeout. |
| `$delay` | `float&#124;int` | Delay in seconds between chunks (default `0`). |
| `$timeout` | `float&#124;int` | Read timeout in seconds (default `30`). Zero disables the timeout. |
| `$blocking` | `bool` | Whether stream reads should use blocking mode (default `true`). |
| `$filesize` | `?int` | Optional known file size in bytes, auto-detected if `null` (default: `null`). |

**Return:**

`int|false` - The number of bytes read, or false if reading cannot start.

**Example**

Read from resource.
```php
$filename = 'large-file.pdf';
$handler = fopen($filename, 'rb');
if ($handler !== false) {
    try {
        Filesystem::read($handler, blocking: false);
    } finally {
        fclose($handler);
    }
}
```

Read directly from a file path.

```php
Filesystem::read('/path/to/file.pdf', blocking: false);
```

***

### delete

Deletes files and folders recursively.

```php
public static function delete(
    string $location,
    bool $deleteBase = false
): int
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$location` | `string` | Directory or file to delete. |
| `$deleteBase` | `bool` | Whether to delete the target directory itself (default `false`). |

**Return:**

`int` - Number of files, symbolic links, and directories removed.

***

### symbolic

Create a symlink to a target file or directory.

```php
public static function symbolic(
    string $target,
    string $link,
    int $permissions = 0755
): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$target` | `string` | The target file or directory. |
| `$link` | `string` | The location of the link. |
| `$permissions` | `int` | The permissions for a newly created destination directory (default: 0755). |

**Return:**

`bool` - Return true if the link was successfully created false otherwise.

***

### isResource

Checks if a variable is a valid resource of the specified type.

```php
public static function isResource(mixed $resource, ?string $type = null): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$resource` | `mixed` | The resource to check. |
| `$type` | `?string` | The expected resource type. Possible values are: 'stream-context', 'stream', etc. |

**Return:**

`bool` - Returns true if the variable is a resource and matches the expected resource type, otherwise returns false.

***

### isAccessible

Validate if the provided file path is safe, exists, and is readable.
This method checks if the file path is valid, whether it is accessible, and ensures it's readable unless it's a `UNC` path.

```php
public static function isAccessible(string $path): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$path` | `string` | The file path to validate (relative or absolute). |

**Return:**

`bool` - Returns true if the file is accessible and readable.

***

### isPathPermitted

Check whether a path begins with a URI scheme such as `phar://`. Use `resolvePath()` when you also need to resolve the path or check a base directory boundary.

```php
public static function isPathPermitted(string $path): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$path` | `string` | The file path to check (relative or absolute). |

**Return:**

`bool` - Whether the path lacks a leading URI scheme.

***

### toUnixPermission

Convert permission string to Unix integer permission.

```php
public static function toUnixPermission(string $permission, bool $decimal = false): string|int|null
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$permission` | `string` | A nine-character string made of `r`, `w`, `x`, and `-`, such as `rw-r--r--`. |
| `$decimal` | `bool` | Whether to return an integer instead of the formatted octal string (default: `false`). |

**Return:**

`string|int|null` - A four-digit octal string by default, the equivalent integer when `$decimal` is `true`, or `null` when the input length is not nine.

***

### info

Create a Filesystem instance for the specified file or directory.

```php
public static function info(string $filename): static
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `string` | The file or directory path. |

**Return:**

`static` - A new Filesystem instance.

**Throws:**

- [Luminova\Exceptions\FileException](/error-handling/exception-classes.md#fileexception) if the filename is empty.

***

### setFilename

Set or update the file for this Filesystem instance.

```php
public function setFilename(string $filename): self
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `string` | The path to the file. |

**Return:**

`self` - Returns the instance of Filesystem.

**Throws:**

- [Luminova\Exceptions\FileException](/error-handling/exception-classes.md#fileexception) if the filename is empty.

***

### exists

Check if the file exists.

```php
public function exists(): bool
```

**Return:**

`bool` - True if the path exists as a file, directory, or symbolic link, otherwise false.

***

### chmod

Set the permissions of a file or directory.

```php
public static function chmod(string $location, int $permission): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$location` | `string` | The file or directory path. |
| `$permission` | `int` | The permissions to apply. |

**Return:**

`bool` - True if the permissions were changed successfully, otherwise false.

**Throws:**

- [Luminova\Exceptions\FileException](/error-handling/exception-classes.md#fileexception) when permission changes fail and the framework raises the error.

***

### contents

Read file content with optional length, offset, and stream context.

```php
public static function contents(
    string $filename,
    int $length = 0,
    int $offset = 0,
    bool $useInclude = false,
    mixed $context = null,
    float|int $delay = 0
): string|bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `string` | The path to the file. |
| `$length` | `int` | The maximum number of bytes to read, or 0 to read until EOF (default `0`). |
| `$offset` | `int` | The byte offset at which reading begins (default `0`). |
| `$useInclude` | `bool` | Whether to search for the file in the include path (default `false`). |
| `$context` | `mixed` | An optional stream context created with `stream_context_create()` (default `null`). |
| `$delay` | `float&#124;int` | Delay in seconds between chunks (default: `0`). |

**Return:**

`string|bool` - Returns the file content, or false on failure.

**Throws:**

- [Luminova\Exceptions\FileException](/error-handling/exception-classes.md#fileexception) if the framework raises an error while opening or reading the file.

***

### sink

Writes all data from a source to a destination stream.

```php
public static function sink(
    mixed $destination,
    mixed $source,
    int $chunkSize = 16_384,
    float|int $delay = 0,
    ?string $filename = null
): int
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$destination` | `mixed` | Writable file handler. |
| `$source` | `mixed` | Data source, either a SplFileObject, stream resource, or string. |
| `$chunkSize` | `int` | Maximum number of bytes to read per iteration (default `16_384`). |
| `$delay` | `float&#124;int` | Delay in seconds between chunks (default: `0`). |
| `$filename` | `?string` | Optional destination filename used in exception messages (default `null`). |

**Return:**

`int` - Returns the total number of bytes written.

**Throws:**

- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) if the chunk size is below one.
- [Luminova\Exceptions\FileException](/error-handling/exception-classes.md#fileexception) if reading or writing fails, the target handle is invalid, or the source type is unsupported.

***

### atomicWrite

Write to a temporary file in the target directory, then rename it over the destination. The directory must already exist and be writable.

```php
public static function atomicWrite(
    string $filename,
    mixed $content,
    ?int $mode = null,
    bool $acquireLock = false,
    bool $deleteLockFile = false
): int
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `string` | Target file path. |
| `$content` | `mixed` | String data or a readable stream resource. |
| `$mode` | `?int` | File permissions. Null preserves the target file permissions (default `null`). |
| `$acquireLock` | `bool` | Whether to acquire an exclusive lock (default `false`). |
| `$deleteLockFile` | `bool` | Whether to delete lock file once done (default `false`). |

**Return:**

`int` - Number of bytes written, including zero for an empty replacement. Failures throw.

**Throws:**

- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) if the filename is empty.
- [Luminova\Exceptions\FileException](/error-handling/exception-classes.md#fileexception) if the target directory is unavailable or the replacement operation fails.

**Examples:**

```php
use Luminova\Storage\Filesystem;

$path = Filesystem::path('writeable') . 'report.txt';
$bytes = Filesystem::atomicWrite($path, "Report ready\n");
echo $bytes; // 13
```

***

### waitForLock

Waits until an exclusive lock can be acquired.

```php
public static function waitForLock(
    mixed $file,
    int $retries = 10,
    float|int $delay = 100_000
): mixed
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$file` | `mixed` | The file path, stream resource, or open `SplFileObject`. |
| `$retries` | `int` | Maximum number of retry attempts (default `10`). |
| `$delay` | `float&#124;int` | Delay in seconds between failed attempts (signature default: `100_000`). Pass an explicit short delay such as `0.1` when retrying. |

**Return:**

`mixed` - Returns the locked file handler.

**Throws:**

- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) if the retry count is below one or the input type is invalid.
- [Luminova\Exceptions\FileException](/error-handling/exception-classes.md#fileexception) if no lock can be acquired after the configured attempts.

***

### lock

Acquires an exclusive lock on a file.

```php
public static function lock(
    mixed $file,
    bool $blocking = true,
    ?int $lockWouldBlock = null
): mixed
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$file` | `mixed` | A filename or open file handler. |
| `$blocking` | `bool` | Whether to wait for the lock to become available (default `true`). |
| `$lockWouldBlock` | `?int` | Passed by value. The caller cannot use it to read the lock result (default: `null`). |

**Return:**

`mixed` - Returns the locked file handler.

**Throws:**

- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) if the file argument is unsupported.
- [Luminova\Exceptions\FileException](/error-handling/exception-classes.md#fileexception) if the file cannot be opened or locked.

***

### fileLock

Acquire an exclusive lock on a lock file under the application’s writable directory.

```php
public static function fileLock(
    ?string $basename = null,
    int $dirPermissions = 02770,
    ?string &$lockFilepath = null
): mixed
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$basename` | `?string` | Optional identifier for the lock (default `null`). |
| `$dirPermissions` | `int` | Permissions for the lock directory (default `02770`). |
| `$lockFilepath` | `?string` | Returns the generated lock file path (default `null`). |

**Return:**

`resource` - Open stream holding the exclusive lock. Release the lock and close the stream after use.

**Throws:**

- [Luminova\Exceptions\InvalidArgumentException](/error-handling/exception-classes.md#invalidargumentexception) if directory permissions are invalid.
- [Luminova\Exceptions\RuntimeException](/error-handling/exception-classes.md#runtimeexception) if creating the lock directory returns a failure.
- [Luminova\Exceptions\FileException](/error-handling/exception-classes.md#fileexception) if creating the directory, opening the file, or acquiring the lock fails and raises a file exception.

***

### unlock

Release an acquired lock. The method leaves the resource open.

```php
public static function unlock(mixed $handler): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$handler` | `mixed` | An open file handler with an active lock. |

**Return:**

`bool` - Returns true if the lock was released successfully, otherwise false.

***

### tryLock

Attempts to acquire an exclusive lock on a file.

```php
public static function tryLock(
    mixed $file,
    bool $blocking = true,
    ?int $lockWouldBlock = null
): mixed
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$file` | `mixed` | The file path, stream resource, or open `SplFileObject`. |
| `$blocking` | `bool` | Whether to wait until the lock becomes available (default `true`). |
| `$lockWouldBlock` | `?int` | Passed by value. The caller cannot use it to read the lock result (default: `null`). |

**Return:**

`mixed` - Returns the locked file handler, or false if the lock cannot be acquired.

***

### isLocked

Determine whether a file is currently locked by another process.

```php
public static function isLocked(mixed $file): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$file` | `mixed` | A filename, stream resource or SplFileObject instance. |

**Return:**

`bool` - Returns true if another process holds the lock, false otherwise.

***

### createTempDir

Create a unique writable temporary directory.

```php
public static function createTempDir(
    ?string $prefix = null,
    bool $localOnly = false
): ?string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$prefix` | `?string` | Optional directory name prefix (default `null`). |
| `$localOnly` | `bool` | Whether to use application-local storage only (default `false`). |

**Return:**

`string|null` - The created directory path with a trailing directory separator, or `null` if creation fails.

***

### createTempFile

Creates a writable temporary file.

```php
public static function createTempFile(
    ?string $filename = null,
    ?string $extension = null,
    bool $localOnly = false
): ?string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filename` | `?string` | Optional filename prefix (default `null`). |
| `$extension` | `?string` | Optional file extension without a leading dot (default `null`). |
| `$localOnly` | `bool` | Whether to use only the application writable temp directory instead of the system temporary directory (default `false`). |

**Return:**

`string|null` - Returns the created temporary file path, or `null` if the temporary directory or file cannot be created.

***

### touch

Create a file or update its access and modification timestamps.

```php
public static function touch(
    string $file,
    ?int $mtime = null,
    ?int $atime = null
): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$file` | `string` | The file path. |
| `$mtime` | `?int` | Optional modification timestamp (default `null`). |
| `$atime` | `?int` | Optional access timestamp (default `null`). |

**Return:**

`bool` - Returns true if the operation succeeds, otherwise false.

***

### createTempName

Create a unique temporary file name in the specified directory.

```php
public static function createTempName(
    ?string $directory = null,
    string $prefix = 'tmp_'
): ?string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$directory` | `?string` | Directory where the temporary file should be created (default: `/writeable/tmp/`). |
| `$prefix` | `string` | Prefix to prepend to the generated filename (default `'tmp_'`). |

**Return:**

`string|null` - The path to the created temporary file, or `null` if the directory is not writable or the file cannot be created.

***

### symlink

Create a symbolic link (symlink) to a target file or directory.

```php
public static function symlink(
    string $target,
    string $link,
    int $permissions = 0755
): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$target` | `string` | The target file or directory to link from. |
| `$link` | `string` | The path where the symbolic link will be created. |
| `$permissions` | `int` | The permissions to set for the destination directory if it needs to be created (default: 0755). |

**Return:**

`bool` - Returns true if symbolic link was successfully created, false otherwise.

***

### lastModified

Get the last-modified Unix timestamp of a file source.

```php
public static function lastModified(mixed $source): ?int
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$source` | `mixed` | The file source. |

**Return:**

`int|null` - Returns the last-modified Unix timestamp, or null if unavailable.

***

### isLikelyFile

Determine whether a string likely represents a filesystem path.

```php
public static function isLikelyFile(string $value, bool $forFile = false): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | `string` | The string to evaluate. |
| `$forFile` | `bool` | If true, enforces that the path looks like a file (with extension). |

**Return:**

`bool` - Returns true if the string appears to be a filesystem path.

***

### isWritable

Check if a local filesystem path is writable.

```php
public static function isWritable(string $path): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$path` | `string` | Absolute or relative filesystem path. |

**Return:**

`bool` - Returns true if the path exists, is permitted, and writable.

***

### isReadable

Check if a local filesystem path is readable.

```php
public static function isReadable(string $path): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$path` | `string` | Absolute or relative filesystem path. |

**Return:**

`bool` - Returns true if the path exists, is permitted, and readable.

***

### isPath

Determines whether a string looks like a directory path.

```php
public static function isPath(string $path): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$path` | `string` | Path string to inspect. |

**Return:**

`bool` - Return true if the value appears to represent a directory path.

***

### isAbsolutePath

Determine whether a path is absolute.

```php
public static function isAbsolutePath(string $path): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$path` | `string` | The filesystem path to evaluate. |

**Return:**

`bool` - Returns true if the path is absolute, false otherwise.

***

### path

Resolve and normalize application paths.

```php
public static function path(string $name): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | `string` | Path key name (e.g. "app", "public"). |

**Return:**

`string` - Returns an absolute normalized path, or an empty string if the key is undefined.

***

### toSeparator

Normalize directory separators to the specified format.

```php
public static function toSeparator(string $path, string $separator = '/'): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$path` | `string` | File path to normalize. |
| `$separator` | `string` | The directory separator to use. |

**Return:**

`string` - Returns the path with normalized directory separators.

***

### toOsSeparator

Normalize directory separators to the current operating system.

```php
public static function toOsSeparator(string $path): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$path` | `string` | File path to normalize. |

**Return:**

`string` - Returns the path with normalized directory separators.

***

### normalize

Normalize path separators and remove redundant trailing separators.

```php
public static function normalize(
    string $path,
    string $separator = DIRECTORY_SEPARATOR,
    bool $trimEnd = true
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$path` | `string` | The path to normalize. |
| `$separator` | `string` | The separator to use in the normalized path (default `DIRECTORY_SEPARATOR`). |
| `$trimEnd` | `bool` | Whether to remove trailing separators (default `true`). |

**Return:**

`string` - Returns the normalized path.

***

### resolvePath

Resolve and validate a filesystem path with security controls.

```php
public static function resolvePath(
    string $path,
    ?string $baseDir = null,
    bool $mustExist = false,
    bool $mustReadable = false,
    bool $blockSymlinks = true
): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$path` | `string` | Local path. Relative paths are resolved from the current working directory. |
| `$baseDir` | `?string` | Optional base directory boundary (default: `null`). Relative base directories are resolved from the current working directory. |
| `$mustExist` | `bool` | Whether to require the path to exist (default: `false`). |
| `$mustReadable` | `bool` | Whether to require the path to be readable (default: `false`). |
| `$blockSymlinks` | `bool` | Whether to reject symbolic link traversal (default: `true`). |

**Return:**

`string` - Returns the resolved absolute path.

**Throws:**

- [Luminova\Exceptions\FileException](/error-handling/exception-classes.md#fileexception) if the path is invalid, leaves the configured base directory, crosses a symlink when blocked, or fails a requested existence or readability check.

***

### __get

Resolve application path names first. Otherwise, forward a property such as `filename` to the corresponding `SplFileInfo` getter.

```php
public function __get(string $property): mixed
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$property` | `string` | Application path key or file metadata property. |

**Return:**

`mixed` - Absolute application path, the getter result, or `null` if file information has not been initialized.

**Throws:**

- `OutOfBoundsException` when file information is initialized but no getter matches.

***

### __call

Forward a method call to the underlying `SplFileInfo` object.

```php
public function __call(string $method, array $args): mixed
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$method` | `string` | Method to call on `SplFileInfo`. |
| `$args` | `array<int|string,mixed>` | Positional or named arguments to forward. |

**Return:**

`mixed` - Return value of the delegated method.

**Throws:**

- `BadMethodCallException` when file information has not been initialized or the method is unknown.

***

### __isset

Check whether a name is a registered application path or a recognized metadata key on an initialized instance.

```php
public function __isset(string $name): bool
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | `string` | Path or metadata key to check. |

**Return:**

`bool` - Whether the key is recognized. This check does not access the file.

***

### __toString

Return the path represented by the current file information object.

```php
public function __toString(): string
```

**Return:**

`string` - File pathname or an empty string when no file information has been initialized.
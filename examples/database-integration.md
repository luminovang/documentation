# Connect to a Database and Run Queries

***

## Overview

Open a database connection, run builder queries and statements, cache results, and manage connections.

***

## Introduction

Configure a test database and enable its PHP driver first. The examples move from connecting and reading records to lower-level statements and connection management. Use tables and columns that exist in your database. See the [Opening Database Connection](/database-classes/establishing-connection.md).

***

### Connection

To get started with database connection see available methods : [Database Connection](/database-classes/establishing-connection.md) and [Database Drivers](/database-classes/native-pdo-mysqli-driver-connection-object.md).

```php
use Luminova\Database\Connection;

$db = Connection::getInstance()->database();

$db->prepare("UPDATE users SET name = :name WHERE user_id = :id");
$db->bind(":name", "Sam");
$db->bind(":id", 100);
$db->execute();
$response = $db->rowCount();
```

***

### Query Builder

To get started with database query builder see available methods : [Database Query Builder ](/database-classes/query-builder.md).

```php
use Luminova\Database\Query\Builder;

// Initialize table
$tbl = Builder::table('users')
    ->select(['*']);

// Executing result

// Get result
$result = $tbl->get();

// Get result from statement
$result = $tbl->stmt()?->fetchObject();

while ($row = $tbl->next()) {
    // handle result
}

// Promise resolver
$tbl->promise()->then(function(mixed $result){
    // handle result
});
```

***

### Statement

To return a prepared statement, you don't need to call any `CRUD` method.

```php
use Luminova\Database\Query\Builder;

$stmt = Builder::table('users')
    ->select(['*'])
    ->where('country', '=', 'NG')
    ->limit(50)
    ->order('join_date', 'DESC')
    ->stmt();

var_export($stmt?->getNext());
```

***

### Database Caching

Utilizing database result caching in Luminova framework is straightforward and provides significant performance benefits. By employing caching, you can enhance the speed and efficiency of your application's database operations.

> To leverage database result caching, simply invoke the cache method before executing the method to retrieve the result.
>
> This method is applicable whether you're utilizing predefined methods or constructing custom queries using the `query()` and `execute()` methods within the Query Builder class.

```php
use Luminova\Database\Query\Builder;

$response = Builder::table('users')
    ->select(['*'])
    ->cache('my_cache_key', 'optional_storage_users', 3600)
    ->get();
```

***

Building your custom SQL query to execute.

```php
$result = Builder::query('
	SELECT *
	FROM users
	WHERE user_id = :user_id
')->execute([
	'user_id' => 100
]);

var_export($result);
```

***

To directly access raw database connection object.

**From Connection Instance**
```php
use Luminova\Database\Connection;

$conn = Connection::getInstance()->getDriverConn()?->getConn();
```

**From Query Builder Instance**

```php
use Luminova\Database\Query\Builder;

$conn = Builder::database()->getConn()->getConn();
```

***

### Manager

Manager is available in query builder class if you wish to use it outside query builder class you need to initialize the class  [Database Manager](/database-classes/backup-export-manager.md).

##### Export

Export database table as `csv` or `json` format.

```php
$manager = Builder::table('users')->manager();

$exported = $manager->setTable('users')
	->export('csv', 'my-user-table', ['email', 'phone']);

if($exported){
	echo 'Exported';
}
```

##### Backup

Backup your entire database.

```php
$manager = Builder::table('users')->manager();
$manager->setTable('users');

if($manager->backup('my-database-backup')){
	echo 'Backup completed';
}
```

***

### Extending Connection

You can extend the `Connection` class or initialize the class to grab the connection instance `$conn = new Connection();`

```php
use Luminova\Database\Connection;

class MyConn extends Connection
{  
	public function __construct(){
		parent::__construct();
	}

    public function get(int $id): mixed
	{
        $query = "SELECT * FROM users WHERE user_id = :id";

        $this->db->prepare($query);
        $this->db->bind(":id", $id);
        $this->db->execute();

        return $this->db->getNext();
    }

    public function countUsers(): int
	{
        $query = "SELECT COUNT(*) FROM users";

        $this->db->prepare($query);
        $this->db->execute();

        return (int) ($this->db->getNext(FETCH_NUM)[0] ?? 0);
    }
}
```
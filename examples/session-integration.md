# Keep Users Signed In with Luminova Sessions

***

## Overview

Configure a session manager and connect it to a model and login controller.

***

## Introduction

A session keeps application state across requests. Set up the session manager first, then connect the login flow to a user model. Verify credentials before storing the user identifier in the session. See the [Handling User Login and Session Data](/sessions/session-handling.md).

***

### Examples

Create the session in `App\Application` so your controllers use the same session instance. Set its storage name before calling `start()`.

```php
// /app/Application.php
namespace App;

use Luminova\Sessions\Session;
use Luminova\Sessions\Managers\SessionManager;
use Luminova\Foundation\Core\AbstractApplication;

class Application extends AbstractApplication
{
	public Session $session;

    protected function onCreate(): void
    {
		$this->session = new Session(new SessionManager());
		$this->session->setStorage('my-user-storage');
		$this->session->start();
	}
}
```

Use `add` or `set` method to save data to your session storage.

```php
$this->session->set('foo', 'my foo');
$this->session->set('bar', [1,3,4]);
```

To set a new data if the key doesn't already exists use `add` method.

```php
$this->session->add('foo', 'bar');
```

Use the same storage name to read the values on a later request.

```php
$foo = $this->session->get('foo', 'default value');
```

To remove key from session storage.

```php
$this->session->remove('foo');
```

In `App\Application`, use `$this->session`. In an HTTP controller, use `$this->app->session`. Route files have access to the application as `$app`.

***

### User Model Example

User model class example with custom method to retrieve user information by email instead of the default user id.

```php
// /app/Models/User.php
namespace App\Models;

use Luminova\Database\Query\Builder;
use Luminova\Base\Database\AbstractModel;

class User extends AbstractModel
{
    /**
     * The table associated with the user model.
     */
    protected string $table = 'users';

    /**
     * The primary key for the table.
     */
    protected string $primaryKey = 'id';

    /**
     * Custom method to find user by email.
     *
     * @param string $email
     * @param array|null $fields
     *
     * @return object|null
     */
    public function findByEmail(string $email, ?array $fields = null): ?object
    {
        $fields ??= [
            'user_name',
            'user_password_hash',
            'user_id'
        ];

        return Builder::table($this->table)
            ->where('email', '=', $email)
            ->find($fields)->get() ?: null;
    }
}
```

***

### User login Controller class example

This example will walk you through on how you can implement a login using Luminova Session.

```php
// /app/Controllers/Http/UserController.php
namespace App\Controllers\Http;

use App\Models\User;
use Luminova\Attributes\Route;
use Luminova\Attributes\Prefix;
use Luminova\Security\Password;
use App\Errors\Controllers\AppError;
use Luminova\Base\Http\AbstractController;

#[Prefix(pattern: '/api/(:root)', onError: [AppError::class, 'onApiError'])]
class UserController extends AbstractController
{
    #[Route('/api/login', methods: ['POST'])]
 	public function userLogin(): int
	{
		if ($this->request->getParsedBody() === []) {
            echo 'Invalid request body';
            return STATUS_ERROR;
        }

        if($this->app->session->isOnline()){
            echo "You are already logged in";
            return STATUS_SUCCESS;
        }

        $this->input->setRules([
            'email' => 'required|email',
            'password' => 'required|min(6)',
        ]);

        $this->input->setMessages([
            'email' => [
                'required' => 'Email must not be empty',
                'email' => 'Email address must be a valid email.'
            ],
            'password' => [
                'required' => 'Password must not be empty',
                'min' => 'Password must not be less than 6 characters'
            ],
        ]);

        if(!$this->input->validate($this->request)){
            echo $this->input->getError();
		    return STATUS_ERROR;
        }

        $password = $this->request->getPost("password");
        $email = $this->request->getPost("email");
        $user = (new User())->findByEmail($email);

        if(!$user){
            echo 'Invalid email or password.';
            return STATUS_ERROR;
        }

        if(Password::verify($password, $user->user_password_hash)){
            $this->app->session->set('name', $user->user_name);
            $this->app->session->set('email', $email);
            $this->app->session->set('id', $user->user_id);
            if (!$this->app->session->login($this->request->getClientIp())) {
                return STATUS_ERROR;
            }

            // Render view or redirect to view
            return $this->view('profile');
        }

        echo 'Invalid email or password provided';
        return STATUS_ERROR;
	}
}
```

Now you can access user information anywhere around your application.

```php
if($this->app->session->isOnline()){
	// Do anything you want to do here...
    echo 'Welcome: ' . $this->app->session->get('name');
}
```
Call `logout()` to end the authenticated session. To remove application data from the current storage, call `clear()` separately.

```php
$this->app->session->logout();
```
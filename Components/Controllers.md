<a name="Controllers"></a>
###Controllers

[WIKI](https://github.com/Mahmoudz/Freestyle-Architecture#Controllers)

####Code sample:

```php
namespace Mega\Modules\User\Controllers\Api;

use Mega\Services\Core\Controller\Abstracts\ApiController;
use Mega\Modules\User\Requests\LoginRequest;
use Mega\Modules\User\Tasks\LoginTask;
use Mega\Modules\User\Transformers\UserTransformer;

class LoginController extends ApiController
{
    public function handle(LoginRequest $loginRequest, LoginTask $loginTask)
    {
        $user = $loginTask->run($loginRequest['email'], $loginRequest['password']);

        return $this->response->item($user, new UserTransformer());
    }

}
```

Usage from `Routes`:

```php
$router->post('login', [
    'uses' => 'LoginController@handle'
]);
```


####Notes:

Each `Controller` MUST have a `handle` function inside it.

A `Controller` can only be called from an Endpoint in a `Route` file.
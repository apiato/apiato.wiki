<a name="Tasks"></a>
###Tasks

[WIKI](https://github.com/Mahmoudz/Freestyle-Architecture#Tasks)

####Code sample:


```php
namespace Mega\Modules\User\Tasks;

use Exception;
use Illuminate\Support\Facades\Hash;
use Mega\Services\Core\Task\Abstracts\Task;
use Mega\Modules\User\Contracts\UserRepositoryInterface;
use Mega\Modules\User\Exceptions\AccountFailedException;
use Mega\Services\Authentication\Portals\AuthenticationService;

class CreateUserTask extends Task
{
    private $userRepository;

    private $authenticationService;

    public function __construct(UserRepositoryInterface $userRepository, AuthenticationService $authenticationService)
    {
        $this->userRepository = $userRepository;
        $this->authenticationService = $authenticationService;
    }

    public function run($email, $password, $name, $login = false)
    {
        $hashedPassword = Hash::make($password);

        try {
            // create new user
            $user = $this->userRepository->create([
                'email'    => $email,
                'password' => $hashedPassword,
                'name'     => $name,
            ]);
        } catch(Exception $e) {
            throw (new AccountFailedException())->debug($e);
        }

        if ($login) {
            $user = $this->authenticationService->loginFromObject($user);
        }

        return $user;
    }
}
```

Command usage:


```php
// create and login (true parameter) the new user
$user = $createUserTask->run(
    $registerRequest['email'],
    $registerRequest['password'],
    $registerRequest['name'],
    true
);
```

####Notes:

`Tasks` SHOULD only be called from `Controllers`.

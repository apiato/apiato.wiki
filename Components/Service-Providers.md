<a name="Service Providers"></a>
###Service Providers

####Information:

The `Service Providers` allows for registering *stuff* on the framework service container (IoC).

Each `Module` has it's own `Service Providers`. 

You can have multiple `Service Providers` inside a `Module` but all of them must be registered in one `Service Provider` (usually named with the same `Module` name) which will be registered in the Master Service Provider `src/Services/Core/Framework/Providers/MasterServiceProvider.php`.

For more information about the `Service Providers` read [this](https://laravel.com/docs/master/providers).



####Code sample:

This sample belongs to the `User Module` at `(server/src/Modules/User/Providers/UserServiceProvider.php)`

```php
namespace Mega\Modules\User\Providers;

use Mega\Services\Core\Framework\Abstracts\ServiceProvider;
use Mega\Modules\User\Contracts\UserRepositoryInterface;
use Mega\Modules\User\Repositories\Eloquent\UserRepository;

class UserServiceProvider extends ServiceProvider
{
    protected $defer = false;

    public function boot()
    {
        $this->app->register(RoutesServiceProvider::class);
    }

    public function register()
    {
        $this->app->bind(UserRepositoryInterface::class, UserRepository::class);
    }
}
```

####Notes:

Every Module `Service Provider` must be registered inside the `MasterServiceProvider` `(src/Services/Core/Framework/Providers/MasterServiceProvider.php)`.






####Knowledge Base:

#####Register a service provider in the `MasterServiceProvider`
add your provider to the `$serviceProviders` property, like this:

```php
    private $serviceProviders = [
        ApiBaseRouteServiceProvider::class,
        // Modules Service Providers:
        UserServiceProvider::class,
        //....
    ];

```

Also make sure the `MasterServiceProvider` is registered inside your Framework.

In case of Laravel make sure that `MasterServiceProvider` is registered inside the `providers` array of the `config/app.php`, like so:

```php
'providers' => [
	Mega\Services\Core\Framework\Providers\MasterServiceProvider::class,
],
```

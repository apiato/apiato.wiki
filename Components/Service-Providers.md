<a name="Service Providers"></a>
###Service Providers

####Information:

The `Service Providers` allows for registering *stuff* on the framework service container (IoC).

Each `Module` has it's own `Service Providers`. MUST be named similar to the Module name. Example the `User` Module should have `UserServiceProvider`.

You can have multiple `Service Providers` inside a `Module` but all of them must be registered in one `Service Provider` (the main `Module` `Service Provider`) which will get automatically registered in the Core Master Service Provider `src/Services/Core/Providers/MasterServiceProvider.php`.

For more information about the `Service Providers` read [this](https://laravel.com/docs/master/providers).



####Code sample:

`Service Provider` Class (belongs to a `User Module`):

```php
use Hello\Modules\Core\Framework\Abstracts\ServiceProvider;
use Hello\Modules\User\Contracts\UserRepositoryInterface;
use Hello\Modules\User\Repositories\Eloquent\UserRepository;

class UserServiceProvider extends ServiceProvider
{

    protected $defer = false;

    protected $providers = [
        RoutesServiceProvider::class,
        AuthServiceProvider::class,
    ];


    public function boot()
    {
        $this->registerServiceProviders($this->providers);
    }

    public function register()
    {
        $this->registerTheDatabaseMigrationsFiles(__DIR__);

        $this->app->bind(UserRepositoryInterface::class, UserRepository::class);
    }
}
```

####Notes:

A normal Module would have two service providers. A Route Service Provider (**RoutesServiceProvider**) and a Main Service Provider (**XxxxServiceProvider**) *"replace the Xxxx with the Module name. Example UserServiceProvider"*.

The Route Service Provider (**RoutesServiceProvider**) MUST be registered in the Module Main Service Provider (**XxxxServiceProvider**).

Every Module Main `Service Provider` must be registered inside the **MasterServiceProvider** `(src/Services/Core/Providers/MasterServiceProvider.php)`.

All the Routes Service Providers SHOULD extend from `Hello\Modules\Core\Route\Providers\ApiRouteServiceProvider`. And all the Module Main Service Providers SHOULD extend from `Hello\Modules\Core\Framework\Abstracts\ServiceProvider`.

The `Module` MUST be registered in the `config/modules.php` config file, inorder for the Service Provider to get auto loaded.

###Knowledge Base:

####Register the internal Module service providers:
You can add as many service providers in a Module, but in order to load them you must register them in the Main `Service Provider` of the `Module` (the one that is named same as the `Module` name).

```php
    private $providers = [
        // Modules Service Providers:
        XxxxxServiceProvider::class,
        //....
    ];

```


####Register the Core Service Provider in the Framework:
In case of Laravel make sure that `MasterServiceProvider` (`src/Services/Core/Providers/MasterServiceProvider.php`) is registered inside the `providers` array of the `config/app.php`, like so:

```php
'providers' => [
	Hello\Modules\Core\Providers\MasterServiceProvider::class,
],
```

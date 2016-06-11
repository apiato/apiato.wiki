<a name="Service Providers"></a>
###Service Providers

####Information:

The `Service Providers` allows registering *stuff* on the framework service container (IoC).

Each `Module` has its own main `Service Providers`. And it MUST be named similar to the Module name. Example the `User` Module should have `UserServiceProvider`.

You can have multiple `Service Providers` inside a `Module` but all the additional internal `Service Providers` must be registered in main `Service Provider` of the Module. *See the {Register the internal Module service providers} section below for how to do this.*

The main `Service Provider` will be automatically registered in the Core Service Provider `src/Services/Core/Providers/MasterServiceProvider.php`.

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

The `Module` MUST be registered in the `config/modules.php` config file, inorder for the main `Service Provider` to get auto loaded.

###Knowledge Base:

####Register the internal Module service providers:
You can add as many service providers in a Module, but in order to load them you must register them in the main `Service Provider` of the `Module` (the one that is named the same as the `Module` name).

```php
    private $providers = [
        // Modules Service Providers:
        InternalServiceProviderOne::class,
        InternalServiceProviderTwo::class,
        //....
    ];

```


####Register the Core Service Provider in the Framework:
In case of Laravel you MUST register the `MasterServiceProvider` (`src/Services/Core/Providers/MasterServiceProvider.php`) in the `providers` array of the `config/app.php`, like this:

```php
'providers' => [
	Hello\Modules\Core\Providers\MasterServiceProvider::class,
],
```

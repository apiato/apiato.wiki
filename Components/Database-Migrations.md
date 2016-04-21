###Database Migrations

Migrations are like version control for the database. 

They are very useful for creating and the database tables automatically.

For more information about the `Database Migrations` read [this](https://laravel.com/docs/master/migrations).


####Code sample:

This sample belongs to the `User Module` at `(server/src/Modules/User/Providers/UserServiceProvider.php)`

```php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;

class CreateUsersTable extends Migration
{
    public function up()
    {
        Schema::create('users', function (Blueprint $table) {
            $table->increments('id');
            
            $table->string('name');
            $table->string('email')->unique();
            $table->string('password');
            
            $table->rememberToken();
            $table->timestamps();
            $table->softDeletes();
            
            $table->integer('somethings_id')->unsigned()->nullable();
            $table->foreign('somethings_id')->references('id')->on('somethings');
        });
    }

    public function down()
    {
        Schema::drop('users');
    }
}

```

####Notes:


Migrations should be created in the Modue `Migrations/MySQL` folder (`src/Modules/User/Migrations/MySQL`). 

Then using the Module `Service Provider` they will be published to the Framework migrations directory.

So before you are able to call that migration (`php artisan migrate`) publish the Module Migrations (this example will publish the `User` Module Migrations):

```shell
php artisan vendor:publish --provider="Mega\Modules\User\Providers\UserServiceProvider"
```











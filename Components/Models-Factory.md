<a name="Models-Factory"></a>
###Models Factory

`Models factories` are used to generate some fake data with the help of Faker to be used while testing.

For more information about the `Models factories ` read [this](https://laravel.com/docs/master/testing#model-factories).

####Code sample:
```php
$factory->define(Mega\Modules\User\Models\User::class, function (Faker\Generator $faker) {
    return [
        'name'     => $faker->name,
        'email'    => $faker->email,
        'password' => bcrypt(str_random(10)),
    ];
});
...
```

Usage:

```php
$accounts = factory(Account::class, 3)->create();
```

**With Relationships:**

```php
$factory->define(Mega\Modules\Account\Models\Account::class, function (Faker\Generator $faker) {
    return [
        'user_id'  => factory(Mega\Modules\User\Models\User::class)->create()->id,
        'url'      => $faker->url,
        'username' => $faker->userName,
        'secret'   => $faker->password(),
        'note'     => $faker->text(100),
        'tag_id'   => factory(Mega\Modules\Account\Models\Tag::class)->create()->id,
    ];
});
```

**Overriding some values:**

```php
$accounts = factory(Account::class, 3)->create()->each(function ($account) use ($user) {
    $account->user_id = $user->id;
    $account->save();
});
```



####Notes:
All the factories should be defined in this file `src/Services/Core/Framework/ModelsFactory/ModelsFactory.php`. NOT in the default Laravel location.


<a name="Database Criterias"></a>
###Database Criterias

`Criterias` are used to apply query condition when retrieving data from the database through a `Repository`.

For more information about the `Criteria` read [this](https://github.com/andersao/l5-repository#create-a-criteria).

####Code sample:

```php
namespace Mega\Services\Core\Repository\Criterias\Eloquent;

use Mega\Services\Core\Repository\Abstracts\Criteria;
use Prettus\Repository\Contracts\RepositoryInterface as PrettusRepositoryInterface;

class OrderByCreationDateDescendingCriteria extends Criteria
{
    public function apply($model, PrettusRepositoryInterface $repository)
    {
        return $model->orderBy('created_at', 'desc');
    }
}

```

Usage:

```php
    public function run()
    {
        $this->userRepository->pushCriteria(new OrderByCreationDateDescendingCriteria);

        $users = $this->userRepository->paginate();

        return $users;
    }
```

`Criteria` can only be used from a `Task`.


<br>

**Passing Data to Criteria:**

Passing data to `Criteria` from `Task`. (You should not add any code in the criteria, the data will be passed from the `Task`)

A `Citeria` that accepts data:

```php
namespace Mega\Services\Core\Repository\Criterias\Eloquent;

use Mega\Services\Core\Repository\Abstracts\Criteria;
use Prettus\Repository\Contracts\RepositoryInterface as PrettusRepositoryInterface;

class ThisUserCriteria extends Criteria
{

    private $userId;

    public function __construct($userId)
    {
        $this->userId = $userId;
    }

    public function apply($model, PrettusRepositoryInterface $repository)
    {
        return $model->where('user_id', '=', $this->userId);
    }
}

```
Usage:

```php
    public function run($user)
    {
        $this->accountRepository->pushCriteria(new ThisUserCriteria($user->id));

        $accounts = $this->accountRepository->paginate();

        return $accounts;
    }
```

####Notes:

Every `Criteria` must have an `apply` function.

`Criterias` can be created on `src/Services/Core/Repository/Criterias/Eloquent` to be used accross the application, or can be created on each `Module` if it's `Module` specific.

For more information about the `Criteria` read [this](https://github.com/andersao/l5-repository#create-a-criteria).

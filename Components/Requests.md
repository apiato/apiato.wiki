<a name="Requests"></a>
###Requests

`Requests` are very useful to automatically apply the Validation rules, as well to serve the user input. 

Once they are injected (in the `Controller`) they automatically check if the request data matches the validation rules, if not matched they throw an `Exception` immediately and an Error will be displayed for the User.

`Requests` class are the place to write the validation rules. 

They can also be used to write authorization code, to check if the user is authorized to make this request.

For more information about the `Requests` concept check [this](https://laravel.com/docs/requests).



####Code sample:

```php
namespace Mega\Modules\User\Requests;

use Mega\Services\Core\Request\Abstracts\Request;

class LoginRequest extends Request
{
    public function rules()
    {
        return [
            'email'    => 'required|email|max:50',
            'password' => 'required|max:50',
        ];
    }

    public function authorize()
    {
        return true;
    }
}
```

Usage:

```php
public function handle(LoginRequest $loginRequest)
{
    $data = $loginRequest->all();
    // or
    $email = $loginRequest['email'];
}

```

####Notes:

Requests SHOULD only be injected in the `Controllers`. They automatically apply the validation rules.

Every `Request` MUST have a `rules` function, returning an arrays of the validation rules.

In case you are using an Authorization System, you can include an `authorize` function. The function can check if the user is authorized to make that request and return false if he is not, which in that case an Exception will be thrown.



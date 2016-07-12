<a name="Tests-Helpers"></a>

### PHPUnit Testing Helper Functions

*All your test Classes have access to these functions*

```php
apiCall($endpoint, $verb = 'get', $data = [], $protected = true, $header = [])
```
```php
assertValidationErrorContain($response, array $messages)
```
```php
getLoggedInTestingUser()
```
```php
getLoggedInTestingUserToken()
```
```php
registerAndLoginTestingUser($userDetails = null)
```
```php
assertResponseContainKeys($keys, $response)
```
```php
assertResponseContainValues($values, $response)
```
```php
assertResponseContainKeyValue($data, $response)
```
```php
ddj($json)
```
```php
migrateDatabase()
```
```php
mock($class)
```

All these functions are in the `App/Services/PHPUnitTests/Traits/TestingTrait.php`.




<a name="Routes"></a>
###Routes

####Information:

Everything about the `Routes` can be found in this [link](https://dash.readme.io/project/megavel/v1.0/docs/routes).



####Code sample:

Normal `Endpoint`:

```php
$router->post('login', [
    'uses' => 'LoginController@handle'
]);
```

Protected `Endpoint`:
(User must login first before accessing this endpoint.)

```php
$router->get('users', [
    'uses'       => 'ListAllUsersController@handle',
    'middleware' => [
        'api.auth',
    ]
]);
```


`Endpoint` With DockBlock ([Api Doc Js](http://apidocjs.com/))

```php
/***********
 * @apiGroup           User
 * @apiName            Login
 * @api                {post} /login Login a user
 * @apiDescription     Login existing User
 * @apiVersion         1.0.0
 * @apiPermission      none
 * @apiUse             Headers_Normal
 * @apiParam           {String}     email
 * @apiParam           {String}     password
 * @apiSuccessExample  {json}       Success-Response:
HTTP/1.1 200 OK

{
  "data": {
    "id": 1,
    "name": "Mahmoud Zalt",
    "email": "mahmoud@zalt.me",
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEsIm..."
    "created_at": {
      "date": "2016-00-00 01:22:33.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    },
    "updated_at": {
      "date": "2016-00-00 02:33:44.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    }
  }
}
 */
$router->post('login', [
    'uses' => 'LoginController@handle'
]);

```



###Knowledge Base:


####Protect an Endpoint:

To protect an Endpoint, add the `api.auth` middleware to it.



####Rate limiting:

The API rate limiting middleware is applied to all the Module Endpoints by default, to edit the value check the `.env` file. To remove it edit the Module `RoutesServiceProvider.php` file.







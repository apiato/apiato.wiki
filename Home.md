<a name="introduction"></a>
###Introduction

`Hello API` is built to be customized by you.

On the root directory you will find 2 folders `server` and `clients`.

- The `server` folder contains the Back-End code of server Application (API).
- The `clients` folder is where you put your Front-End Applications code (User App & Admin App).


##### The basic Folders Structure looks like this:

<pre>
├── server
│   ├── src
│   │   ├── Modules
│   │   └── Services
└── clients
    ├── mobile
    │   ├── iPhone
    │   └── Android
    └── web
        ├── Admin
        └── User
</pre>


The Server Side Code, is architected using a super easy yet powerful Software Architecture called the **Freestyle Architecture**.

You MUST read it's little cute [Documentation](https://github.com/Mahmoudz/Freestyle-Architecture) to be able to easily understand how the code is structured.




<a name="requirements"></a>
## Requirements

1. [Composer](https://getcomposer.org/download/) (for PHP Packages)





<a name="installation"></a>
## Installation

**A) Application Setup:**

1) Clone the project:
 
 ```shell
git clone https://github.com/Mahmoudz/Hello-API.git
 ```

2) Open your Terminal and navigate to the `server` directory:

```shell
cd Hello-API/server
```

3) Install the PHP dependency packages: 

```shell
composer install
```

4) Provide some Laravel permissions:

```shell
sudo chmod -R 777 storage && sudo chmod -R 777 bootstrap/cache
```

5) Create `.env` file and copy the content of `.env.example` inside it.

```shell
cp .env.example .env
```

*Check all the variables and edit whatever you want.*

6) Generate some random keys `APP_KEY` and `JWT_SECRET`.

```shell
php artisan key:generate && php artisan jwt:generate
```

**Note:** make sure the `JWT_SECRET` is set in the `.env` file. If it still having the default value `xXxXx` then you have to place it manually.

6) Migrate the Database: 

a. To migrate the Database you must first publish the migration files from the Modules to the framework migrations directory. 

Publishing `User` Module Migrations:

```php
php artisan vendor:publish --provider="Mega\Modules\User\Providers\UserServiceProvider"
```

b. Now you can run the migration artisan command:

```shell
php artisan migrate
```

7) Seed the database: 

```shell
php artisan db:seed --class="Mega\Services\Core\Seeders\DatabaseSeeder"
```

8) Done! *The project is now yours and is ready for hosting* : )


>If you have any error or you are facing any problem, please do open an [Issue](https://github.com/Mahmoudz/Hello-API/issues) so we can help you.

<br>

**B) Hosting Setup:**

*I'll show you, how to use Laravel [Homestead](https://laravel.com/docs/master/homestead) on development, (with the local domain `mega.pro`). <br> However if you prefer you can use [LaraDock](https://github.com/LaraDock/laradock) it's a much better and faster alternative to Homestead.*


1) Configure Homestead:

1.1) Open the Homestead config file: 

```shell
homestead edit
```
	
1.2) Map the `api.mega.pro` domain to the project public directory - Example: 

```yaml
sites:
	- map: api.mega.pro
  	  to: /{full-path-to}/Hello-API/server/public
```

1.3) You can also map other domains like `mega.pro` and `admin.mega.pro` to the user web apps:

```yaml
	- map: mega.pro
  	  to: /{full-path-to}/Hello-API/clients/web/user
	- map: admin.mega.pro
  	  to: /{full-path-to}/Hello-API/clients/web/admin
```


2) Add the domain to the Hosts file:

2.1) Open the Hosts file `/etc/hosts`.
   
2.2) Map the domains to the Vagrant IP Address: 
   
```text
192.168.10.10   mega.pro
192.168.10.10   api.mega.pro
192.168.10.10   admin.mega.pro
```
   
2.3) Run the Virtual Machine:

```shell
homestead up --provision
```

<br>

**C) Testing:**
   
1) Open your browser and visit the api domain
 
```text
http://api.mega.pro
```

2) Make some HTTP calls to the API now

*To make the calls you can use [Postman](https://www.getpostman.com/), [HTTPIE](https://github.com/jkbrzt/httpie) or any other tool you prefer.*

Let's test the (user registration) endpoint `http://api.mega.pro/register ` with **cURL**:

```
curl -X POST -H "Accept: application/json" -F "email=test@something.com" -F "password=secret#pass" -F "name=John Doe" "http://api.mega.pro/register"
```

You should get response like this:

```json
Content-Type → application/json
Date → Wed, 20 Apr 2019 99:99:99 GMT
ETag → "aa07f48670db7b335c7216034eb94cf0"
Server → nginx/1.8.0
Transfer-Encoding → chunked
Vary → Origin
X-RateLimit-Limit → 100
X-RateLimit-Remaining → 99
X-RateLimit-Reset → 1461179200

{
  "data": {
    "id": 1,
    "name": "John Doe",
    "email": "test@something.com",
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEwLCJpc3MiOiJodHRwOlwvXC9hcGkubWVnYS5wcm9cL3JlZ2lzdGVyIiwiaWF0IjoxNDYxMTc5MTQ4LCJleHAiOjE0NjM4MDcxNDgsIm5iZiI6MTQ2MTE3OTE0OCwianRpIjoiNzQ4YTlkOTY5NjkyNTQyZGNlNzRlYWE0OWM0ZjBhMTYifQ.gJQSuMuKY64t1XQN9gAkn_nmxMuyN0etvSdBN5-CJBw",
    "created_at": {
      "date": "2019-99-99 99:99:99.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    },
    "updated_at": {
      "date": "2019-99-99 99:99:99.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    }
  }
}
```


3) To run the automated tests you can always type:

```shell
phpunit
```








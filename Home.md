* Intro
	* [Introduction](#introduction)
	* [Requirements](#requirements)
	* [Installation](#installation)
* General
	* [Development Workflow](Development-Workflow)
	* [Folders Structure](Folders-Structure)
* API
	* [Request & Response](API-Request-and-Response)
	* [Supported Parameters](API-Parameters)
	* [Documentation Generator](API-Doc-Generator)
* Components
	* [Routes](Routes)
	* [Controllers](Controllers)
	* [Models](Models)
	* [Tasks](Tasks)
	* [Service Providers](Service-Providers)
	* [Requests](Requests)
	* [Response Transformers](Response-Transformers)
	* [Repositories](Repositories)
	* [Database Criterias](Database-Criterias)
	* [Database Migrations](Database-Migrations)
	* [Execptions](Execptions)
	* [Tests](Tests)
	* [Models Factory](Models-Factory)
* Other
	* [Miscellaneous](Miscellaneous)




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

6) Migrate the database: 

```shell
php artisan migrate
```

7) Done! *The project is now yours and is ready for hosting* : )

<br>

**B) Hosting Setup:**

*I'll use `Homestead` on development, with the local domain `mega.pro`.*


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
   
1) Open your browser and visit the api domain : ) 
 
```text
http://api.mega.pro
```

2) To run the tests you can always run 

```shell
phpunit
```








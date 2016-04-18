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


The Server Side Code, is architected using a super easy yet powerful Software Architecture called the **[Freestyle Architecture](https://github.com/Mahmoudz/Freestyle-Architecture)**.

You MUST read it's little cute [Documentation](https://github.com/Mahmoudz/Freestyle-Architecture) to be able to understand how the code is structured.




<a name="Requirements"></a>
## Requirements

1. [Composer](https://getcomposer.org/download/) (for PHP Packages)





<a name="Installation"></a>
## Installation

**A) Application Setup:**

   0. Clone the project: <br> `git clone https://github.com/Mahmoudz/Hello-API.git`
   1. Install the PHP packages dependencies: <br> `composer install`
   2. Publish the Migration files from the Modules using their Service Providers: <br> `php artisan vendor:publish --provider="Mega\Services\Core\Framework\Providers\MasterServiceProvider`
   3. Migrate the database: <br> `php artisan migrate`
   5. Provide some permissions (if you havn't already): <br> `sudo chmod -R 777 storage && sudo chmod -R 777 bootstrap/cache`
   7. Done! *The project is now ready for hosting* : )


**B) Hosting Setup:**

*I'll use `Homestead` on development.*


   1. Configure Homestead:

	a. Open the Homestead config file: <br> `homestead edit`
	
	b. Map the `api.mega.pro` domain to the project public directory - Example: 

	```yaml
	sites:
		- map: api.mega.pro
	  	  to: /{full-path-to}/mega-pro/server/public
	```
	c. You can also map other domains like `mega.pro` and `admin.mega.pro` to the user web apps:

	```yaml
		- map: mega.pro
	  	  to: /{full-path-to}/mega-pro/clients/web/user
		- map: admin.mega.pro
	  	  to: /{full-path-to}/mega-pro/clients/web/admin
	```


   2. Add the domain to the Hosts file:

   a. Open the Hosts file: <br> `sudo nano /etc/hosts`
   
   	b. Map the domains to the Vagrant IP Address: 
   
   	```bash
	192.168.10.10   mega.pro
	192.168.10.10   api.mega.pro
	192.168.10.10   admin.mega.pro
	```
   
   3. Run the Virtual Machine: <br> `homestead up --provision`

**C) Testing:**
   
   1. Open your browser and visit the api domain : ) <br> `http://api.mega.pro`
   2. To run the tests you can always run <br> `phpunit`








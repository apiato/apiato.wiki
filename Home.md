#Welcome to the MEGA API wiki

###Introduction


The MEGA API (Server Side PHP Code) is architected using a super easy yet powerful Software Architecture called the **[Freestyle Architecture](https://github.com/Mahmoudz/Freestyle-Architecture)**.

You MUST read it's little cute [Documentation](https://github.com/Mahmoudz/Freestyle-Architecture) to be able to understand how the code is structured.



### MEGA API Folder Structure 
(Using the Freestyle Architecture):

Your App code is decoupled from the framework and lives inside the `src` directory. As well it's decoupled from the vendor packages with the help of the `src/Services/Core` directory.

<pre>

├── server
│   ├── apidoc.json
│   ├── app
│   ├── artisan
│   ├── bootstrap
│   ├── composer.json
│   ├── composer.lock
│   ├── config
│   ├── database
│   ├── php
│   ├── phpspec.yml
│   ├── phpunit.xml
│   ├── public
│   ├── resources
│   ├── server.php
│   ├── src
│   │   ├── Modules
│   │   │   └── User
│   │   │       ├── Contracts
│   │   │       │   └── UserRepositoryInterface.php
│   │   │       ├── Controllers
│   │   │       │   ├── Api
│   │   │       │   │   ├── ListAllUsersController.php
│   │   │       │   │   ├── LoginController.php
│   │   │       │   │   ├── LogoutController.php
│   │   │       │   │   └── RegisterController.php
│   │   │       │   ├── Cli
│   │   │       │   └── Web
│   │   │       ├── Exceptions
│   │   │       │   └── AccountFailedException.php
│   │   │       ├── Info
│   │   │       │   ├── dependancies.json
│   │   │       │   └── readme.md
│   │   │       ├── Models
│   │   │       │   └── User.php
│   │   │       ├── Providers
│   │   │       │   ├── RoutesServiceProvider.php
│   │   │       │   └── UserServiceProvider.php
│   │   │       ├── Repositories
│   │   │       │   └── Eloquent
│   │   │       │       └── UserRepository.php
│   │   │       ├── Requests
│   │   │       │   ├── LoginRequest.php
│   │   │       │   └── RegisterRequest.php
│   │   │       ├── Routes
│   │   │       │   ├── Api
│   │   │       │   │   └── v1.php
│   │   │       │   └── Web
│   │   │       │       └── main.php
│   │   │       ├── Tasks
│   │   │       │   ├── AssignUserRolesTask.php
│   │   │       │   ├── CreateUserTask.php
│   │   │       │   ├── ListAllUsersTask.php
│   │   │       │   ├── LoginTask.php
│   │   │       │   └── LogoutTask.php
│   │   │       ├── Tests
│   │   │       │   └── Api
│   │   │       │       ├── ListAllUsersTest.php
│   │   │       │       ├── LoginTest.php
│   │   │       │       ├── LogoutTest.php
│   │   │       │       └── RegisterTest.php
│   │   │       └── Transformers
│   │   │           └── UserTransformer.php
│   │   └── Services
│   │       ├── ApiDocs
│   │       │   └── ApiDocs.php
│   │       ├── Authentication
│   │       │   ├── Adapters
│   │       │   │   └── JwtAuthAdapter.php
│   │       │   ├── Exceptions
│   │       │   │   ├── AuthenticationFailedException.php
│   │       │   │   ├── LogoutFailedException.php
│   │       │   │   └── MissingTokenException.php
│   │       │   └── Portals
│   │       │       ├── AuthenticationService.php
│   │       │       └── TokenTrait.php
│   │       └── Core
│   │           ├── Command
│   │           │   ├── Abstracts
│   │           │   │   └── Command.php
│   │           │   └── Traits
│   │           │       └── DispatcherTrait.php
│   │           ├── Controller
│   │           │   ├── Abstracts
│   │           │   │   └── ApiController.php
│   │           │   └── Contracts
│   │           │       └── ApiControllerInterface.php
│   │           ├── Exception
│   │           │   ├── Abstracts
│   │           │   │   └── ApiException.php
│   │           │   └── Exceptions
│   │           │       ├── InternalErrorException.php
│   │           │       ├── UnsupportedFractalSerializerException.php
│   │           │       └── ValidationFailedException.php
│   │           ├── Framework
│   │           │   ├── Abstracts
│   │           │   │   └── ServiceProvider.php
│   │           │   ├── Migrations
│   │           │   │   └── MySQL
│   │           │   │       ├── 2000_01_01_000001_create_users_table.php
│   │           │   │       ├── 2000_01_01_000002_create_password_resets_table.php
│   │           │   │       ├── 2000_01_01_100001_create_tags_table.php
│   │           │   │       ├── 2000_01_01_100002_create_accounts_table.php
│   │           │   │       └── 2000_01_01_100003_create_account_tag_table.php
│   │           │   ├── ModelsFactory
│   │           │   │   └── ModelsFactory.php
│   │           │   ├── Providers
│   │           │   │   ├── ApiBaseRouteServiceProvider.php
│   │           │   │   └── MasterServiceProvider.php
│   │           │   └── Traits
│   │           │       └── MasterServiceProviderTrait.php
│   │           ├── Model
│   │           │   └── Abstracts
│   │           │       └── Model.php
│   │           ├── Repository
│   │           │   ├── Abstracts
│   │           │   │   ├── Criteria.php
│   │           │   │   └── Repository.php
│   │           │   └── Criterias
│   │           │       └── Eloquent
│   │           │           ├── OrderByCreationDateDescendingCriteria.php
│   │           │           └── ThisUserCriteria.php
│   │           ├── Request
│   │           │   ├── Abstracts
│   │           │   │   └── Request.php
│   │           │   └── Manager
│   │           │       └── HttpRequest.php
│   │           ├── Route
│   │           │   └── Providers
│   │           │       └── ApiRouteServiceProvider.php
│   │           ├── Task
│   │           │   └── Abstracts
│   │           │       └── Task.php
│   │           ├── Test
│   │           │   ├── Abstracts
│   │           │   │   └── TestCase.php
│   │           │   └── Traits
│   │           │       └── TestingTrait.php
│   │           └── Transformer
│   │               └── Abstracts
│   │                   └── Transformer.php
│   └── storage
└── clients
    ├── mobile
    └── web
        ├── admin
        │   ├── public
        │   └── src
        └── user
            ├── public
            └── src

</pre>
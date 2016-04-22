###Folders Structure




<br>

**The Full Strcuture:**

<pre>

├── clients
│   └── web
│       ├── admin
│       └── user
└── server
    └── ... // Laravel Normal Folders
    └── src
        ├── Modules
        │   └── User
        │       ├── Contracts
        │       │   └── UserRepositoryInterface.php
        │       ├── Controllers
        │       │   ├── Api
        │       │   │   ├── DeleteUserController.php
        │       │   │   ├── ListAllUsersController.php
        │       │   │   ├── LoginController.php
        │       │   │   ├── LogoutController.php
        │       │   │   ├── RegisterController.php
        │       │   │   └── UpdateUserController.php
        │       │   ├── Cli
        │       │   └── Web
        │       ├── Exceptions
        │       │   └── AccountFailedException.php
        │       ├── Info
        │       │   ├── dependancies.json
        │       │   └── readme.md
        │       ├── Migrations
        │       │   └── MySQL
        │       │       ├── 2000_01_01_000001_create_users_table.php
        │       │       └── 2000_01_01_000002_create_password_resets_table.php
        │       ├── Models
        │       │   └── User.php
        │       ├── Policies
        │       │   └── UserPolicy.php
        │       ├── Providers
        │       │   ├── AuthServiceProvider.php
        │       │   ├── RoutesServiceProvider.php
        │       │   └── UserServiceProvider.php
        │       ├── Repositories
        │       │   └── Eloquent
        │       │       └── UserRepository.php
        │       ├── Requests
        │       │   ├── DeleteUserRequest.php
        │       │   ├── LoginRequest.php
        │       │   ├── RegisterRequest.php
        │       │   └── UpdateUserRequest.php
        │       ├── Routes
        │       │   ├── Api
        │       │   │   └── v1.php
        │       │   └── Web
        │       │       └── main.php
        │       ├── Tasks
        │       │   ├── AssignUserRolesTask.php
        │       │   ├── CreateUserTask.php
        │       │   ├── DeleteUserTask.php
        │       │   ├── ListAllUsersTask.php
        │       │   ├── LoginTask.php
        │       │   ├── LogoutTask.php
        │       │   └── UpdateUserTask.php
        │       ├── Tests
        │       │   └── Api
        │       │       ├── DeleteUserTest.php
        │       │       ├── ListAllUsersTest.php
        │       │       ├── LoginTest.php
        │       │       ├── LogoutTest.php
        │       │       ├── RegisterTest.php
        │       │       └── UpdateUserTest.php
        │       └── Transformers
        │           └── UserTransformer.php
        └── Services
            ├── ApiDocs
            │   └── ApiDocs.php
            ├── Authentication
            │   ├── Adapters
            │   │   └── JwtAuthAdapter.php
            │   ├── Exceptions
            │   │   ├── AuthenticationFailedException.php
            │   │   ├── LogoutFailedException.php
            │   │   ├── MissingTokenException.php
            │   │   └── UpdateResourceFailedException.php
            │   └── Portals
            │       ├── AuthenticationService.php
            │       └── TokenTrait.php
            ├── Authorization
            │   └── Seeders
            │       └── SeedRolesAndPermissions.php
            └── Core
                ├── Command
                │   ├── Abstracts
                │   │   └── Command.php
                │   └── Traits
                │       └── DispatcherTrait.php
                ├── Controller
                │   ├── Abstracts
                │   │   ├── ApiController.php
                │   │   ├── MasterController.php
                │   │   └── WebController.php
                │   └── Contracts
                │       ├── ApiControllerInterface.php
                │       └── WebControllerInterface.php
                ├── Exception
                │   ├── Abstracts
                │   │   └── ApiException.php
                │   └── Exceptions
                │       ├── InternalErrorException.php
                │       ├── UnsupportedFractalSerializerException.php
                │       └── ValidationFailedException.php
                ├── Model
                │   └── Abstracts
                │       └── Model.php
                ├── ModelsFactory
                │   └── ModelsFactory.php
                ├── Providers
                │   ├── Abstracts
                │   │   └── ServiceProvider.php
                │   ├── MasterServiceProvider.php
                │   └── Traits
                │       └── MasterServiceProviderTrait.php
                ├── Repository
                │   ├── Abstracts
                │   │   ├── Criteria.php
                │   │   └── Repository.php
                │   └── Criterias
                │       └── Eloquent
                │           ├── OrderByCreationDateDescendingCriteria.php
                │           └── ThisUserCriteria.php
                ├── Request
                │   ├── Abstracts
                │   │   └── Request.php
                │   └── Manager
                │       └── HttpRequest.php
                ├── Route
                │   └── Providers
                │       ├── ApiBaseRouteServiceProvider.php
                │       └── ApiRouteServiceProvider.php
                ├── Seeders
                │   └── DatabaseSeeder.php
                ├── Task
                │   └── Abstracts
                │       └── Task.php
                ├── Test
                │   ├── Abstracts
                │   │   └── TestCase.php
                │   └── Traits
                │       └── TestingTrait.php
                └── Transformer
                    └── Abstracts
                        └── Transformer.php

</pre>
###Before coding

1. Write the use case scenario of the app, (listing all the functionalities).

1. Write the objects (models) of the application with their attributes and relationships.


###Write API Documentation

1. Get a copy of the `Hello API` Starter.

1. Write your Endpoints as comments in the `Routes` file *(to be implemented 1 by 1 during the development*).

1. Write the DocBlock for each `Endpoint` and generate a documentation (with the API DOC JS tool).

1. Share the Documentation with the client and get it approved.


###Create Module 
*(repeat these steps for every Module)*

1. Create a Module *(just an empty folder on the Modules layer)*.

1. Create the Main `Service Provider` for this Module, (rename it to the Module name).

1. Create the Routes `Service Provider`, and registere it in the Main `Service Provider`.

1. Create the `Models` in the Module folder *(could be one or more)*.

1. Add the relationships between the `Models`.

1. Create a `Migration` file for every `Model`.

1. Create a `Repository` for every `Model`.

1. Creare a `Repository Interface` for every `Repository`, and bind the interfaces with the implementations in the `Service Provider`.

1. Create `Model Factory` (Fakers) for every Model.

1. Register the Module Main `Service Provider` in the Master `src/Services/Core/Framework/Providers/MasterServiceProvider.php`.

1. Create an empty Tests folder and include it's path in the TestSuite of the phpunit XML config file `phpunit.xml`

1. Createa json file for the dependancies `Info/dependancies.json` and define all the `Module` dependancies (Services and other Modules).

###Implement Endpoint 
*(repeat these steps for every Endpoint)*

1. Implement an `Endpoint` (Choose any `Endpoint` from the `Route` file DocBlock and implement it).

1. Create a `Controller` to handle that `Endpoint`.

1. Create a `Test` class, to test your `Endpoint` while working on it. (The first test function should make a call to the `Endpoint` where the `Controller` is printing `Hello Route`).

1. If the `Controller` expected to receive Data, create a `Request` and define the Validation rules.

1. Create a `Task` and write all the business logic here. 

1. If the `Task` needs to deal with Data, inject the Model `Repository`

1. If the `Task` is collecting data, create a `Criteria` to apply some conditions on the query.

1. Go back to the `Test` file of the `Endpoint`, and write the tests and assertions of the success and failre scnarios.

###Configurations (Optional)

1. Check the environments variables in the `server/.env` and `server/phpunit.xml` files.

1. Check all the files in the `server/config`.


###Framework Upgrade (Unnecessary)

1. Add the Composer requirements and install them.

1. Let `composer.json` autoload the `/src` directory (using `psr-4`).

1. Publish the config files and edit them (link the files to the .env file).

1. Register the Master `Service Provider` `Services/Core/Framework/Providers/MasterServiceProvider.php` in the Framework.

1. Move the middlewears of the `app/Http/Kernel.php`.

1. `app/Exceptions/Handler.php`









##Frequently Asked Questions (FAQ)


### Where do I put my Front-end code?

The front-end Apps code should be in the `clients/web/` direcotry, separated from the Server (Laravel) App code. 

The front-end App should be able to run as a stand alone App, and it will consume the Server API.

You can configure NGINX to server the Front-end and the Back-end each on a different domain or on subdomains (Example `app.com` for the front-end App and `api.app.com` for the API). 

Check the [Hosting Setup] secion in the [Installation] giude.


<br>
### How to Debug Database Queries?

From the `server/.env` set `DEBUG_DATABASE_QUERIES=true`, to enable query debugging. 

For more controll of the function (print in terminal or only in Log file) open the `server/src/Services/Core/Framework/Providers/ApiBaseRouteServiceProvider.php` and check the `register` function calling `$this->debugDatabaseQueries(true);`.

The `debugDatabaseQueries` function is defined in the `server/src/Services/Core/Framework/Traits/MasterServiceProviderTrait.php` file.



<br>
### How to enable Query Caching?

Bu default this feature is turned off.

To turn it on, go to the `.env` file and set `ELOQUENT_QUERY_CACHE=true`. The query result will be cleared on `create`, `update` and `delete`. However all these configurations can be changed from `server/config/repository.php`.


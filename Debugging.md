

### Enable Query Debugging

From the `server/.env` set `DEBUG_DATABASE_QUERIES=true`. 

For more controll of the function (print in terminal or only in Log file) open the `server/src/Services/Core/Framework/Providers/ApiBaseRouteServiceProvider.php` and check the `register` function calling `$this->debugDatabaseQueries(true);`.

The `debugDatabaseQueries` function is defined in the `server/src/Services/Core/Framework/Traits/MasterServiceProviderTrait.php` file.




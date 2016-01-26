This server runs on the Perl Mojolicious framework.
It is best to run this application in a Linux or BSD environment.

You will need:
* A working Perl installation (5.16 or higher, 5.22 recommended)
* CPAN (usually installed as part of your Perl distribution)
* SQLite 3 (v3.9.2 used in development)
* A few additional Perl modules (see below)
* Git

## Perl Modules
To install a Perl module from the CPAN library (http://www.cpan.org/), simply use the command `cpan` on your shell as superuser:

`sudo cpan MYMODULE`

### Modules to be installed (as superuser/root)
`* cpan Mojolicious`
`* cpan Mojo::SQLite`
`* cpan Mojo::Log`
`* cpan Mojo::JSON`
`* cpan Mojolicious::Plugin::BasicAuth`
`* cpan Mojolicious::Plugin::REST`
`* cpan Mojolicious::Plugin::YamlConfig`
`* cpan Date::Parse`
`* cpan Data::Dumper`

## Database
You can always delete your current database in your git checkout and create a new one:
* `rm aswat_shop.db`
Create the new database:
* `sqlite3 aswat_shop.db < db/aswat_shop.sql`
Fill the new DB with some test data:
* `sqlite3 aswat_shop.db < db/mock_data.sql`

## Run & Test

That's it! Now you can run the application using Mojolicious' development server `morbo`, or the production server `hypnotoad`.

### Mojolicious app

* Navigate to the `aswat_shop` directory in your project checkout:
  * $PROJECT_ROOT/aswat_shop/
* Run the application with the `morbo` server:
  * `morbo script/aswat_shop`

You should see the something like this in your terminal:

`Server available at http://127.0.0.1:3000`

The server is up and running and now accepts requests.
You can simply test it using the text browser `curl`:

`curl -X GET http://localhost:3000/api/v1/products`

This will fetch all products from the REST API:

`{"products":[{"stock":1,"id":1,"name":"The One Ring"},{"stock":5,"id":2,"name":"Secret Death Star Plans"},{"stock":2,"id":3,"name":"Piccards Chair"}]}`

The full documentation of all available routes can be found [here](https://github.com/randomandy/aswat_rest/wiki/Usage)


### Mojolicious::Lite app

* Navigate to your project checkout:
* Run the application with the `morbo` server:
  * `morbo rest_server.pl`

You should see the something like this in your terminal:

`Server available at http://127.0.0.1:3000`

The server is up and running and now accepts requests.
You can simply test it using the text browser `curl`:

`curl -X GET http://localhost:3000/product`

This will fetch all products from the REST API:

`{"products":[{"stock":1,"id":1,"name":"The One Ring"},{"stock":5,"id":2,"name":"Secret Death Star Plans"},{"stock":2,"id":3,"name":"Piccards Chair"}]}`

Another great way of testing RESTful APIs is the Chrome Addon `Postman`:
https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop?hl=en


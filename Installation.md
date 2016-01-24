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
* `cpan Mojolicious`
* `cpan Mojolicious::Lite`
* `cpan Mojo::SQLite`
* `cpan Mojo::JSON`
* `cpan Data::Dumper`

## Database
You can always delete your current database in your git checkout and create a new one:
* `rm aswat_shop.db`
Create the new database:
* `sqlite3 aswat_shop.db < db/aswat_shop.sql`
Fill the new DB with some test data:
* `sqlite3 aswat_shop.db < db/mock_data.sql`

## Run & Test

That's it! Now you can run the application using Mojolicious' development server `morbo`.
Run the following command from your git checkout:
`morbo rest_server.pl`

You should see the following message in your terminal:
`Server available at http://127.0.0.1:3000`

The server is up and running and now accepts requests.
You can simply test it using the text browser `curl`.
This will fetch all products from the REST API:
`curl -X GET http://localhost:3000/product`

Another great way of testing RESTful APIs is the Chrome Addon `Postman`:
https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop?hl=en


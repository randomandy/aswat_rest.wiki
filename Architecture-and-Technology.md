## Framework
I've decided to go with `Mojolicious`, because it's a very lightweight web framework. It can be expanded and configured to almost every need, which makes it a great choice for web applications in the Perl world.

For this particular project I chose two write two applications, one in `Mojolicious::Lite`, which is an even slimmer version of `Mojolicious`, and the other in full scale `Mojolicious`. The biggest (or maybe most obvious) difference is that in `Mojolicious::Lite` the entire application is **in a single file**, which makes **portability very easy** and convenient.

Because of this choice, the entire `Mojolicious::Lite` application is just two files:
* [rest_server.pl](https://github.com/randomandy/aswat_rest/blob/master/rest_server.pl?ts=4) which is the actual perl application
* `aswat_shop.db` which is the SQLite DB needed to run the application

The `Mojolicious` application on the other hand is a full scale web application with folder structure, classes, etc:
* [https://github.com/randomandy/aswat_rest/tree/master/aswat_shop](https://github.com/randomandy/aswat_rest/tree/master/aswat_shop)

## Database
I wanted to pick a lightweight and portable DB, which would make it easy for any developer and admin to handle. After going back and forth between `MongoDB` and `SQLite`, I've decided for the latter, because of its single file structure.

Even though it won't deliver the same performance as most DBMS like PostgreSQL, MySQL, Oracle and such, it serves its purpose very well for this particular project. It's fast, portable and offers a very clean and simple SQL syntax.
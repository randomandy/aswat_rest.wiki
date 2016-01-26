As soon as the [server is running](https://github.com/randomandy/aswat_rest/wiki/Installation#run--test), it accepts various REST calls.

## Mojolicious app

### Routes
* `POST   /api/v1/sessions`           
* `DELETE /api/v1/sessions/:sessionId`
* `GET    /api/v1/products`           
* `GET    /api/v1/products/:productId`
* `GET    /api/v1/carts`              
* `DELETE /api/v1/carts/:productId`   
* `PUT    /api/v1/carts/:productId`   
* `GET    /api/v1/users`              
* `POST   /api/v1/users`              
* `DELETE /api/v1/users/:userId`      
* `PUT    /api/v1/users/:userId`

A detailed description of each route plus examples can be found here:
* [Session](https://github.com/randomandy/aswat_rest/wiki/Session)
* [Product](https://github.com/randomandy/aswat_rest/wiki/Product)
* [Cart](https://github.com/randomandy/aswat_rest/wiki/Cart)
* [User](https://github.com/randomandy/aswat_rest/wiki/User)

## Mojolicious::Lite app

### Routes

* `GET /session`
* `DELETE /session`
* `GET /product`
* `GET /product/:id`
* `GET /cart`
* `PUT /cart/:productid`
* `DELETE /cart/:productid`
* `POST /user`
* `PUT /user/:userid`
* `GET /user`
* `DELETE /user/:userid`

As you can see I've improved the route design quite a bit in the full scale Mojolicious app.
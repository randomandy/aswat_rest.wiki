## Description
Handles the user's shopping cart. You can add new items or remove them. Quantity and availability is handled as well.

## Features
* [Login, create new session and get a session token](https://github.com/randomandy/aswat_rest/wiki/Session#login-create-new-session-and-get-a-session-token)
* [Logout and delete session](https://github.com/randomandy/aswat_rest/wiki/Session#logout-and-delete-session)

## Get user cart
`GET /api/v1/carts`

### HTTP Header
* Key: `x-aswat-token`
* Value: `6b39a2b97897d94fcbb56bfff983ec2b`

### Example
#### Return value
`[
  {
    "quantity": 1,
    "product_id": 2,
    "name": {
      "name": "Secret Death Star Plans"
    },
    "id": 2
  }
]`

## Add product to cart
`PUT /api/v1/carts/:productId`

### HTTP Header
* Key: `x-aswat-token`
* Value: `6b39a2b97897d94fcbb56bfff983ec2b`

### Example
#### Return value
`{
  "success": 1
}`

## Removed product from cart
`DELETE /api/v1/carts/:productId`

### HTTP Header
* Key: `x-aswat-token`
* Value: `6b39a2b97897d94fcbb56bfff983ec2b`

### Example
#### Return value
`{
  "success": 1
}`
 
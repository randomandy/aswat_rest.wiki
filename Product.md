## All Product routes are public

## Features
* [Get a list of all available products](https://github.com/randomandy/aswat_rest/wiki/Session#login-create-new-session-and-get-a-session-token)
* [Get details of one particular product](https://github.com/randomandy/aswat_rest/wiki/Session#logout-and-delete-session)

## Get a list of all available products
`GET /api/v1/products`

### Example
#### Return value
`{
  "products": [
    {
      "id": 1,
      "name": "The One Ring",
      "stock": 1
    },
    {
      "id": 2,
      "name": "Secret Death Star Plans",
      "stock": 5
    },
    {
      "id": 3,
      "stock": 2,
      "name": "Piccards Chair"
    }
  ]
}`

## Get details of one particular product
`GET /api/v1/products/:productId`

### Example
#### Return value
`{
  "products": [
    {
      "id": 1,
      "stock": 1,
      "name": "The One Ring"
    }
  ]
}`

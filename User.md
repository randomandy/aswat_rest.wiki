## All /user features are "ADMIN only" features

## Create new user
`POST /user`

### Parameters
* `username`
  * Allowed characters: alphanumeric (a-z, A-Z, 0-9)
  * Minimum length: 3
  * Maximum length: 10
* `password`
  * Allowed characters: no restrictions
  * Minimum length: 4
  * Maximum length: 30
* `is_admin` (optional: default 0)
  * Allowed characters: boolean (0, 1)

### Example
`{"username":"andy123", "password":"mYs3Cr3t!", "is_admin":1}`

## Edit existing user
`PUT /user/ID`

### URL Parameters
* `USER_ID`
  * Allowed characters: integer (0-9)
  * Minimum length: 1
  * Maximum length: 5

### JSON Body Parameters
* `username` (optional)
  * Allowed characters: alphanumeric (a-z, A-Z, 0-9)
  * Minimum length: 3
  * Maximum length: 10
* `password` (optional)
  * Allowed characters: no restrictions
  * Minimum length: 4
  * Maximum length: 30
* `is_admin` (optional)
  * Allowed characters: boolean (0, 1)

### Example
#### JSON Payload
`{"password":"mYs3Cr3t!", "is_admin":1}`

#### URL
`PUT http://localhost:3000/user/3`

## List all users
`GET /user`

### Example
`PUT http://localhost:3000/user/3`

## Delete existing user
`DELETE /user/ID`

### URL Parameters
* `USER_ID`
  * Allowed characters: integer (0-9)
  * Minimum length: 1
  * Maximum length: 5

### Example
`DELETE http://localhost:3000/user/3`

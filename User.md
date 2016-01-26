## Description
Create, edit, list and delete users.
**All /user features are "ADMIN only" features**

## Features
* [Create new user](https://github.com/randomandy/aswat_rest/wiki/User#create-new-user)
* [Edit existing user](https://github.com/randomandy/aswat_rest/wiki/User#edit-existing-user)
* [List all users](https://github.com/randomandy/aswat_rest/wiki/User#list-all-users)
* [Delete existing user](https://github.com/randomandy/aswat_rest/wiki/User#delete-existing-user)

## Create new user
`POST /api/v1/users`

### HTTP Header
* Key: `x-aswat-token`
* Value: `6b39a2b97897d94fcbb56bfff983ec2b`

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
`PUT /api/v1/users/:userId`

### HTTP Header
* Key: `x-aswat-token`
* Value: `6b39a2b97897d94fcbb56bfff983ec2b`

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
`PUT http://localhost:3000/api/v1/users/3`

## List all users
`GET /api/v1/users`

### HTTP Header
* Key: `x-aswat-token`
* Value: `6b39a2b97897d94fcbb56bfff983ec2b`

### Example
`GET http://localhost:3000/api/v1/users`

## Delete existing user
`DELETE /api/v1//users/ID`

### HTTP Header
* Key: `x-aswat-token`
* Value: `6b39a2b97897d94fcbb56bfff983ec2b`

### URL Parameters
* `USER_ID`
  * Allowed characters: integer (0-9)
  * Minimum length: 1
  * Maximum length: 5

### Example
`DELETE http://localhost:3000/api/v1//users/3`
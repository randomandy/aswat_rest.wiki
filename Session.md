## All /user features are "ADMIN only" features

## Features
* [Create new user](https://github.com/randomandy/aswat_rest/wiki/User#create-new-user)
* [Edit existing user](https://github.com/randomandy/aswat_rest/wiki/User#edit-existing-user)
* [List all users](https://github.com/randomandy/aswat_rest/wiki/User#list-all-users)
* [Delete existing user](https://github.com/randomandy/aswat_rest/wiki/User#delete-existing-user)

## Login, create new session and get a session token
`POST /api/v1/sessions`

### HTTP Header
* Basic Auth
  * Test user: `billgates`
  * Password: `linuxrules`

### Example
#### Return value
`{
  "session_token": "6b39a2b97897d94fcbb56bfff983ec2b",
  "session_id": 5
}`

## Logout and delete session
`DELETE /api/v1/sessions/:sessionId`

### HTTP Header
* Key: `x-aswat-token`
* Value: `6b39a2b97897d94fcbb56bfff983ec2b`

### Example
#### Return value
`{
  "success": 1
}`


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
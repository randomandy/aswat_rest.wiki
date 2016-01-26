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

## All /user features are "ADMIN only" features

## Features
* [Login, create new session and get a session token](https://github.com/randomandy/aswat_rest/wiki/Session#login-create-new-session-and-get-a-session-token)
* [Logout and delete session](https://github.com/randomandy/aswat_rest/wiki/Session#logout-and-delete-session)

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

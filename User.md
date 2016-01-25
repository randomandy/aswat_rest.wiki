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
* `is_admin`
  * Allowed characters: boolean (0, 1)

### Example
`{"username":"andy123", "password":"mYs3Cr3t!", "is_admin":1}`

**Routes all prefixed with `/api/v1`**

# User Management
`/auth/sign-in`
- POST hashed userid and hashed password
  - returns an authentication token or failure (userid or password invalid)

`/auth/sign-up`
- POST hashed userid and hashed password
  - returns success (userid and password created) or failure (userid or password invalid)

`/auth/check-userid`
- POST hashed userid
  - returns success (userid valid) or failure (userid taken)

# Project Management
`/projects/list`
- GET authentication token
  - returns JSON array of project objects or failure (no projects exist, auth failure)

`/projects/[projectid]/`
- GET authentication token
  - returns JSON array of hardwareid or failure (project doesn't exist, auth failure)
- PUT authentication token
  - success (project created) or failure (projectid invalid, auth failure)

## Hardware Operations
`/projects/[projectid]/[hwid]/capacity`
- GET authentication token
  - returns JSON of hwid capacity or failure (hwid/projectid doesn't exist, auth failure)

`/projects/[projectid]/[hwid]/availability`
- GET authentication token
  - returns JSON of hwid availability or failure (hwid/projectid doesn't exist, auth failure)

`/projects/[projectid]/[hwid]/check-in`
- POST authentication token and amount
 - returns success or failure (hwid/projectid doesn't exist, invalid amount of hw, auth failure)

`/projects/[projectid]/[hwid]/check-out`
- POST authentication token and amount
  - returns success or failure (hwid/projectid doesn't exist, invalid amount of hw, auth failure)

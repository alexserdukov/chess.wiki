# User API

## Register
* URL: "/api/users/register"
* HTTP Method: POST
* HTTP header required: Basic Auth
*  Response:
  - HTTP STATUS 201 "CREATED" (if OK)
  - HTTP STATUS 400 "BAD_REQUEST" (error; if user already exists)

## Login
* URL: "/api/users/login"
* HTTP Method: GET
* HTTP header required: Basic Auth
* Response:
  - HTTP STATUS 200 "OK" (if OK)
  - HTTP STATUS 400 "BAD_REQUEST" (error; if user doesn't exists)
*  Response body example (if HTTP STATUS = 200):
<pre>{
    "id": "1",
    "email": "test@test.com",
    "password": "12345",
    "name": "test",
    "birthDate": null,
    "token": "067e6162-3b6f-4ae2-a171-2470b63dff00",
    "userAccessGroup": {
        "id": 1,
        "name": "admin",
        "isAdmin": true
     }
}</pre>

## Logout
* URL: "/api/users/logout"
* HTTP Method: POST
* HTTP header required: "id" (user id)
*  Response:
  - HTTP STATUS 204 "NO_CONTENT"

## Get user by ID
* URL: "/api/users/{id}"
* HTTP Method: GET
* Response:
  - HTTP STATUS 200 "OK"
* Response body example:   
<pre>{
    "id": "1",
    "email": "test@test.com",
    "password": "12345",
    "name": "test",
    "birthDate": null,
    "token": "067e6162-3b6f-4ae2-a171-2470b63dff00",
    "userAccessGroup": {
        "id": 1,
        "name": "admin",
        "isAdmin": true
     }
}</pre>

## Delete user by ID
* URL: "/api/users/{id}"
* HTTP Method: DELETE
* Response:   
  - HTTP STATUS 200 "OK" (if OK)
  - HTTP STATUS 404 "NOT_FOUND" (if user wasn't found)

## Update user by ID
* URL: "/api/users/{id}"
* HTTP Method: PUT
* Request body example:
<pre>{
    "id": "1",
    "email": "test@test.com",
    "password": "12345",
    "name": "test",
    "birthDate": null,
    "token": "067e6162-3b6f-4ae2-a171-2470b63dff00",
    "userAccessGroup": {
        "id": 1,
        "name": "admin",
        "isAdmin": true
     }
}</pre>
* Response:   
  - HTTP STATUS 200 "OK" (if OK)
  - HTTP STATUS 404 "NOT_FOUND" (if user wasn't found)
# User API

## Register
* URL: "/api/register"
* HTTP Method: POST.
* HTTP header required: Basic Auth
* Response example:   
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

## Get user by ID
* URL: "/api/users/{id}"
* HTTP Method: GET.
*  Response:
  - HTTP STATUS 201 "CREATED" (if OK)
  - HTTP STATUS 400 "BAD_REQUEST" (if user already exists)

## Delete user by ID
* URL: "/api/users/{id}"
* HTTP Method: DELETE.
* Response example:   
  Response Http OK (if OK), Http 404 Not Found (if user wasn't found)

## Update user by ID
* URL: "/api/users/{id}"
* HTTP Method: PUT.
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
* Response example:   
  Response Http OK (if OK), Http 404 Not Found (if user wasn't found)
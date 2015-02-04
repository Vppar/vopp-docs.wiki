This service should be used to get an access token for the application.

POST: [https://vopp.com.br/glowing-backend/api/authentication](https://vopp.com.br/glowing-backend/api/authentication)
```javascript
Request: 
{
    "username":"eliana.silva",
    "password":"W#*62ha",
    "domainName":"DOMINIO_DO_CLIENTE"
}
```
```javascript
Response (HTTP 200):
{
    "token":"3q199edf389437e4f87b7205csc0a200f8bd02ww5924aaa2fc2a",
    "expires":1418083896701
}
```
```javascript
Response (HTTP 400):
{
    {
    "error": {
        "message": "Invalid request parameter. You must inform a valid username and password to get an application token."
    }
}
```
```javascript
Response (HTTP 401):
{
    "error": {
        "message": "You do not have permission to access this resource."
    }
}
```
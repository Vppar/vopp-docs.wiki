This service should be used to renew user password.

POST: [http://testlink.vopp.com.br/api/renewPassword](http://testlink.vopp.com.br/api/renewPassword)

```javascript
Request:
{  
    "username": "joao.silva@gmail.com",
    "domainName":"MONDELEZ"
}
```
```javascript
Response (HTTP 200):
{
    "message": "You received an e-mail with the new password."
}
```
An e-mail with password will be send to user.
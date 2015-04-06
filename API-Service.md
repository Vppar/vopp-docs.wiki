### HTTP Methods for API Service of Glowing Backend
* POST - Create a resoruce.
* GET - Read a resource.
* PUT - Update a resoruce (Do not work as PATCH).

### Filters applied to all APIs of Glowing Backend
```javascript
**Parameters: [token, fromPage, limit, onlyParents]**

GET (BY ID): https://vopp.com.br/vopp/api/v1/{service}/{serviceUUID}?token=d02ww5924aaa2fc2ab9e97757db28
GET (BY CHANGE DATE): https://vopp.com.br/vopp/api/v1/{service}?token=d02ww5924aaa2fc2ab9e97757db28&changeAfter=1355361803000
GET (ALL): https://vopp.com.br/vopp/api/v1/{service}?token=d02ww5924aaa2fc2ab9e97757db28&fromPage=2&limit=20&onlyParents=true

P.S.: The fromPage attribute define page number.
P.S.: The result is limited in 100 items.
P.S.: The onlyParents is not applied to all services.
P.S.: The orderBy is applied to all services.
```

### Return Messages (Successful)
HTTP 200: GET, UPDATE successfully executed.

    E.g.: Resource successfully updated.
    {
       "glowingResourceUUID":"54a1cadbb3fa7c540b000004"
    }

HTTP 201: Resource successfully created.

    E.g.: Resource successfully created
    {
       "glowingResourceUUID":"54a1cadbb3fa7c540b000004"
    }

### Return Messages (Error)
HTTP 400, HTTP 401, HTTP 403, HTTP 412 or HTTP 500.

    E.g. 1: Error decoding token
    {
       "status":500,
       "message":"Something went wrong.",
       "error":"SyntaxError: Unexpected token."
    }

### Images Format of Glowing Backend
Images should be sent in Base64 format.

### Data Time Format of Glowing Backend
Images should be sent in milliseconds format.

    E.g.: "1355361803000"

### Resources Available/Unavailable
Responses of GET Services will return with [active] field.

```javascript
Response:
{
    "active":true //Resource is available/unavailable for consume.
}
P.s.: Futhermore some resource may have permission defined by Seller.
```
### Services Flow
To complete a full process with API Services you need to follow these steps exactly in the order described below.
```javascript
1. Get an access token with authentication service.
2. Create a user with user service to allow backoffice login.
3. Create a customer with product customer.
4. Create a product with product service.
```

### Authentication Service
* [Login](Authentication Service)

### Password Service
* [Password](Password Service)

### Other Services
**Vesion 1:**
* [Users](User Service [Version 1])
* [Customer](Customer Service [Version 1])
* [Supplier](Supplier Service [Version 1])
* [Product](Product Service [Version 1])
* [Price Table](Price Table Service [Version 1])     // DEPRECATED
* [Product Price](Product Price Service [Version 1]) // DEPRECATED
* [Company](Company Service [Version 1])             // DEPRECATED
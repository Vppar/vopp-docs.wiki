### HTTP Methods for API Service of Glowing Backend
* POST - Create a resoruce.
* GET - Read a resource.
* PUT - Update a resoruce (Do not work as PATCH).
* DELETE - Delete a resource or return a consistency error.

### Filters applied to all APIs of Glowing Backend
```javascript
GET BY ID: https://www.vopp.com.br/glowing-backend/api/v1/{service}/{serviceUUID}?token=d02ww5924aaa2fc2ab9e97757db28
GET BY CHANGE DATE: https://www.vopp.com.br/glowing-backend/api/v1/{service}?token=d02ww5924aaa2fc2ab9e97757db28&changeDateTimeAfter=31122011
GET ALL: https://www.vopp.com.br/glowing-backend/api/v1/{service}?token=d02ww5924aaa2fc2ab9e97757db28&start=1&end=100

P.S.: The result is limited in 100 items.
```

### Return Messages (Successful)
HTTP 200: GET, DELETE or UPDATE successfully executed.

    E.g.: Resource successfully updated.
    {
       "glowingResourceUUID":"40bde840-5ada-11e4-a7e9-01000e000002"
    }

HTTP 201: Resource successfully created.

    E.g.: Resource successfully created
    {
       "glowingResourceUUID":"40bde840-5ada-11e4-a7e9-01000e000002"
    }

### Return Messages (Error)
HTTP 400, HTTP 401, HTTP 403, HTTP 412 or HTTP 500.

    E.g. 1: Error decoding token
    {
       "status":500,
       "message":"Something went wrong.",
       "error":"SyntaxError: Unexpected token."
    }

    E.g. 2: Error deleting resource
    {
       "status":412,
       "message":"Resource 30bde840-5ada-11e4-a7e9-01000e000001 can not be removed."
    }

### Images Format of Glowing Backend
Images should be sent in Base64 format.

### Data Time Format of Glowing Backend
Images should be sent in DDMMYYYY HHMMSS format.

    E.g.: "31/12/2014 23:59:10"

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
2. Create a company with company service to associate your sales.
3. Create a seller with seller service to allow someone to login on APP.
4. Create a product with product service. You can not sell a product.
5. Create a product sku with product sku service. You can sell a product SKU.
6. Create a table price with table price service to associate product prices.
7. Create a product price with product price service.
```

### Authentication Service
* [Login](Authentication Service)

### Other Services
**Vesion 1:**
* [Company](Company Service [Version 1])
* [Seller](Seller Service [Version 1])
* [Customer](Customer Service [Version 1])
* [Product](Product Service [Version 1])
* [Price Table](Price Table Service [Version 1])
* [Product Price](Product Price Service [Version 1])
This service should be used to create, retrieve, update or delete a order.

P.S.: You must add executeForDomain parameter when you are sending a token of a ROOT user.

###Create###
POST: [https://vopp.com.br/vopp/api/v1/orders?token=4aaa2fc2ab9e97757db28](https://vopp.com.br/vopp/api/v1/orders?token=4aaa2fc2ab9e97757db28)

```javascript
Request:
 {
        "active": true,
        "orderDiscount":"10",
        "customerId": "54c69859b929715017000001",
        "orderTotal": "3",
        "payments": [
            {
               "type": "CARTAO DE CREDITO VISA",
               "installments": "1",
               "totalAmount": "1.50"
            },
            {
               "type": "CARTAO DE CREDITO VISA",
               "installments": "1",
               "totalAmount": "1.50"
            }
        ]
        "items": [
            {
                "productId": "54c69859b929715017000001",
                "quantity": "2",
                "unitPrice": "1",
                "totalPrice": "2",
            },
            {
                "productId": "54c69859b929715017000001",
                "quantity": "1",
                "unitPrice": "1",
                "totalPrice": "1",
            }
        ]
}
```
```javascript
Response (HTTP 201):
{
     "id":"54c7c4c5a4f6d23415000001"
}
```

###Update###
PUT: [https://vopp.com.br/vopp/api/v1/orders/id?token=4aaa2fc2ab9e97757db28](https://vopp.com.br/vopp/api/v1/orders/id?token=4aaa2fc2ab9e97757db28)

```javascript
Request:
 {
        "active": true,
        "orderDiscount":"10",
        "customerId": "54c69859b929715017000001",
        "orderTotal": "3",
        "payments": [
            {
               "type": "CARTAO DE CREDITO VISA",
               "installments": "1",
               "totalAmount": "1.50"
            },
            {
               "type": "CARTAO DE CREDITO VISA",
               "installments": "1",
               "totalAmount": "1.50"
            }
        ],
        "items": [
            {
                "productId": "54c69859b929715017000001",
                "quantity": "2",
                "unitPrice": "1",
                "totalPrice": "2",
            },
            {
                "productId": "54c69859b929715017000001",
                "quantity": "1",
                "unitPrice": "1",
                "totalPrice": "1",
            }
        ]
}
```
```javascript
Response (HTTP 200):
{
    "id":"<id>"
}
```

###Delete###
DELETE: [https://opp.com.br/vopp/api/v1/orders/id?token=4aaa2fc2ab9e97757db28](https://vopp.com.br/vopp/api/v1/orders/id?token=4aaa2fc2ab9e97757db28)

```javascript
Response (HTTP 200):
{
    "id":"<id>"
}
```
###Retrieve###
GET: [https://vopp.com.br/vopp/api/v1/orders/id?token=4aaa2fc2ab9e97757db28](https://vopp.com.br/vopp/api/v1/orders/id?token=4aaa2fc2ab9e97757db28)

```javascript
Response (HTTP 200):
[{
        "_id": "552d7adec384c9dc142af83d",
        "changeDateTime": 1429043983165,
        "createDateTime": 1429043934491,
        "domainName": "YYYY",
        "active": true,
        "customerId": "54c69859b929715017000001",
        "orderTotal": "3",
        "payments": [
            {
               "type": "CARTAO DE CREDITO VISA",
               "installments": "1",
               "totalAmount": "1.50",
                "_id": "552d7adec384c9dc142af83f"
            },
            {
               "type": "CARTAO DE CREDITO VISA",
               "installments": "1",
               "totalAmount": "1.50",
                "_id": "552d7adec384c9dc142af83f"
            }
        ],
        "items": [
            {
                "productId": "54c69859b929715017000001",
                "quantity": "2",
                "unitPrice": "1",
                "totalPrice": "2",
                "_id": "552d7adec384c9dc142af83f"
            },
            {
                "productId": "54c69859b929715017000001",
                "quantity": "1",
                "unitPrice": "1",
                "totalPrice": "1",
                "_id": "552d7adec384c9dc142af83e"
            }
        ]
}]
```
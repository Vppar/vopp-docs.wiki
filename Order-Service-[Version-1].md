This service should be used to create, retrieve, update or delete a order.

P.S.: You must add executeForDomain parameter when you are sending a token of a ROOT user.

###Create###
POST: [http://testlink.vopp.com.br/api/v1/orders?token=4aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/orders?token=4aaa2fc2ab9e97757db28)

```javascript
Request:
{
   "active":true,
   "orderTotal":"22.22",
   "orderDate":"12122014",
   "orderDiscount":"22.22",
   "customerId":"54c69859b929715017000002",
   "consultantName":"JOAO",
   "customerName":"JOANA",
   "billedOrInvoiced":"FATURADO",
   "freightPrice":"1.00",
   "insurancePrice":"1.00",
   "retentionValue":"1.00",
   "observation":"desc",
   "others":"outros",
   "payments":[
      {
         "type":"CARTAO_DE_CREDITO_VISA",
         "installments":"2",
         "totalAmount":"11.11",
         "_id":"555135490d36b54016a29bba"
      }
   ],
   "items":[
      {
         "productSku":"12354874523",
         "productId":"54c69859b929715017000001",
         "quantity":"2",
         "unitPrice":"11.11",
         "totalPrice":"22.22",
         "unitDescription":"CX",
         "itemDiscount":"1.00",
         "_id":"555135490d36b54016a29bbc"
      },
      {
         "productSku":"12354874523",
         "productId":"54c69859b929715017000001",
         "quantity":"1",
         "unitPrice":"22.22",
         "totalPrice":"22.22",
         "unitDescription":"CX",
         "itemDiscount":"1.00",
         "_id":"555135490d36b54016a29bbb"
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
PUT: [http://testlink.vopp.com.br/api/v1/orders/id?token=4aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/orders/id?token=4aaa2fc2ab9e97757db28)

```javascript
Request:
{
   "active":true,
   "orderTotal":"22.22",
   "orderDate":"12122014",
   "orderDiscount":"22.22",
   "customerId":"54c69859b929715017000002",
   "consultantName":"JOAO",
   "customerName":"JOANA",
   "billedOrInvoiced":"FATURADO",
   "freightPrice":"1.00",
   "insurancePrice":"1.00",
   "retentionValue":"1.00",
   "observation":"desc",
   "others":"outros",
   "payments":[
      {
         "type":"CARTAO_DE_CREDITO_VISA",
         "installments":"2",
         "totalAmount":"11.11",
         "_id":"555135490d36b54016a29bba"
      }
   ],
   "items":[
      {
         "productSku":"12354874523",
         "productId":"54c69859b929715017000001",
         "quantity":"2",
         "unitPrice":"11.11",
         "totalPrice":"22.22",
         "unitDescription":"CX",
         "itemDiscount":"1.00",
         "_id":"555135490d36b54016a29bbc"
      },
      {
         "productSku":"12354874523",
         "productId":"54c69859b929715017000001",
         "quantity":"1",
         "unitPrice":"22.22",
         "totalPrice":"22.22",
         "unitDescription":"CX",
         "itemDiscount":"1.00",
         "_id":"555135490d36b54016a29bbb"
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
DELETE: [http://testlink.vopp.com.br/api/v1/orders/id?token=4aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/orders/id?token=4aaa2fc2ab9e97757db28)

```javascript
Response (HTTP 200):
{
    "id":"<id>"
}
```
###Retrieve###
GET: [http://testlink.vopp.com.br/api/v1/orders/id?token=4aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/orders/id?token=4aaa2fc2ab9e97757db28)

```javascript
Response (HTTP 200):
[{
   "_id":"555135490d36b54016a29bb9",
   "changeDateTime":1431385417213,
   "createDateTime":1431385417213,
   "domainName":"TESTE",
   "active":true,
   "orderTotal":"22.22",
   "orderDate":"12122014",
   "orderDiscount":"22.22",
   "customerId":"54c69859b929715017000002",
   "consultantName":"JOAO",
   "customerName":"JOANA",
   "billedOrInvoiced":"FATURADO",
   "freightPrice":"1.00",
   "insurancePrice":"1.00",
   "retentionValue":"1.00",
   "observation":"desc",
   "others":"outros",
   "payments":[
      {
         "type":"CARTAO_DE_CREDITO_VISA",
         "installments":"2",
         "totalAmount":"11.11",
         "_id":"555135490d36b54016a29bba"
      }
   ],
   "items":[
      {
         "productSku":"12354874523",
         "productId":"54c69859b929715017000001",
         "quantity":"2",
         "unitPrice":"11.11",
         "totalPrice":"22.22",
         "unitDescription":"CX",
         "itemDiscount":"1.00",
         "_id":"555135490d36b54016a29bbc"
      },
      {
         "productSku":"12354874523",
         "productId":"54c69859b929715017000001",
         "quantity":"1",
         "unitPrice":"22.22",
         "totalPrice":"22.22",
         "unitDescription":"CX",
         "itemDiscount":"1.00",
         "_id":"555135490d36b54016a29bbb"
      }
   ]
}]
```
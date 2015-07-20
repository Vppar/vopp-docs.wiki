This service should be used to create, retrieve, update or delete a invoice.

P.S.: You must add executeForDomain parameter when you are sending a token of a ROOT user.

###Create###
POST: [http://testlink.vopp.com.br/api/v1/invoices?token=4aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/invoices?token=4aaa2fc2ab9e97757db28)

```javascript
Request:
{
	"invoiceId": "0081845",
	"installment": "A",
	"emissionDate": "06052015",
	"dueDate": "07052015",
	"totalOriginal": "7603.50",
	"totalToReceive": "7603.50",
	"customerId": "5538057d95b96ff69a22031b"
}
```
```javascript
Response (HTTP 201):
{
     "_id":"54c7c4c5a4f6d23415000001"
}
```

###Update###
PUT: [http://testlink.vopp.com.br/api/v1/invoices/id?token=4aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/invoices/id?token=4aaa2fc2ab9e97757db28)

```javascript
Request:
{
	"invoiceId": "0081845",
	"installment": "A",
	"emissionDate": "06052015",
	"dueDate": "07052015",
	"totalOriginal": "7603.50",
	"totalToReceive": "7603.50",
	"customerId": "5538057d95b96ff69a22031b"
}
```
```javascript
Response (HTTP 200):
{
    "_id":"<id>"
}
```

###Delete###
DELETE: [http://testlink.vopp.com.br/api/v1/invoices/id?token=4aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/invoices/id?token=4aaa2fc2ab9e97757db28)

```javascript
Response (HTTP 200):
{
    "_id":"<id>"
}
```
###Retrieve###
GET: [http://testlink.vopp.com.br/api/v1/invoices/id?token=4aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/invoices/id?token=4aaa2fc2ab9e97757db28)

```javascript
Response (HTTP 200):
[{
	"invoiceId": "0081845",
	"installment": "A",
	"emissionDate": "06052015",
	"dueDate": "07052015",
	"totalOriginal": "7603.50",
	"totalToReceive": "7603.50",
	"customerId": "5538057d95b96ff69a22031b"
}]
```
This service should be used to create, retrieve, update or delete a product or a product SKU.

P.S.: You must add executeForDomain parameter when you are sending a token of a ROOT user.

###Create###
POST: [https://vopp.com.br/vopp/api/v1/product?token=4aaa2fc2ab9e97757db28](https://vopp.com.br/vopp/api/v1/product?token=4aaa2fc2ab9e97757db28)

```javascript
Request:
{
   "image":"/9j/4AAQSkZJRgABAQEAYABgAAD/4QBaRXhpZgAATU0AKgAAAAgABQMBAA",
   "title":"Biscoitos",
   "description":"Biscoito Bela Vitta",
   "skus":{
      "sku":"GDS3D23AA",
      "image":"/9j/4AAQSkZJRgABAQEAYABgAAD/4QBaRXhpZgAATU0AKgAAAAgABQMBAA",
      "option":"Canela",
      "price":"33.50",
      "active": true
   }
}
```
```javascript
Response (HTTP 201):
{
     "id":"54c7c4c5a4f6d23415000001"
}
```

###Update###
PUT: [https://vopp.com.br/vopp/api/v1/product/id?token=4aaa2fc2ab9e97757db28](https://vopp.com.br/vopp/api/v1/product/id?token=4aaa2fc2ab9e97757db28)

```javascript
Request:
{
   "image":"/9j/4AAQSkZJRgABAQEAYABgAAD/4QBaRXhpZgAATU0AKgAAAAgABQMBAA",
   "title":"Biscoitos",
   "description":"Biscoito Bela Vitta",
   "skus":{
      "sku":"GDS3D23AA",
      "image":"/9j/4AAQSkZJRgABAQEAYABgAAD/4QBaRXhpZgAATU0AKgAAAAgABQMBAA",
      "option":"Canela",
      "price":"33.50",
      "active": true
   }
}
```
```javascript
Response (HTTP 200):
{
    "id":"<id>"
}
```

###Delete###
DELETE: [https://opp.com.br/vopp/api/v1/product/id?token=4aaa2fc2ab9e97757db28](https://vopp.com.br/vopp/api/v1/product/id?token=4aaa2fc2ab9e97757db28)

```javascript
Response (HTTP 200):
{
    "id":"<id>"
}
```
###Retrieve###
GET: [https://vopp.com.br/vopp/api/v1/product/id?token=4aaa2fc2ab9e97757db28](https://vopp.com.br/vopp/api/v1/product/id?token=4aaa2fc2ab9e97757db28)

```javascript
Response (HTTP 200):
[{
   "image":"/9j/4AAQSkZJRgABAQEAYABgAAD/4QBaRXhpZgAATU0AKgAAAAgABQMBAA",
   "title":"Biscoitos",
   "description":"Biscoito Bela Vitta",
   "createDateTime":"12/12/2014 22:10:00",
   "changeDateTime":"12/12/2014 23:21:00",
   "skus":{
      "sku":"GDS3D23AA",
      "image":"/9j/4AAQSkZJRgABAQEAYABgAAD/4QBaRXhpZgAATU0AKgAAAAgABQMBAA",
      "option":"Canela",
      "price":"33.50",
      "active": true
   }
}]
```
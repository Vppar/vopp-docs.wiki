This service should be used to create, retrieve, update or delete a product or a product SKU.

P.S.: You must add executeForDomain parameter when you are sending a token of a ROOT user.

###Create###
POST: [http://testlink.vopp.com.br/api/v1/products?token=4aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/products?token=4aaa2fc2ab9e97757db28)

```javascript
Request:
{
   "image":"/9j/4AAQSkZJRgABAQEAYABgAAD/4QBaRXhpZgAATU0AKgAAAAgABQMBAA",
   "title":"Biscoitos",
   "description":"Biscoito Bela Vitta",
   "domainName":"",
   "price":"3",
   "specialPrice":"1.80",
   "futurePrice":"1.90",
   "session":"seção 1",
   "line":"linha 1",
   "sku":"1234",
   "speedoId":"CSA-123-CAV-P",
   "catalogs":"001,002,003",
   "option":"branco",
   "option2":"P",
   "imported":true,
   "brand":"Marca A",
   "stockMin":10,
   "stockMax":500,
   "stockDates":[
      {
        "date":"27072015",
        "qty":500
      },
      {
        "date":"13062015",
        "qty":700
      }
    ],
   "parentId":"54c69859b929715017000001",
   "active":"true"
}
```
```javascript
Response (HTTP 201):
{
     "id":"54c7c4c5a4f6d23415000001"
}
```

###Update###
PUT: [http://testlink.vopp.com.br/api/v1/products/id?token=4aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/products/id?token=4aaa2fc2ab9e97757db28)

```javascript
Request:
{
   "image":"/9j/4AAQSkZJRgABAQEAYABgAAD/4QBaRXhpZgAATU0AKgAAAAgABQMBAA",
   "title":"Biscoitos",
   "description":"Biscoito Bela Vitta",
   "domainName":"",
   "price":"3",
   "specialPrice":"1.80",
   "futurePrice":"1.90",
   "session":"seção 1",
   "line":"linha 1",
   "sku":"1234",
   "speedoId":"CSA-123-CAV-P",
   "catalogs":"001,002,003",
   "option":"branco",
   "option2":"P",
   "imported":true,
   "brand":"Marca A",
   "stockMin":10,
   "stockMax":500,
   "stockDates":[
      {
        "date":"27072015",
        "qty":500
      },
      {
        "date":"13062015",
        "qty":700
      }
    ],
   "parentId":"54c69859b929715017000001",
   "active":"true"
}
```
```javascript
Response (HTTP 200):
{
    "id":"<id>"
}
```

###Delete###
DELETE: [https://opp.com.br/vopp/api/v1/products/id?token=4aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/products/id?token=4aaa2fc2ab9e97757db28)

```javascript
Response (HTTP 200):
{
    "id":"<id>"
}
```
###Retrieve###
GET: [http://testlink.vopp.com.br/api/v1/products/id?token=4aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/products/id?token=4aaa2fc2ab9e97757db28)

```javascript
Response (HTTP 200):
[{
   "image":"/9j/4AAQSkZJRgABAQEAYABgAAD/4QBaRXhpZgAATU0AKgAAAAgABQMBAA",
   "title":"Biscoitos",
   "description":"Biscoito Bela Vitta",
   "domainName":"",
   "price":"3",
   "specialPrice":"1.80",
   "futurePrice":"1.90",
   "session":"seção 1",
   "line":"linha 1",
   "sku":"1234",
   "speedoId":"CSA-123-CAV-P",
   "catalogs":"001,002,003",
   "option":"branco",
   "option2":"P",
   "imported":true,
   "brand":"Marca A",
   "stockMin":10,
   "stockMax":500,
   "stockDates":[
      {
        "date":"27072015",
        "qty":500
      },
      {
        "date":"13062015",
        "qty":700
      }
    ],
   "parentId":"54c69859b929715017000001",
   "active":"true"
   "createDateTime":"12/12/2014 22:10:00",
   "changeDateTime":"12/12/2014 23:21:00"
}]
```
P.S.: On this service you can use an additional parameter [onlyParents=true]

###Retrieve by Parent Id###
GET: [http://testlink.vopp.com.br/api/v1/products/findByParentId/54c69859b929715017000001?token=4aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/products/findByParentId/54c69859b929715017000001?token=4aaa2fc2ab9e97757db28)

```javascript
Response (HTTP 200):
[{
   "image":"/9j/4AAQSkZJRgABAQEAYABgAAD/4QBaRXhpZgAATU0AKgAAAAgABQMBAA",
   "title":"Biscoitos",
   "description":"Biscoito Bela Vitta",
   "domainName":"",
   "price":"3",
   "specialPrice":"1.80",
   "futurePrice":"1.90",
   "session":"seção 1",
   "line":"linha 1",
   "sku":"1234",
   "speedoId":"CSA-123-CAV-P",
   "catalogs":"001,002,003",
   "option":"branco",
   "option2":"P",
   "imported":true,
   "brand":"Marca A",
   "stockMin":10,
   "stockMax":500,
   "stockDates":[
      {
        "date":"27072015",
        "qty":500
      },
      {
        "date":"13062015",
        "qty":700
      }
    ],
   "parentId":"54c69859b929715017000001",
   "active":"true"
   "createDateTime":"12/12/2014 22:10:00",
   "changeDateTime":"12/12/2014 23:21:00"
}]
```
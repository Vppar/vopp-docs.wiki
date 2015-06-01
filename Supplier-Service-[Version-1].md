This service should be used to create, retrieve, update or delete a supplier.

P.S.: You must add executeForDomain parameter when you are sending a token of a ROOT user.

###Create###
POST: [http://testlink.vopp.com.br/api/v1/suppliers?token=2ww5924aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/suppliers?token=2ww5924aaa2fc2ab9e97757db28)

```javascript
Request:
{ 
   "supplierName":"Valtanette de Paula",
   "cnpjOrCpf":"24512371397",   //CPF or CNPJ (Only numbers).
   "birthdate":"10101980",
   "active":"true",
   "personType":"PF",
   "stateInscription":"12345",
   "municipalInscription":"12345",
   "documentRG":"445554441",
   "addresses":[
      {
         "street":"Rua João Silva",
         "number":"123 frente",
         "complement":"APTO 111",
         "neighborhood":"Centro",
         "state":"SC",
         "city":"São José dos Campos",
         "zipCode":"12000000",
         "country":"Brasil",
         "type":"COMERCIAL",
         "main":"true"           //Define supplier main address.
      },
      {
         "street":"Rua João Silva",
         "number":"123 frente",
         "complement":"APTO 111",
         "neighborhood":"Centro",
         "state":"SC",
         "city":"São José dos Campos",
         "zipCode":"12000000",
         "country":"Brasil",
         "type":"COMERCIAL",
         "main":"false"
      }
   ],
   "emails":[
      {
         "email":"joao.sila@bol.com.br",
         "main":"true"
      },
      {
         "email":"joaosssl@gmail.com",
         "main":"false"          //Define supplier main email.
      }
   ],
   "phones":[
      {
         "number":"11111111111",
         "type":"comercial",
         "main":"true"           //Define supplier main phone.
      },
      {
         "number":"22222222222",
         "type":"residencial",
         "main":false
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
PUT: [http://testlink.vopp.com.br/api/v1/suppliers/id?token=2ww5924aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/suppliers/id?token=2ww5924aaa2fc2ab9e97757db28)

```javascript
Request:
{ 
   "supplierName":"Valtanette de Paula",
   "cnpjOrCpf":"24512371397",   //CPF or CNPJ (Only numbers).
   "birthdate":"10/10/1980",
   "active":"true",
   "personType":"PF",
   "stateInscription":"12345",
   "municipalInscription":"12345",
   "documentRG":"445554441",
   "addresses":[
      {
         "street":"Rua João Silva",
         "number":123,
         "complement":"APTO 111",
         "neighborhood":"Centro",
         "state":"SC",
         "city":"São José dos Campos",
         "zipCode":"12000000",
         "country":"Brasil",
         "type":"COMERCIAL",
         "main":true           //Define supplier main address.
      },
      {
         "street":"Rua João Silva",
         "number":123,
         "complement":"APTO 111",
         "neighborhood":"Centro",
         "state":"SC",
         "city":"São José dos Campos",
         "zipCode":"12000000",
         "country":"Brasil",
         "type":"COMERCIAL",
         "main":false
      }
   ],
   "emails":[
      {
         "email":"joao.sila@bol.com.br",
         "main":true
      },
      {
         "email":"joaosssl@gmail.com",
         "main":false          //Define supplier main email.
      }
   ],
   "phones":[
      {
         "number":"11111111111",
         "type":"comercial",
         "main":true           //Define supplier main phone.
      },
      {
         "number":"22222222222",
         "type":"residencial",
         "main":false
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
DELETE: [http://testlink.vopp.com.br/api/v1/suppliers/id?token=2ww5924aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/suppliers/id?token=2ww5924aaa2fc2ab9e97757db28)

```javascript
Response (HTTP 200):
{
    "id":"<id>"
}
```

###Retrieve###
GET: [http://testlink.vopp.com.br/api/v1/suppliers/id?token=2ww5924aaa2fc2ab9e97757db28](http://testlink.vopp.com.br/api/v1/suppliers/id?token=2ww5924aaa2fc2ab9e97757db28)

```javascript
Response (HTTP 200):
[{ 
   "id":"54c7c4c5a4f6d23415000001",
   "supplierName":"Valtanette de Paula",
   "cnpjOrCpf":"24512371397",   //CPF or CNPJ (Only numbers).
   "birthdate":"10/10/1980",
   "active":"true",
   "personType":"PF",
   "stateInscription":"12345",
   "municipalInscription":"12345",
   "documentRG":"445554441",
   "addresses":[
      {
         "street":"Rua João Silva",
         "number":123,
         "complement":"APTO 111",
         "neighborhood":"Centro",
         "state":"SC",
         "city":"São José dos Campos",
         "zipCode":"12000000",
         "country":"Brasil",
         "type":"COMERCIAL",
         "main":true           //Define supplier main address.
      },
      {
         "street":"Rua João Silva",
         "number":123,
         "complement":"APTO 111",
         "neighborhood":"Centro",
         "state":"SC",
         "city":"São José dos Campos",
         "zipCode":"12000000",
         "country":"Brasil",
         "type":"COMERCIAL",
         "main":false
      }
   ],
   "emails":[
      {
         "email":"joao.sila@bol.com.br",
         "main":true
      },
      {
         "email":"joaosssl@gmail.com",
         "main":false          //Define supplier main email.
      }
   ],
   "phones":[
      {
         "number":"11111111111",
         "type":"comercial",
         "main":true           //Define supplier main phone.
      },
      {
         "number":"22222222222",
         "type":"residencial",
         "main":false
      }
   ]
}]
```
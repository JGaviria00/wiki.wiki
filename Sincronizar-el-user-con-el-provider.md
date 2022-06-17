# Use

```http
GET /providers/mismatches/resolve HTTP/1.1 200 OK
Host: api.providers.cebroker.com
Authorization: {token}
Body: { "users": [{user id}] }
```

Verificar que todo esta bien, vamos a Robo 3t y entramos a:
``` bash
|-- .Providers
    |-- .Provider
        |-- .collection
            |-- providers
```
```js 
db.getCollection('providers').find({providerId: 62176}) 
```

Buscamos el array Users y deberia esta nuesto user id. 
### Tener en cuenta que para este ejemplo usamos los siguiente valores:

```js
UserId: 12643698
ProviderId: 62176
```

### Usar el siguiente endpoit.

```http
GET /providers/mismatches/resolve HTTP/1.1 200 OK
Host: api.providers.cebroker.com
Authorization: {token}
Body: { "users": [12643698] }
```

Verificar que todo esta bien, vamos a Robo 3t y entramos a:
``` bash
|-- .providers
    |-- .Collection
        |-- providers
```
```js 
db.getCollection('providers').find({providerId: 62176}) 
```

Buscamos el array Users y deberia esta nuesto userId en nuestro caso 12643698. 

[![hSoUog.md.png](https://iili.io/hSoUog.md.png)](https://freeimage.host/i/hSoUog)


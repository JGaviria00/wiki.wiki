# Use

```http
GET /providers/mismatches/resolve HTTP/1.1 200 OK
Host: api.providers.cebroker.com
Authorization: {token}
Body: { "users": [{user id}] }
```

Verificar que todo esta bien. 

Robo 3t
 - Providers
  - Providers
```json
   db.getCollection('providers').find({providerId: 62176})
```
   - Users
    - Deberia estar el user id que sincronizamos
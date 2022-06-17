# Use

```http
GET /providers/mismatches/resolve HTTP/1.1 200 OK
Host: api.providers.cebroker.com
Authorization: {token}
Body: { "users": [{user id}] }
```

Verificar que todo esta bien. 

 * [Robo 3t](./Robo_3t)
 * [Providers](./providers)
   * [collection](./providers/collection)
      * [providers](./providers/collection/providers)
  
      * ```js db.getCollection('providers').find({providerId: 62176}) ```
   - Users
    - Deberia estar el user id que sincronizamos
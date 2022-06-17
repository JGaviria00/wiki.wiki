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
  
 ```js db.getCollection('providers').find({providerId: 62176}) ```
   - Users
    - Deberia estar el user id que sincronizamos


$ ./tree-md .
# Project tree

.
 * [tree-md](./tree-md)
 * [dir2](./dir2)
   * [file21.ext](./dir2/file21.ext)
   * [file22.ext](./dir2/file22.ext)
   * [file23.ext](./dir2/file23.ext)
 * [dir1](./dir1)
   * [file11.ext](./dir1/file11.ext)
   * [file12.ext](./dir1/file12.ext)
 * [file_in_root.ext](./file_in_root.ext)
 * [README.md](./README.md)
 * [dir3](./dir3)
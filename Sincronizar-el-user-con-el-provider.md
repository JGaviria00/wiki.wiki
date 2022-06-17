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


``` bash
|-- .bowerrc
    |-- .jshintrc
    |-- .jshintrc2
    |-- Gruntfile.js
    |-- README.md
    |-- bower.json
    |-- karma.conf.js
    |-- package.json
    |-- app
        |-- app.js
        |-- db.js
        |-- directoryList.md
        |-- index.html
        |-- mddir.js
        |-- routing.js
        |-- server.js
        |-- _api
            |-- api.groups.js
            |-- api.posts.js
            |-- api.users.js
            |-- api.widgets.js
        |-- _components
            |-- directives
                |-- directives.module.js
```
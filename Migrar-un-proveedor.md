Para migrar el proveedor utilizamos el siguiente endpoint


```http
PATCH /v2/providers/migrate/:providerID  HTTP/1.1 200 OK
Host: api.cebroker.com
Authorization: Bearer {token}
```
NOTA: solo debemos cambiar el :providerID por el que queramos migrar. 


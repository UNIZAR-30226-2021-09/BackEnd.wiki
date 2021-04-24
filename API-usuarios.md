peticiones de los usuarios para gestionar sus amistades dentro del juego

# 🔒 Enviar petición de amistad
* URL: {{HOST}}/user/addfriend
* Method: `POST`
* JSON Body:

```
{
   "nombreUsuario":"User1",
    "nombreAmigo": "User2",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0byIsImlhdCI6MTYxNzk4OTk5NCwiZXhwIjoxNjE4MDc2Mzk0fQ.Ea8cfBPB8FxTJcDMIWAERX-BdApe94D4a5lK5Dx01mk"
}
```

* Success Response: Lista de petciones de amistad salientes 
```
[
   "User2"
]
```
# 🔒 Solicitar lista de amigos
* URL: `{{HOST}}/user/friendList`
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"user1",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzQiLCJpYXQiOjE2MTc5ODc4MDMsImV4cCI6MTYxODA3NDIwM30.HM0nU5yTtXzLvih6JXVCTlifDvKkHxwozCLt976L4Ac"
}
```
* Success Response: Lista de amigos
```
[
   "User2"
   "User3"
   "User4"
]
```
# 🔒 Aceptar solicitud de amistad
* URL: `{{HOST}}/user/accept`
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"user2",
    "nombreAmigo": "user1",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response: Nueva lista de amigos
```
[
   "User1"
]
```
# 🔒 Rechazar solicitud de amistad
* URL: `{{HOST}}/user/dismiss`
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"User2",
    "nombreAmigo": "User1",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response: Nueva lista de peticiones entrantes
```
[
   "User3",
   "User5"
]
```
# 🔒 Listado de peticiones de amistad entrantes
* URL: `{{HOST}}/user/incomingRequests`
* Method: `GET`
* JSON Body:
```
{
    "nombreUsuario":"User2",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response:
```
[
   "User1"
]
```

# 🔒 Listado de peticiones de amistad salientes
* URL: `{{HOST}}/user/incomingRequests`
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"User1",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response:
```
[
   "User2"
]
```
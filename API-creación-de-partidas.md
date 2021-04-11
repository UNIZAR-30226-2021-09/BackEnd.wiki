# 🔒 Crear partida contra la I.A
URL: `{{HOST}}/game/ia`
Method: `POST`
JSON Body:
```
{
    "nombreUsuario":"User1",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response: Información sobre la partida creada
```
{
    "_id": "6072f87e7994e1068280cadf",
    "participante1": "User1",
    "participante2": "I.A",
    "estado": "enCurso",
    "tipo": "ia",
    "barcos": [],
    "tablero": [],
    "__v": 0
}
```

# 🔒 Desafiar a un amigo a un desafío amistoso
URL: `{{HOST}}/game/friend`
Method: `POST`
JSON Body:
```
{
    "nombreUsuario":"User1",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response: Información sobre la partida creada
```
{
    "_id": "6072ax357994e1063282cdh4",
    "participante1": "User1",
    "participante2": "I.A",
    "estado": "pendiente",
    "tipo": "ia",
    "barcos": [],
    "tablero": [],
    "__v": 0
}
```

# 🔒 Listado de desafíos amistosos entrantes 
URL: `{{HOST}}/game/incomingRequests`
Method: `GET`
JSON Body:
```
{
    "nombreUsuario":"User1",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response: Listado de desafíos amistosos entrantes 
```
[
    {
        "contrincante": "User2",
        "id": "6072dcecf29347056b74829b"
    },
    {
        "contrincante": "User3",
        "id": "6072f8c07994e1068280cae0"
    }
]
```

# 🔒 Listado de desafíos amistosos salientes
URL: `{{HOST}}/game/outgoingRequests`
Method: `GET`
JSON Body:
```
{
    "nombreUsuario":"User1",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response: Listado de desafíos amistosos salientes
```
[
    {
        "contrincante": "User4",
        "id": "6072dcecf29347056b74829b"
    },
    {
        "contrincante": "User5",
        "id": "6072f8c07994e1068280cae0"
    }
]
```
# 🔒 Listado de tus partidas en Curso
URL: `{{HOST}}/game/inProgress`
Method: `GET`
JSON Body:
```
{
    "nombreUsuario":"User1",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response: Listado de desafíos amistosos salientes
```
[
    {
        "contrincante": "User3",
        "tipo": "amistoso",
        "id": "6072d8eed4cf490524b191a6"
    },
    {
        "contrincante": "User5",
        "tipo": "amistoso",
        "id": "6072ddd064900f05a00b9c68"
    },
    {
        "contrincante": "I.A",
        "tipo": "ia",
        "id": "6072df82b1626805add1aeae"
    },
    {
        "contrincante": "I.A",
        "tipo": "ia",
        "id": "6072f87e7994e1068280cadf"
    }
]
```

# 🔒 Aceptar solicitud de desafío amistoso
URL: `{{HOST}}/game/accept`
Method: `POST`
JSON Body:
```
{
    "nombreUsuario":"User1",
    "gameid":"6072ddd064900f05a00b9c68",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response: Información de la partida aceptada
```
{
    "_id": "6072ddd064900f05a00b9c68",
    "participante1": "Alberto4",
    "participante2": "Alberto5",
    "estado": "enCurso",
    "tipo": "amistoso",
    "barcos": [],
    "tablero": [],
    "__v": 0
}
```
# 🔒 Rechazar solicitud de desafío amistoso
URL: `{{HOST}}/game/accept`
Method: `POST`
JSON Body:
```
{
    "nombreUsuario":"User1",
    "gameid":"6072ddd064900f05a00b9c68",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response: 
```
Petición rechazada correctamente
```





# 🔒 Crear partida contra la I.A
* URL: `{{HOST}}/game/ia`
* Method: `POST`
* JSON Body:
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
# 🔒 Crear diretctamente una patida con un amigo
* URL: `{{HOST}}/game/newGame`
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"User1",
    "nombreAmigo": "User3"
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response: Información sobre la partida creada
```
{
    "_id": "607f1062a35c0c00f13fe628",
    "participante1": "User1",
    "participante2": "User3",
    "estado": "enCurso",
    "tipo": "amistoso",
    "barcos": [],
    "tablero": [],
    "__v": 0
}
```
# 🔒 Desafiar a un amigo a un desafío amistoso
* URL: `{{HOST}}/game/friend`
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"User1",
    "nombreAmigo": "User2"
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response: Información sobre la partida creada
```
{
    "_id": "6072ax357994e1063282cdh4",
    "participante1": "User1",
    "participante2": "User2",
    "estado": "pendiente",
    "tipo": "amistoso",
    "barcos": [],
    "tablero": [],
    "__v": 0
}
```

# 🔒 Listado de desafíos amistosos entrantes 
* URL: `{{HOST}}/game/incomingRequests`
* Method: `POST`
* JSON Body:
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
* URL: `{{HOST}}/game/outgoingRequests`
* Method: `POST`
* JSON Body:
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
* URL: `{{HOST}}/game/inProgress`
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"User1",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response: Listado de partidas en curso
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
* URL: `{{HOST}}/game/accept`
* Method: `POST`
* JSON Body:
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
* URL: `{{HOST}}/game/dismiss`
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"User1",
    "gameid":"6072ddd064900f05a00b9c68",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response: 
```
{
    Petición rechazada correctamente
}
```

# 🔒 Historial de partidas finalizadas
* URL: `{{HOST}}/game/history`
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"User1",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response: Listado de partidas finalizadas
```
[
    {
        "contrincante": "Alberto6",
        "resultado": "victoria",
        "id": "6071fefd5d5a2e0443a07988"
    },
    {
        "contrincante": "Alberto6",
        "resultado": "victoria",
        "id": "6071ff7152106204513191aa"
    },
    {
        "contrincante": "Alberto6",
        "resultado": "derrota",
        "id": "6071ff7c5a185f045f8644e7"
    },
    {
        "contrincante": "Alberto5",
        "resultado": "victoria",
        "id": "60720167401f2c04a24b8cfd"
    }
]
```

# 🔒 Crear partida a ciegas
* URL: `{{HOST}}/game/random`
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"User1",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response: Información sobre la partida creada, si ha encontrado un contrincante, te devuelve la partida creada, en caso contrario se crea una partida pendiente a que otro usuario se una
```
{
    "mensaje": "No hay nadie esperando partida, cuando aparezca un contrincante se añadira la partida a tu lista de partidas"
}
```

```
{
    "_id": "608400d4f969b90226f71e6c",
    "participante1": "User1",
    "participante2": "User2",
    "estado": "enCurso",
    "tipo": "ciegas",
    "barcos": [],
    "tablero": [],
    "__v": 0
}
```





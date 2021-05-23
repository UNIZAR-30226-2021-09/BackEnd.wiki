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
    "_id": "60a8e22e980c3c13b7a85391",
    "participante1": "User1",
    "participante2": "I.A",
    "estado": "enCurso",
    "subestado": "colocandoBarcos",
    "tipo": "ia",
    "barcos1": {
        "colocados": false,
        "barcos": []
    },
    "barcos2": {
        "colocados": true,
        "barcos": []
    },
    "tablero1": [],
    "tablero2": [],
    "__v": 0
}
```
# 🔒 Crear directamente una partida con un amigo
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
    "_id": "60a8e2ba980c3c13b7a853a8",
    "participante1": "User1",
    "participante2": "User2",
    "estado": "pendiente",
    "tipo": "amistoso",
    "barcos1": {
        "colocados": false,
        "barcos": []
    },
    "barcos2": {
        "colocados": false,
        "barcos": []
    },
    "tablero1": [],
    "tablero2": [],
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
    {
    "barcos1": {
        "colocados": false,
        "barcos": []
    },
    "barcos2": {
        "colocados": false,
        "barcos": []
    },
    "_id": "60a8e2ba980c3c13b7a853a8",
    "participante1": "User3",
    "participante2": "User1",
    "estado": "enCurso",
    "tipo": "amistoso",
    "tablero1": [],
    "tablero2": [],
    "__v": 0,
    "subestado": "colocandoBarcos"
}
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

# 🔒 Crear torneo
* URL: `{{HOST}}/game/torneo`
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario": "al42",
    "participante2": "al43",
    "participante3": "al44",
    "participante4": "al45",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiYWw0MiIsImNvbnRyYXNlbmEiOiIkMmEkMTAkOVEzcDRPSUp3OEp0di9DbjRaQ1RUdTY0aTk0dW5Zd3BjRWpYcmRha1ZyYU40YVg2Q20zbnEiLCJpYXQiOjE2MjEzNTI2MDAsImV4cCI6MTYyMTQzOTAwMH0.US5Jf5-QrGbqoBoyK1_xUzaRBW_v50chE2_TgKik3pc"
}
```
* Response:
```
{
    "mensaje": "El torneo ha comenzado. En tu lista de partidas encontrarás la partida que te toca jugar",
    "p1": "608400d4f969b90226f71e6c",
    "j1": "User1",
    "j2": "User2",
    "p2": "608400d4f969b90226f71e6d",
    "j3": "User3",
    "j4": "User4"
}
```





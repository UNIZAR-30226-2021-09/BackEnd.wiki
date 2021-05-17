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
* URL: `{{HOST}}/user/outgoingRequests`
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

# 🔒 Mostrar ranking de partidas
* URL: `{{HOST}}/user/ranking`
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"User2",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJpYXQiOjE2MTc5ODg4NDYsImV4cCI6MTYxODA3NTI0Nn0.aclK9qQIqdq5xa0XyBXkUAnOu8vePfQMA3mdbRamh1k"
}
```
* Success Response: Devuelve una lista con los 10 primeros jugadores con más puntos y tu posición en el ranking

```
{
    "ranking": [
        {
            "nombreUsuario": "User1",
            "puntos": 10,
            "partidasGanadas": 20,
            "partidasPerdidas": 10
        },
        {
            "nombreUsuario": "User2",
            "puntos": 5,
            "partidasGanadas": 10,
            "partidasPerdidas": 5
        },
        {
            "nombreUsuario": "User3",
            "puntos": 3,
            "partidasGanadas": 5,
            "partidasPerdidas": 2
        },
        {
            "nombreUsuario": "User4",
            "puntos": 2,
            "partidasGanadas": 2,
            "partidasPerdidas": 0
        },
        {
            "nombreUsuario": "User5",
            "puntos": 0,
            "partidasGanadas": 0,
            "partidasPerdidas": 0
        }
        ...
    }
    "me": {
        "nombreUsuario": "User2",
        "posicion": 2,
        "puntos": 10,
        "partidasGanadas": 0,
        "partidasPerdidas": 0
    }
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
        "id": "6072d8eed4cf490524b191a6",
        "tuTurno": "TuTurno"
    },
    {
        "contrincante": "User5",
        "tipo": "amistoso",
        "id": "6072ddd064900f05a00b9c68",
        "tuTurno": "TurnoRival"
    },
    {
        "contrincante": "I.A",
        "tipo": "ia",
        "id": "6072df82b1626805add1aeae",
        "tuTurno": "ColcandoBarcosRival"
    },
    {
        "contrincante": "I.A",
        "tipo": "ia",
        "id": "6072f87e7994e1068280cadf",
        "tuTurno": "ColocandoBarcosRival"
    }
]
```

# 🔒 Información sobre mí
* URL: `{{HOST}}/user/me`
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
{
    "nombreUsuario": "User1",
    "amigos": [],
    "puntos": 10,
    "partidasGanadas": 0,
    "partidasPerdidas": 0,
    "torneosGanados": 0
}
```


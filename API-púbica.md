peticiones públicas

#  Login
* URL: `{{HOST}}/login
* Method: `POST`
* JSON Body:

```
{
   "nombreUsuario":"User1",
    "contrasena": "123456"
}
```

* Success Response: Información del usuario
```
{
    "nombreUsuario": "User1",
    "email": "email5@gmail.com",
    "amigos": [
        "Alberto4"
    ],
    "solicitudesEntrantes": [],
    "solicitudesSalientes": [],
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzUiLCJjb250cmFzZW5hIjoiJDJhJDEwJGJaZGJyM0JwWXY5TGsya2NKVmE3Q094bnlDUXdXNjE1RGlDTTdoc0xlS3lGQXFzTWZJS0xDIiwiaWF0IjoxNjE4MTQ4MzkyLCJleHAiOjE2MTgyMzQ3OTJ9.4Sl6iunBDmWGyFiFRcOyGXeRPK6o916ejhUFAPPrLXw",
    "historial": [
        {
            "contrincante": "User2",
            "resultado": "derrota",
            "id": "6072014c401f2c04a24b8cfc"
        },
        {
            "contrincante": "I.A",
            "resultado": "derrota",
            "id": "60720167401f2c04a24b8cfd"
        },
        {
            "contrincante": "User3",
            "resultado": "derrota",
            "id": "6072d39ffd774904b0683189"
        }
    ]
}
```

#  Registrar usuario
* URL: `{{HOST}}/signin}`
* Method: `POST`
* JSON Body:
```
{
    "email":"email6@gmail.com",
    "nombreUsuario":"User6",
    "contrasena":"123456"
}
```
* Success Response: Información del usuario creado
```
{
    "dataUser": {
        "nombreUsuario": "User6",
        "email": "email6@gmail.com",
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzYiLCJjb250cmFzZW5hIjoiJDJhJDEwJHVSb05mL2RwdmkuaFQuL0FHWjFab092dVZoRG1zVFh0VU1MNGZWb1haTU5Jb3RSUEt1cVUuIiwiaWF0IjoxNjE4MDYzMjczLCJleHAiOjE2MTgxNDk2NzN9.gDYERxJ7Hf_dxLap3Y-qt5d939UqMMOIe0ceX4-Wq7c",
        "expiresIn": 86400
    }
}
```

#  Perfil público de un usuario
* URL: `{{HOST}}/profile
* Method: `POST`
* JSON Body:

```
{
   "nombreUsuario":"User2"
}
```
* Success Response: Información del usuario creado
```
{
    "nombreUsuario": "User2",
    "email": "email5@gmail.com",
    "puntos": 5,
    "partidasGanadas": 0,
    "partidasPerdidas": 0,
    "torneosGanados": 0,
    "posicion": 2,
}
```

# 🔒 Mostrar estadisticas de final de partida
* URL: {{HOST}}/match/infoPartida
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"User1",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiVXNlcjEiLCJjb250cmFzZW5hIjoiJDJhJDEwJFR6N3RKdHdMQU5mZWE4MlFtVDJ3YmUwM1FYRE9IS24vV0JvTHRrRzRkeC8uVWJ3ZTBOdmdDIiwiaWF0IjoxNjIxMTAzNTIxLCJleHAiOjE2MjExODk5MjF9.nUCAkwi0ineo_tn6XLBmFiWiqRr2R8utQLbkUwr4DAc",
    "gameid":"60a0dc862a63a30b7416fecd"
}
```
* Success Response:
```
{
    "infoPartida": {
        "ganador": true,
        "puntos": 0,
        "disparosRealizados": 23,
        "barcosDestruidos": 5,
        "disparosAcertados": 17
    }
}
```
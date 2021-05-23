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

# 🔒 Mostrar estadisticas de final de partida de una partida
* URL: {{HOST}}/match/infoPartida
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"User1"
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

# 🔒 Historial de partidas finalizadas de un usuario
* URL: `{{HOST}}/game/history`
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"User1"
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

# 🔒 Coger tablero de una partida finalizada
* URL: {{HOST}}/match/cogerTablero
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"User1",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiVXNlcjEiLCJjb250cmFzZW5hIjoiJDJhJDEwJFR6N3RKdHdMQU5mZWE4MlFtVDJ3YmUwM1FYRE9IS24vV0JvTHRrRzRkeC8uVWJ3ZTBOdmdDIiwiaWF0IjoxNjIxMTAzNTIxLCJleHAiOjE2MjExODk5MjF9.nUCAkwi0ineo_tn6XLBmFiWiqRr2R8utQLbkUwr4DAc",
    "gameid":"60a0dc862a63a30b7416fecd"
}
```
* Success Response: Tu tablero (los disparos del rival),tus barcos, los disparos realizados por ti e información sobre los barcos hundidos del rival
* Campos: "tuTablero","tusBarcos","disparos","barcosHundidosRival"
```
{
    "tuTablero": [
        {
            "casilla": {
                "fila": 0,
                "columna": 1,
                "estado": "acierto"
            },
            "_id": "60a0dcdc2a63a30b7416ff3c"
        },
        {
            "casilla": {
                "fila": 0,
                "columna": 2,
                "estado": "acierto"
            },
            "_id": "60a0dd944415110b9e79f995"
        }
    ],
    "tusBarcos": [
        {
            "_id": "60a0dcb32a63a30b7416fefa",
            "tipo": "portaaviones",
            "estado": "sano",
            "restantes": 5,
            "coordenadas": [
                {
                    "_id": "60a0dcb32a63a30b7416fefb",
                    "fila": 0,
                    "columna": 0
                },
                {
                    "_id": "60a0dcb32a63a30b7416fefc",
                    "fila": 0,
                    "columna": 1
                },
                {
                    "_id": "60a0dcb32a63a30b7416fefd",
                    "fila": 0,
                    "columna": 2
                },
                {
                    "_id": "60a0dcb32a63a30b7416fefe",
                    "fila": 0,
                    "columna": 3
                },
                {
                    "_id": "60a0dcb32a63a30b7416feff",
                    "fila": 0,
                    "columna": 4
                }
            ]
        },
        {
            "_id": "60a0dcb32a63a30b7416ff00",
            "tipo": "buque",
            "estado": "sano",
            "restantes": 4,
            "coordenadas": [
                {
                    "_id": "60a0dcb32a63a30b7416ff01",
                    "fila": 2,
                    "columna": 0
                },
                {
                    "_id": "60a0dcb32a63a30b7416ff02",
                    "fila": 2,
                    "columna": 1
                },
                {
                    "_id": "60a0dcb32a63a30b7416ff03",
                    "fila": 2,
                    "columna": 2
                },
                {
                    "_id": "60a0dcb32a63a30b7416ff04",
                    "fila": 2,
                    "columna": 3
                }
            ]
        },
        {
            "_id": "60a0dcb32a63a30b7416ff05",
            "tipo": "submarino1",
            "estado": "sano",
            "restantes": 3,
            "coordenadas": [
                {
                    "_id": "60a0dcb32a63a30b7416ff06",
                    "fila": 4,
                    "columna": 0
                },
                {
                    "_id": "60a0dcb32a63a30b7416ff07",
                    "fila": 4,
                    "columna": 1
                },
                {
                    "_id": "60a0dcb32a63a30b7416ff08",
                    "fila": 4,
                    "columna": 2
                }
            ]
        },
        {
            "_id": "60a0dcb32a63a30b7416ff09",
            "tipo": "submarino2",
            "estado": "sano",
            "restantes": 3,
            "coordenadas": [
                {
                    "_id": "60a0dcb32a63a30b7416ff0a",
                    "fila": 6,
                    "columna": 0
                },
                {
                    "_id": "60a0dcb32a63a30b7416ff0b",
                    "fila": 6,
                    "columna": 1
                },
                {
                    "_id": "60a0dcb32a63a30b7416ff0c",
                    "fila": 6,
                    "columna": 2
                }
            ]
        },
        {
            "_id": "60a0dcb32a63a30b7416ff0d",
            "tipo": "crucero",
            "estado": "sano",
            "restantes": 2,
            "coordenadas": [
                {
                    "_id": "60a0dcb32a63a30b7416ff0e",
                    "fila": 8,
                    "columna": 0
                },
                {
                    "_id": "60a0dcb32a63a30b7416ff0f",
                    "fila": 8,
                    "columna": 1
                }
            ]
        }
    ],
    "disparos": [
        {
            "casilla": {
                "fila": 0,
                "columna": 1,
                "estado": "acierto"
            },
            "_id": "60a0dcdc2a63a30b7416ff3c"
        },
        {
            "casilla": {
                "fila": 0,
                "columna": 2,
                "estado": "acierto"
            },
            "_id": "60a0dd944415110b9e79f995"
        },
        {
            "casilla": {
                "fila": 0,
                "columna": 3,
                "estado": "acierto"
            },
            "_id": "60a0dd984415110b9e79f9c4"
        },
        {
            "casilla": {
                "fila": 0,
                "columna": 4,
                "estado": "acierto"
            },
            "_id": "60a0dd9b4415110b9e79f9f4"
        },
        {
            "casilla": {
                "fila": 0,
                "columna": 5,
                "estado": "fallo"
            },
            "_id": "60a0dd9d4415110b9e79fa25"
        },
        {
            "casilla": {
                "fila": 0,
                "columna": 7,
                "estado": "fallo"
            },
            "_id": "60a0dda54415110b9e79fa8a"
        },
        {
            "casilla": {
                "fila": 0,
                "columna": 0,
                "estado": "acierto"
            },
            "_id": "60a0ddb54415110b9e79fabe"
        },
        {
            "casilla": {
                "fila": 2,
                "columna": 0,
                "estado": "acierto"
            },
            "_id": "60a0ddc9049cbf0bca1feea6"
        }
    ],
    "barcosHundidosRival": [
        {
            "_id": "60a0dca92a63a30b7416fece",
            "tipo": "portaaviones",
            "estado": "hundido",
            "restantes": 0,
            "coordenadas": [
                {
                    "_id": "60a0dca92a63a30b7416fecf",
                    "fila": 0,
                    "columna": 0
                },
                {
                    "_id": "60a0dca92a63a30b7416fed0",
                    "fila": 0,
                    "columna": 1
                },
                {
                    "_id": "60a0dca92a63a30b7416fed1",
                    "fila": 0,
                    "columna": 2
                },
                {
                    "_id": "60a0dca92a63a30b7416fed2",
                    "fila": 0,
                    "columna": 3
                },
                {
                    "_id": "60a0dca92a63a30b7416fed3",
                    "fila": 0,
                    "columna": 4
                }
            ]
        }
    ]
}
```

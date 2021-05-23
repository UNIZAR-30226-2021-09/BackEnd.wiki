peticiones de la lógica del juego

# 🔒 Colocar barcos en el tablero
* URL: {{HOST}}/match/colocarBarcos
* Method: `POST`
* JSON Body:

```
{
    "nombreUsuario": "User2",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiVXNlcjIiLCJjb250cmFzZW5hIjoiJDJhJDEwJEE5QWl0UkdGODh5YWRFMWFnTXlweC5rZzFDZlBUbXp4WWZGOTUzb25qTGNtejM4NmxsMXZxIiwiaWF0IjoxNjIxMTMxODUzLCJleHAiOjE2MjEyMTgyNTN9.c_r6-fWIs13qNmUrcd2u1N6Lypw0SDxjxe2c12yer5o",
    "gameid":"60a087b125ce3a0b3dfaac20",
    "portaaviones":{
        "posicion":{
            "fila":0,
            "columna":0
        },
        "direccion": "horizontal"
        },
    "buque":{
        "posicion":{
            "fila":2,
            "columna":0
        },
        "direccion": "horizontal"
        },
    "submarino1":{
        "posicion":{
            "fila":4,
            "columna":0
        },
        "direccion": "horizontal"
        },
    "submarino2":{
        "posicion":{
            "fila":6,
            "columna":7
        },
        "direccion": "vertical"
        },
    "crucero":{
        "posicion":{
            "fila":8,
            "columna":0
        },
        "direccion": "horizontal"
        }
}
```
* Success Response:

```
{
    "turno": "ColocarBarcosRival",
    "barcos":[
        {
        "tipo": "portaaviones",
        "estado": "sano",
        "restantes": 5,
        "coordenadas": [
            {
                "fila": 0,
                "columna": 0
            },
            {
                "fila": 0,
                "columna": 1
            },
            {
                "fila": 0,
                "columna": 2
            },
            {
                "fila": 0,
                "columna": 3
            },
            {
                "fila": 0,
                "columna": 4
            }
        ]
    },
    {
        "tipo": "buque",
        "estado": "sano",
        "restantes": 4,
        "coordenadas": [
            {
                "fila": 2,
                "columna": 0
            },
            {
                "fila": 2,
                "columna": 1
            },
            {
                "fila": 2,
                "columna": 2
            },
            {
                "fila": 2,
                "columna": 3
            }
        ]
    },
    {
        "tipo": "submarino1",
        "estado": "sano",
        "restantes": 3,
        "coordenadas": [
            {
                "fila": 4,
                "columna": 0
            },
            {
                "fila": 4,
                "columna": 1
            },
            {
                "fila": 4,
                "columna": 2
            }
        ]
    },
    {
        "tipo": "submarino2",
        "estado": "sano",
        "restantes": 3,
        "coordenadas": [
            {
                "fila": 6,
                "columna": 7
            },
            {
                "fila": 7,
                "columna": 7
            },
            {
                "fila": 8,
                "columna": 7
            }
        ]
    },
    {
        "tipo": "crucero",
        "estado": "sano",
        "restantes": 2,
        "coordenadas": [
            {
                "fila": 8,
                "columna": 0
            },
            {
                "fila": 8,
                "columna": 1
            }
        ]
    }
    ]
}
```
# 🔒 Realizar un movimiento
* URL: {{HOST}}/match/movimiento
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"User1",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiVXNlcjEiLCJjb250cmFzZW5hIjoiJDJhJDEwJFR6N3RKdHdMQU5mZWE4MlFtVDJ3YmUwM1FYRE9IS24vV0JvTHRrRzRkeC8uVWJ3ZTBOdmdDIiwiaWF0IjoxNjIxMTAzNTIxLCJleHAiOjE2MjExODk5MjF9.nUCAkwi0ineo_tn6XLBmFiWiqRr2R8utQLbkUwr4DAc",
    "gameid":"60a087b125ce3a0b3dfaac20",
    "fila":8,
    "columna":1
}
```
* Success Response: has fallado el disparo
```
{
    "disparo":"fallo",
    "fin":false                         
}
```
* Success Response: has tocado un barco
```
{
    "disparo":"tocado",
    "fin":false                               
}
```
* Success Response: has hundido un barco
```
{
    "disparo": "hundido",
    "barco": {
        "_id": "60a087f025ce3a0b3dfaac60",
        "tipo": "crucero",
        "estado": "hundido",
        "restantes": 0,
        "coordenadas": [
            {
                "_id": "60a087f025ce3a0b3dfaac61",
                "fila": 8,
                "columna": 0
            },
            {
                "_id": "60a087f025ce3a0b3dfaac62",
                "fila": 8,
                "columna": 1
            }
        ]
    },
    "fin": false
}
```
* Success Response: Has hundido un barco. Todos los barcos del rival han sido hundidos, ganas la partida
```
{
    "disparo": "hundido",
    "barco": {
        "_id": "60a087f025ce3a0b3dfaac60",
        "tipo": "crucero",
        "estado": "hundido",
        "restantes": 0,
        "coordenadas": [
            {
                "_id": "60a087f025ce3a0b3dfaac61",
                "fila": 8,
                "columna": 0
            },
            {
                "_id": "60a087f025ce3a0b3dfaac62",
                "fila": 8,
                "columna": 1
            }
        ]
    },
    "fin": true,
    "infoPartida": {
        "ganador": true,
        "puntos": 20,
        "disparosRealizados": 23,
        "barcosDestruidos": 5,
        "disparosAcertados": 17,
        "torneo":"no"
    }
}
```
```
* Success Response: Has hundido un barco. Todos los barcos del rival han sido hundidos, ganas la partida y es semifinal
```
{
    "disparo": "hundido",
    "barco": {
        "_id": "60a087f025ce3a0b3dfaac60",
        "tipo": "crucero",
        "estado": "hundido",
        "restantes": 0,
        "coordenadas": [
            {
                "_id": "60a087f025ce3a0b3dfaac61",
                "fila": 8,
                "columna": 0
            },
            {
                "_id": "60a087f025ce3a0b3dfaac62",
                "fila": 8,
                "columna": 1
            }
        ]
    },
    "fin": true,
    "infoPartida": {
        "ganador": true,
        "puntos": 20,
        "disparosRealizados": 23,
        "barcosDestruidos": 5,
        "disparosAcertados": 17,
        "torneo":"semifinal"
    }
}
```

* Success Response: Has fallado, y la IA realiza su movimiento y falla
```
{
    "disparo": "fallo",
    "fin": false,
    "movimientoIA": [
        {
            "fila": 8,
            "columna": 8,
            "estado": "fallo",
            "fin": false
        }
    ]
}
```
* Success Response: Has fallado, y la IA realiza su movimiento y te acierta
```
{
    "disparo": "fallo",
    "fin": false,
    "movimientoIA": [
        {
            "fila": 0,
            "columna": 0,
            "estado": "tocado",
            "fin": false
        },
        {
            "fila": 0,
            "columna": 1,
            "estado": "tocado",
            "fin": false
        },
        {
            "fila": 0,
            "columna": 2,
            "estado": "tocado",
            "fin": false
        },
        {
            "fila": 0,
            "columna": 3,
            "estado": "tocado",
            "fin": false
        },
        {
            "fila": 0,
            "columna": 4,
            "estado": "hundido",
            "fin": false
        },
        {
            "fila": 1,
            "columna": 2,
            "estado": "fallo",
            "fin": false
        }
    ]
}
```
* Success Response: Has fallado, y la IA realiza su movimiento y te gana
```
{
    "disparo": "fallo",
    "fin": true,
    "infoPartida": {
        "ganador": false,
        "puntos": 0,
        "disparosRealizados": 55,
        "barcosDestruidos": 3,
        "disparosAcertados": 12
    },
    "movimientoIA": [
        {
            "fila": 2,
            "columna": 3,
            "estado": "tocado",
            "fin": false
        },
        {
            "fila": 2,
            "columna": 2,
            "estado": "tocado",
            "fin": false
        },
        {
            "fila": 2,
            "columna": 1,
            "estado": "tocado",
            "fin": false
        },
        {
            "fila": 2,
            "columna": 0,
            "estado": "hundido",
            "fin": true
        }
    ]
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

# 🔒 Coger tablero de una partida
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

# 🔒 Rendirse de una partida
* URL: {{HOST}}/match/rendirse
* Method: `POST`
* JSON Body:
```
{
    "nombreUsuario":"User3",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiVXNlcjMiLCJjb250cmFzZW5hIjoiJDJhJDEwJHNvSmFZQW1oUHgxY0JQZ0htNURpMXVmV01sRmh2OENqQ2JwNjNtUjhKNU9VLjlBcmRWZ0dPIiwiaWF0IjoxNjIxNjM1NTQ4LCJleHAiOjE2MjE3MjE5NDh9.6pQan2D9N00NIUqUS8W0xD0nuWU122YH7ACDfG_Q7sM",
    "gameid":"60a92861359cb91494acfb03"
}
```
* Success Response:
```
{
    "infoPartida": {
        "ganador": false,
        "puntos": 0,
        "disparosRealizados": 30,
        "barcosDestruidos": 1,
        "disparosAcertados": 5
    }
}
```
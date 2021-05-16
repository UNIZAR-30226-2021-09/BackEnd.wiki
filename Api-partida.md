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
[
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
        "barcosDestuidos": 5,
        "disparosAcertados": 17
    }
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
        "barcosDestuidos": 5,
        "disparosAcertados": 17
    }
}
```


peticiones públicas

#  Login
* URL: `{{HOST}}/login
* Method: `POST`
* JSON Body:

```
{
   "nombreUsuario":"User1",
    "nombreAmigo": "User2",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0byIsImlhdCI6MTYxNzk4OTk5NCwiZXhwIjoxNjE4MDc2Mzk0fQ.Ea8cfBPB8FxTJcDMIWAERX-BdApe94D4a5lK5Dx01mk"
}
```

* Success Response:
```
{
    "dataUser": {
        "nombreUsuario": "user",
        "email": "email@gmail.com",
        "amigos": [],
        "solicitudesEntrantes": [],
        "solicitudesSalientes": [],
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzIiLCJjb250cmFzZW5hIjoiJDJhJDEwJGoxcEpCcmJ4YXVXUFJaQnY1QWVlZU9oOGdEelUxaFEyL2prQ3RnczZ5ZEFsczlWM2UxbEEyIiwiaWF0IjoxNjE4MDYzMTc2LCJleHAiOjE2MTgxNDk1NzZ9.ocMj58TALnP1apKwQsGCIbT3PVDbqCAaLIPRNT6r7sM",
        "expiresIn": 86400
    }
}
```

#  Registrar usuario
* URL: `{{HOST}}/register}`
* Method: `POST`
* JSON Body:
```
{
    "email":"email6@gmail.com",
    "nombreUsuario":"user6",
    "contrasena":"123456"
}
```
* Success Response:
```
{
    "dataUser": {
        "nombreUsuario": "Alberto6",
        "email": "email6@gmail.com",
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJub21icmVVc3VhcmlvIjoiQWxiZXJ0bzYiLCJjb250cmFzZW5hIjoiJDJhJDEwJHVSb05mL2RwdmkuaFQuL0FHWjFab092dVZoRG1zVFh0VU1MNGZWb1haTU5Jb3RSUEt1cVUuIiwiaWF0IjoxNjE4MDYzMjczLCJleHAiOjE2MTgxNDk2NzN9.gDYERxJ7Hf_dxLap3Y-qt5d939UqMMOIe0ceX4-Wq7c",
        "expiresIn": 86400
    }
}
```
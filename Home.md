Bienvenido a la wiki del Backend del protyecto!

En las distintas páginas de la wiki encontrarás la documentación de la API Rest relacionada con la manera de realizar las peticiones.

# ¿Qué peticiones se pueden realizar?
* Autentificación: crear un usuario, iniciar sesión
User: Información de usuarios y gestión de lista de amigos
Game: Creación de partidas

# ¿Cómo realizar las peticiones?
Las peticiones POST, GET, PUT o DELETE se deben realizar con el formato especificando, estableciendo como URL base, por defecto, la siguiente:

`
{{HOST}} = https://proyecto-software-09.herokuapp.com
`
# Autentificación y JWT
Las peticiones que contengan el emoticono 🔒 deberán estar acompañadas del JSON web token que se proporciona al iniciar sesión.
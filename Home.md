Bienvenido a la wiki del Backend del protyecto!

En las distintas páginas de la wiki encontrarás la documentación de la API Rest relacionada con la manera de realizar las peticiones.

# ¿Qué peticiones se pueden realizar?
* Autentificación: crear un usuario, iniciar sesión
Usuarios: obtener información de usuario, listar amigos, enviar petición de amistad, aceptar petición de amistad, rechazar petición de amistad

# ¿Cómo realizar las peticiones?
Las peticiones POST, GET, PUT o DELETE se deben realizar con el formato especificando, estableciendo como URL base, por defecto, la siguiente:

`
{{HOST}} = http://localhost:3000
`
# Autentificación y JWT
Las peticiones que contengan el emoticono 🔒 deberán estar acompañadas del JSON web token que se proporciona al iniciar sesión.
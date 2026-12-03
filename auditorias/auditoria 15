Bitácora de la Sesión 15 — Autenticación Stateless con JSON Web Tokens (JWT)

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu flujo JWT se verá así.

La API implementó correctamente autenticación Stateless mediante JSON Web Tokens (JWT). Después de autenticarse, el usuario recibió un token firmado digitalmente que pudo utilizar para acceder a recursos protegidos. Los tokens alterados o ausentes fueron rechazados con HTTP 401.

Plain Text
POST /login
 
{
"username": "ismael",
"password": "MiPassword123"
}
 
HTTP 200 OK
 
{
"access_token": "eyJhbGciOiJIUzI1NiIs...",
"token_type": "bearer"
}
 
------------------------------------------------
 
GET /profile
 
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
 
HTTP 200 OK
 
{
"username": "ismael",
"role": "user"
}
 
------------------------------------------------
 
GET /profile
 
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...ALTERADO
 
HTTP 401 Unauthorized
 
{
"error": {
"code": 401,
"message": "Token inválido"
}
}
 
------------------------------------------------
 
GET /profile
 
(Sin encabezado Authorization)
 
HTTP 401 Unauthorized
 
{
"error": {
"code": 401,
"message": "No autenticado"
}
}
2. Criterios de aceptación
 El login emite un token → HTTP 200
 El token válido abre el perfil → HTTP 200
 Un token alterado es rechazado → HTTP 401
 Sin token no hay acceso → HTTP 401
 Se usa una librería JWT
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST utilizando FastAPI, autenticación JWT y autorización basada en tokens Bearer.
Rol	La IA actuó como especialista en seguridad web, autenticación y diseño de APIs REST seguras.
Especificación	Implementar autenticación Stateless mediante JWT, emisión de tokens firmados, validación de credenciales y protección de endpoints privados.
Output	API con autenticación basada en tokens JWT, respuestas JSON consistentes y protección de recursos mediante autorización Bearer.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI y seguridad web.
 
Implementa autenticación Stateless utilizando JWT.
 
Requisitos:
- Crear un endpoint POST /login.
- Emitir un JWT después de validar credenciales.
- Crear un endpoint GET /profile protegido.
- Utilizar Authorization: Bearer <token>.
- Validar firma y contenido del token.
- Rechazar tokens inválidos o modificados.
- Rechazar solicitudes sin token.
- Utilizar una librería JWT oficial.
- Responder con códigos HTTP adecuados.
 
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí una arquitectura basada en autenticación JWT porque permite que el servidor no tenga que almacenar sesiones activas. Cada token contiene la información necesaria para identificar al usuario y puede validarse mediante una firma criptográfica, lo que mejora la escalabilidad de la aplicación.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé la presencia del encabezado Authorization, el formato Bearer, la validez del token y la autenticación del usuario. La lógica de negocio quedó encargada únicamente de proporcionar los datos del perfil y gestionar los recursos protegidos.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría tiempos de expiración configurables, refresh tokens, revocación de credenciales, manejo de roles y permisos, almacenamiento seguro de secretos mediante variables de entorno y autenticación multifactor para entornos productivos.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema ocurrió cuando el endpoint protegido aceptaba tokens mal formados debido a una validación incompleta de la firma. Esto permitía que algunos tokens alterados fueran procesados incorrectamente.

¿Qué aprendiste al corregirlo?

Aprendí que la seguridad de JWT depende no solo de emitir el token, sino de verificar correctamente su firma, integridad y vigencia en cada solicitud. También comprendí la diferencia fundamental entre autenticación basada en sesiones y autenticación basada en tokens.

¿Qué harías distinto la próxima vez?

Definiría desde el inicio una estrategia completa de autenticación incluyendo expiración, renovación y revocación de tokens. Además, implementaría pruebas automatizadas específicas para escenarios de seguridad y autorización.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion15.html
Firma digital: ismaelxool23
Conclusión de la sesión

En esta sesión comprendí el funcionamiento de la autenticación Stateless mediante JSON Web Tokens (JWT). Aprendí cómo generar tokens firmados después de una autenticación exitosa, cómo proteger endpoints utilizando el esquema Bearer y cómo validar la autenticidad de los tokens en cada solicitud. Asimismo, identifiqué las diferencias entre los modelos Stateful y Stateless, observando que JWT facilita la escalabilidad al eliminar la necesidad de almacenar sesiones en el servidor. Estos conocimientos constituyen una base fundamental para el desarrollo de APIs modernas y seguras.

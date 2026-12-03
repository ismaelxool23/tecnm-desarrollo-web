Bitácora de la Sesión 13 — Manejo de Sesiones Stateful vs Stateless Tokens

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: 23531063
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu flujo de sesión se verá así.

La API implementó correctamente un esquema de autenticación basado en sesiones stateful utilizando cookies HttpOnly. El usuario pudo iniciar sesión, acceder a recursos protegidos mediante la cookie de sesión y cerrar sesión correctamente. Después del cierre de sesión, el acceso al perfil fue bloqueado con el código HTTP correspondiente.

Plain Text
POST /login
 
{
"username": "admin",
"password": "1234"
}
 
HTTP 200 OK
 
Set-Cookie:
session_id=abc123xyz;
HttpOnly;
Path=/;
SameSite=Lax
 
{
"message": "Login exitoso"
}
 
GET /profile
 
Cookie:
session_id=abc123xyz
 
HTTP 200 OK
 
{
"username": "admin",
"role": "user"
}
 
POST /logout
 
Cookie:
session_id=abc123xyz
 
HTTP 204 No Content
 
GET /profile
 
Cookie:
session_id=abc123xyz
 
HTTP 401 Unauthorized
 
{
"error": {
"code": 401,
"message": "Sesión no válida o expirada"
}
}
2. Criterios de aceptación
 Login correcto y cookie HttpOnly → HTTP 200
 El perfil se obtiene con la cookie → HTTP 200
 El logout cierra la sesión → HTTP 204
 Después del logout el perfil es 401 → HTTP 401
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST en FastAPI implementando mecanismos de autenticación mediante sesiones y cookies seguras.
Rol	La IA actuó como arquitecto de aplicaciones web y especialista en autenticación y gestión de sesiones.
Especificación	Implementar login, acceso a recursos protegidos y logout utilizando cookies HttpOnly para gestionar el estado de autenticación del usuario.
Output	API con autenticación funcional, protección de rutas y control adecuado del ciclo de vida de las sesiones.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI.
 
Implementa un sistema básico de autenticación basado en sesiones.
 
Requisitos:
- Crear un endpoint POST /login.
- Crear un endpoint GET /profile protegido.
- Crear un endpoint POST /logout.
- Utilizar cookies HttpOnly.
- Mantener sesiones activas en memoria.
- Bloquear el acceso a usuarios no autenticados.
- Devolver códigos HTTP apropiados.
- Responder siempre en formato JSON.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí una arquitectura basada en sesiones stateful almacenadas en memoria porque permite comprender claramente cómo funciona la autenticación tradicional en aplicaciones web. El servidor mantiene el estado de las sesiones y valida cada solicitud utilizando un identificador asociado a una cookie HttpOnly.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé la existencia de credenciales, la presencia de la cookie de sesión y la autenticación del usuario antes de permitir el acceso a recursos protegidos. La lógica de negocio se encargó de crear, consultar y eliminar sesiones activas.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría autenticación stateless mediante JWT, expiración configurable de tokens, renovación automática (refresh tokens), almacenamiento persistente de sesiones y mecanismos adicionales como roles y permisos para mejorar la seguridad y escalabilidad.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema apareció durante la prueba de logout. La sesión se eliminaba correctamente del almacenamiento interno, pero la cookie permanecía en el navegador y seguía enviándose en solicitudes posteriores.

¿Qué aprendiste al corregirlo?

Aprendí que cerrar una sesión implica tanto invalidar la información almacenada en el servidor como eliminar o invalidar la cookie asociada en el cliente. Ambos elementos deben gestionarse correctamente para garantizar la seguridad.

¿Qué harías distinto la próxima vez?

Diseñaría desde el principio una estrategia completa de autenticación considerando expiración de sesiones, recuperación de acceso y distintos mecanismos de autorización. También documentaría claramente las diferencias entre modelos stateful y stateless.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion13.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí las diferencias fundamentales entre los modelos Stateful y Stateless para la gestión de autenticación. Aprendí cómo las sesiones stateful mantienen información en el servidor mediante identificadores almacenados en cookies HttpOnly y cómo esto permite controlar el acceso a recursos protegidos. También identifiqué las ventajas y limitaciones de este enfoque frente a las alternativas basadas en tokens, conocimientos que servirán como base para implementar mecanismos de autenticación más avanzados en futuras aplicaciones web.

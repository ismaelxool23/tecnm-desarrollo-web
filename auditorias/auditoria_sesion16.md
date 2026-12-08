Bitácora de la Sesión 16 — OAuth2 Password Flow y Header Authorization Bearer

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu OAuth2 Password Flow se verá así.

La API implementó correctamente el flujo OAuth2 Password Flow proporcionado por FastAPI. Los usuarios pudieron autenticarse mediante un formulario de credenciales, recibir un token de acceso y utilizarlo mediante el encabezado Authorization: Bearer. Los intentos de acceso sin token o con esquemas incorrectos fueron rechazados con HTTP 401.

Plain Text
POST /token
 
Content-Type: application/x-www-form-urlencoded
 
username=ismael
password=MiPassword123
 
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
 
(sin Authorization)
 
HTTP 401 Unauthorized
 
WWW-Authenticate: Bearer
 
{
"detail": "Not authenticated"
}
 
------------------------------------------------
 
GET /profile
 
Authorization: Basic abc123
 
HTTP 401 Unauthorized
 
WWW-Authenticate: Bearer
 
{
"detail": "Invalid authentication credentials"
}
2. Criterios de aceptación
 El formulario de login emite token → HTTP 200
 El token Bearer abre el perfil → HTTP 200
 Sin token se responde 401 con WWW-Authenticate → HTTP 401
 Un esquema distinto se rechaza → HTTP 401
 Se usa el flujo OAuth2 de FastAPI
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST en FastAPI utilizando OAuth2 Password Flow para autenticación basada en tokens Bearer.
Rol	La IA actuó como especialista en seguridad web, autenticación OAuth2 y diseño de APIs REST seguras.
Especificación	Implementar el flujo OAuth2 Password Flow mediante OAuth2PasswordBearer y OAuth2PasswordRequestForm para emitir y validar tokens de acceso.
Output	API protegida mediante OAuth2, compatible con Swagger/OpenAPI y autenticación Bearer estándar.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI y OAuth2.
 
Implementa autenticación mediante OAuth2 Password Flow.
 
Requisitos:
- Utilizar OAuth2PasswordBearer.
- Utilizar OAuth2PasswordRequestForm.
- Crear el endpoint POST /token.
- Emitir un token de acceso.
- Proteger el endpoint GET /profile.
- Utilizar el encabezado Authorization: Bearer.
- Responder con WWW-Authenticate: Bearer cuando la autenticación falle.
- Mantener compatibilidad con Swagger UI.
- Devolver códigos HTTP apropiados.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí utilizar el mecanismo OAuth2 integrado en FastAPI porque sigue estándares ampliamente utilizados en el desarrollo moderno de APIs. Además, se integra automáticamente con OpenAPI y Swagger UI, permitiendo probar los endpoints protegidos desde la documentación interactiva.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé la presencia del encabezado Authorization, el esquema Bearer, la estructura del token y la identidad del usuario autenticado. La lógica de negocio permaneció enfocada en proporcionar acceso a los recursos correspondientes según la identidad validada.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Añadiría expiración configurable de tokens, refresh tokens, gestión de permisos basada en roles (RBAC), revocación de credenciales y almacenamiento seguro de claves mediante variables de entorno o servicios de secretos.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer error ocurrió porque el endpoint de autenticación aceptaba datos JSON en lugar de utilizar el formulario requerido por OAuth2 Password Flow. Esto provocaba incompatibilidades con Swagger UI y con los clientes OAuth2 estándar.

¿Qué aprendiste al corregirlo?

Aprendí que OAuth2 define un flujo y formatos específicos para el intercambio de credenciales, por lo que seguir el estándar facilita la interoperabilidad entre aplicaciones y herramientas de terceros.

¿Qué harías distinto la próxima vez?

Diseñaría desde el principio la autenticación utilizando los componentes nativos de FastAPI para OAuth2, evitando implementaciones personalizadas que puedan desviarse de los estándares reconocidos.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion16.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión aprendí a implementar el flujo OAuth2 Password Flow utilizando las herramientas integradas de FastAPI. Comprendí cómo funcionan OAuth2PasswordRequestForm y OAuth2PasswordBearer, así como la importancia del encabezado Authorization: Bearer para la autenticación de solicitudes. También identifiqué el papel del encabezado WWW-Authenticate en los errores de autenticación y observé cómo OpenAPI y Swagger UI permiten probar fácilmente endpoints protegidos. Esta práctica consolidó los conceptos de autenticación stateless y el uso de estándares ampliamente adoptados en APIs modernas.

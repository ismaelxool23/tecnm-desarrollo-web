Bitácora de la Sesión 17 — Control de Acceso Basado en Roles (RBAC)

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tus respuestas de autorización se verán así.

La API implementó correctamente un esquema de Control de Acceso Basado en Roles (RBAC). Los usuarios autenticados recibieron tokens JWT que incluían información sobre su rol. Los endpoints protegidos verificaron tanto la autenticación como los permisos asociados al rol del usuario antes de permitir el acceso.

Plain Text
POST /token
 
username=admin
password=Admin123
 
HTTP 200 OK
 
{
"access_token": "eyJhbGciOiJIUzI1NiIs...",
"token_type": "bearer"
}
 
------------------------------------------------
 
POST /token
 
username=usuario
password=User123
 
HTTP 200 OK
 
{
"access_token": "eyJhbGciOiJIUzI1NiIs...",
"token_type": "bearer"
}
 
------------------------------------------------
 
GET /admin/panel
 
Authorization: Bearer <token_admin>
 
HTTP 200 OK
 
{
"message": "Bienvenido al panel administrativo"
}
 
------------------------------------------------
 
GET /admin/panel
 
Authorization: Bearer <token_usuario>
 
HTTP 403 Forbidden
 
{
"error": {
"code": 403,
"message": "Permisos insuficientes"
}
}
 
------------------------------------------------
 
GET /admin/panel
 
(Sin token)
 
HTTP 401 Unauthorized
 
{
"detail": "Not authenticated"
}
 
------------------------------------------------
 
GET /profile
 
Authorization: Bearer <token_usuario>
 
HTTP 200 OK
 
{
"username": "usuario",
"role": "user"
}
2. Criterios de aceptación
 El administrador obtiene su token → HTTP 200
 El usuario normal obtiene su token → HTTP 200
 El admin entra al panel → HTTP 200
 El usuario normal recibe 403 → HTTP 403
 Sin token recibe 401 → HTTP 401
 El perfil funciona para el usuario normal → HTTP 200
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST utilizando FastAPI, JWT y control de acceso basado en roles (RBAC).
Rol	La IA actuó como arquitecto de seguridad y especialista en autorización para aplicaciones web.
Especificación	Implementar autenticación mediante JWT y autorización basada en roles para restringir el acceso a recursos específicos.
Output	API con control de acceso seguro mediante roles, respuestas HTTP apropiadas y validación de permisos.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI y seguridad.
 
Implementa un sistema RBAC basado en JWT.
 
Requisitos:
- Crear usuarios con roles admin y user.
- Incluir el rol dentro del JWT.
- Crear un endpoint protegido solo para administradores.
- Crear un endpoint accesible para cualquier usuario autenticado.
- Devolver HTTP 403 cuando el rol no tenga permisos.
- Devolver HTTP 401 cuando no exista autenticación.
- Utilizar Depends para validar permisos.
- Mantener compatibilidad con OAuth2 y Swagger.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Mantuve la arquitectura desarrollada en sesiones anteriores incorporando una capa de autorización basada en roles. Los JWT contienen información del usuario y su rol, permitiendo que los permisos se verifiquen en cada solicitud sin necesidad de consultar información adicional en el servidor.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé la autenticación del usuario, la validez del token JWT y la existencia de los permisos requeridos para acceder al recurso solicitado. La lógica de negocio permaneció enfocada en ejecutar operaciones permitidas una vez que el control de acceso había sido validado.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría un modelo más granular basado en permisos específicos además de roles, permitiendo controlar acciones individuales como crear, editar o eliminar recursos. También incorporaría auditoría de accesos y registro de intentos de autorización fallidos.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer error ocurrió cuando un usuario con rol normal podía acceder al panel administrativo porque el endpoint verificaba únicamente que existiera un token válido, pero no comprobaba el rol contenido en el JWT.

¿Qué aprendiste al corregirlo?

Aprendí la diferencia entre autenticación y autorización. Un usuario autenticado no necesariamente tiene permiso para acceder a todos los recursos. Es necesario validar tanto la identidad como los privilegios asociados a ella.

¿Qué harías distinto la próxima vez?

Diseñaría desde el principio una matriz de permisos y roles antes de implementar los endpoints. Esto facilitaría la asignación de privilegios y evitaría inconsistencias en la lógica de autorización.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion17.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí la importancia del Control de Acceso Basado en Roles (RBAC) para proteger recursos dentro de una API. Aprendí a diferenciar entre autenticación y autorización, entendiendo que un usuario puede estar correctamente autenticado pero no tener permisos suficientes para determinadas operaciones. La integración de roles dentro de los JWT permitió implementar un sistema flexible y escalable para gestionar permisos, fortaleciendo significativamente la seguridad de la aplicación desarrollada durante el curso.

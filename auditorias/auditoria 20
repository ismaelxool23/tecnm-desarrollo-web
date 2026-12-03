Bitácora de la Sesión 20 — Hito 2: API con Inyección de Dependencias, Auth JWT y RBAC

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu Hito 2 completo se verá así.

La API integró exitosamente todos los componentes desarrollados durante las sesiones anteriores: arquitectura en capas, inyección de dependencias, hashing de contraseñas, autenticación JWT, OAuth2 Password Flow y autorización basada en roles (RBAC). El sistema permitió registrar usuarios, autenticarse, acceder a recursos protegidos y restringir operaciones administrativas según el rol asignado.

Plain Text
POST /register
 
{
"username": "ismael",
"password": "MiPassword123",
"role": "user"
}
 
HTTP 201 Created
 
{
"id": 1,
"username": "ismael",
"role": "user"
}
 
------------------------------------------------
 
POST /token
 
username=ismael
password=MiPassword123
 
HTTP 200 OK
 
{
"access_token": "eyJhbGciOiJIUzI1NiIs...",
"token_type": "bearer"
}
 
------------------------------------------------
 
GET /profile
 
Authorization: Bearer <token_usuario>
 
HTTP 200 OK
 
{
"username": "ismael",
"role": "user"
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
 
POST /token
 
username=admin
password=Admin123
 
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
 
GET /profile
 
(sin token)
 
HTTP 401 Unauthorized
 
{
"detail": "Not authenticated"
}
2. Criterios de aceptación
 Registro sin filtrar contraseñas → HTTP 201
 Login del usuario registrado → HTTP 200
 El usuario accede a su perfil → HTTP 200
 El usuario no entra al panel admin → HTTP 403
 El administrador obtiene su token → HTTP 200
 El administrador entra al panel → HTTP 200
 Sin token no hay acceso → HTTP 401
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST en FastAPI integrando Inyección de Dependencias, JWT, OAuth2, Hashing de contraseñas y RBAC.
Rol	La IA actuó como arquitecto backend y especialista en seguridad para consolidar el segundo hito del proyecto.
Especificación	Implementar autenticación segura mediante JWT, autorización basada en roles, arquitectura desacoplada mediante Dependencias y protección de endpoints sensibles.
Output	API completa, modular y segura, preparada para escenarios reales de autenticación y control de acceso.
Prompt que utilicé
Plain Text
Actúa como un arquitecto backend experto en FastAPI.
 
Construye una API completa para gestión de usuarios.
 
Requisitos:
- Utilizar arquitectura Router-Service-Repository.
- Aplicar Inyección de Dependencias mediante Depends().
- Registrar usuarios con contraseñas hasheadas.
- Implementar OAuth2 Password Flow.
- Generar tokens JWT.
- Crear endpoint de perfil protegido.
- Implementar RBAC con roles admin y user.
- Restringir acceso a endpoints administrativos.
- Utilizar códigos HTTP apropiados.
- Mantener compatibilidad con OpenAPI.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí una arquitectura en capas compuesta por Router, Service y Repository complementada con Inyección de Dependencias. Esta estructura permite desacoplar responsabilidades, facilita las pruebas unitarias y simplifica futuras ampliaciones del sistema.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé formatos de entrada, credenciales, tokens JWT, encabezados Authorization y permisos asociados al rol del usuario. La lógica de negocio quedó encargada de administrar usuarios, autenticar credenciales válidas y aplicar reglas de autorización según los roles definidos.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría persistencia mediante base de datos relacional, refresh tokens, gestión avanzada de permisos, auditoría de eventos de seguridad, revocación de credenciales y autenticación multifactor para acercar la solución a un entorno productivo real.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema apareció cuando los usuarios autenticados podían acceder a recursos administrativos porque solamente se verificaba la autenticación y no los permisos específicos del rol contenido en el JWT.

¿Qué aprendiste al corregirlo?

Aprendí que la autenticación y la autorización son procesos distintos. Verificar la identidad del usuario es solo el primer paso; también es necesario comprobar que posea los permisos adecuados para ejecutar cada acción.

¿Qué harías distinto la próxima vez?

Definiría desde las primeras etapas una matriz formal de permisos y roles. Esto facilitaría el diseño de dependencias de autorización reutilizables y evitaría inconsistencias en la protección de los recursos.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion20.html
Firma digital: ismaelxool23
Conclusión de la sesión

El Hito 2 consolidó todos los conocimientos adquiridos desde la sesión 11 hasta la 20. La API evolucionó desde una arquitectura básica hacia una solución modular y segura que incorpora Inyección de Dependencias, Hashing de Contraseñas, OAuth2, JWT y RBAC. Además de proteger los recursos mediante autenticación y autorización, el proyecto quedó estructurado bajo principios de escalabilidad y mantenibilidad. Esta práctica representó un acercamiento muy cercano a cómo se desarrollan APIs profesionales en entornos reales de producción.

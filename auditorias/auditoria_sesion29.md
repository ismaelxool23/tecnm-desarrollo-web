Bitácora de la Sesión 29 — Protección Anti-CSRF y Cookies HttpOnly / SameSite

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu protección CSRF se verá así.

La API implementó correctamente mecanismos de protección contra ataques Cross-Site Request Forgery (CSRF) mediante el uso de tokens antifalsificación y cookies configuradas como HttpOnly y SameSite. Las operaciones sensibles únicamente pudieron ejecutarse cuando el cliente envió un token CSRF válido junto con una sesión autenticada.

Plain Text
POST /login
 
{
"username": "ismael",
"password": "MiPassword123"
}
 
HTTP 200 OK
 
Set-Cookie:
session_id=abc123xyz;
HttpOnly;
SameSite=Strict;
Path=/
 
{
"message": "Login exitoso"
}
 
------------------------------------------------
 
POST /logout
 
Cookie:
session_id=abc123xyz
 
(Sin token CSRF)
 
HTTP 403 Forbidden
 
{
"error": {
"code": 403,
"message": "Token CSRF inválido o ausente"
}
}
 
------------------------------------------------
 
GET /csrf-token
 
HTTP 200 OK
 
{
"csrf_token": "c8a4d9f3f3ab24..."
}
 
------------------------------------------------
 
POST /logout
 
Cookie:
session_id=abc123xyz
X-CSRF-Token: c8a4d9f3f3ab24...
 
HTTP 204 No Content
 
2. Criterios de aceptación
 El login emite una cookie HttpOnly y SameSite → HTTP 200
 El logout sin token se rechaza → HTTP 403
 El token CSRF se obtiene → HTTP 200
 El logout con token funciona → HTTP 204
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST en FastAPI utilizando autenticación basada en cookies seguras y mecanismos de protección Anti-CSRF.
Rol	La IA actuó como especialista en seguridad web y protección frente a vulnerabilidades OWASP.
Especificación	Implementar cookies HttpOnly, política SameSite y validación de tokens CSRF para proteger operaciones sensibles frente a solicitudes fraudulentas.
Output	API protegida contra ataques CSRF mediante validación de tokens y configuración segura de cookies.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI y seguridad OWASP.
 
Implementa protección Anti-CSRF.
 
Requisitos:
- Utilizar cookies HttpOnly.
- Configurar SameSite=Strict.
- Crear un endpoint para obtener el token CSRF.
- Validar el token en operaciones sensibles.
- Rechazar solicitudes sin token CSRF.
- Responder con HTTP 403 cuando la validación falle.
- Mantener respuestas JSON consistentes.
- Seguir buenas prácticas de seguridad web.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí utilizar el patrón Double Submit Cookie, donde el cliente mantiene una sesión mediante cookie HttpOnly y envía adicionalmente un token CSRF en una cabecera personalizada. Esta estrategia es ampliamente utilizada porque añade una capa adicional de protección sin afectar significativamente la experiencia de usuario.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé la existencia de la sesión autenticada, la presencia del token CSRF y la coincidencia entre los valores esperados. La lógica de negocio permaneció enfocada exclusivamente en ejecutar las operaciones una vez verificada la autenticidad de la solicitud.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría expiración automática de tokens CSRF, rotación periódica de tokens, protección adicional mediante encabezados de seguridad HTTP y auditoría de eventos relacionados con autenticación y sesiones para mejorar la trazabilidad.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema ocurrió porque el endpoint de logout únicamente verificaba la existencia de la cookie de sesión. Esto permitía que una solicitud procedente de un sitio externo pudiera ejecutar acciones en nombre del usuario autenticado.

¿Qué aprendiste al corregirlo?

Aprendí que las cookies seguras ayudan a proteger las sesiones, pero no eliminan completamente el riesgo de CSRF. Es necesario combinar distintos mecanismos de defensa, como tokens antifalsificación y políticas SameSite, para garantizar una protección efectiva.

¿Qué harías distinto la próxima vez?

Diseñaría la estrategia de gestión de sesiones y protección CSRF desde el inicio del proyecto, incorporando todos los encabezados y mecanismos de defensa recomendados por OWASP para evitar modificaciones posteriores.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion29.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí cómo funcionan los ataques Cross-Site Request Forgery (CSRF) y por qué representan un riesgo importante en aplicaciones que utilizan autenticación basada en cookies. Aprendí a implementar medidas de protección utilizando cookies HttpOnly, la política SameSite y tokens CSRF para verificar la legitimidad de las solicitudes. También entendí que la seguridad web debe abordarse mediante múltiples capas de protección complementarias. Esta práctica fortaleció significativamente la protección de la aplicación frente a ataques que intentan aprovechar sesiones autenticadas sin el consentimiento del usuario.

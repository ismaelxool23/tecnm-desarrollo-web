Bitácora de la Sesión 28 — Blindaje Web: Cross-Origin Resource Sharing (CORS)

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu CORS se verá así.

La API implementó correctamente el middleware CORSMiddleware de FastAPI para controlar qué dominios pueden consumir los recursos del sistema. Los orígenes autorizados recibieron los encabezados CORS correspondientes, los preflight requests fueron aceptados y los orígenes no autorizados no obtuvieron permisos para acceder a los recursos desde el navegador.

Plain Text
GET /books
 
Origin: http://localhost:3000
 
HTTP 200 OK
 
Headers:
Access-Control-Allow-Origin: http://localhost:3000
 
[
{
"id": 1,
"title": "Clean Code"
}
]
 
------------------------------------------------
 
OPTIONS /books
 
Origin: http://localhost:3000
Access-Control-Request-Method: POST
 
HTTP 200 OK
 
Headers:
Access-Control-Allow-Origin: http://localhost:3000
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
 
------------------------------------------------
 
GET /books
 
Origin: http://sitio-desconocido.com
 
HTTP 200 OK
 
Headers:
(No aparece Access-Control-Allow-Origin)
 
El navegador bloquea el acceso.
 
------------------------------------------------
 
Configuración aplicada
 
allow_origins = [
"http://localhost:3000"
]
 
allow_methods = ["*"]
allow_headers = ["*"]
2. Criterios de aceptación
 El origen autorizado recibe permiso → HTTP 200
 El preflight autoriza el método → HTTP 200
 Un origen desconocido no recibe permiso → HTTP 200
 Se usa el middleware CORS
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST utilizando FastAPI y middleware CORSMiddleware para el control de acceso entre orígenes.
Rol	La IA actuó como especialista en seguridad web, comunicación entre frontend y backend, y configuración CORS.
Especificación	Configurar políticas CORS para permitir únicamente orígenes autorizados, responder a peticiones preflight y restringir accesos no confiables.
Output	API protegida mediante configuración CORS adecuada y compatible con aplicaciones frontend externas.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI y seguridad web.
 
Implementa CORS en una API REST.
 
Requisitos:
- Utilizar CORSMiddleware.
- Permitir solicitudes desde http://localhost:3000.
- Configurar métodos HTTP permitidos.
- Configurar cabeceras permitidas.
- Responder correctamente a peticiones OPTIONS.
- Bloquear orígenes no autorizados.
- Mantener compatibilidad con OpenAPI.
- Utilizar respuestas JSON.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí utilizar el middleware oficial CORSMiddleware de FastAPI porque proporciona una solución estandarizada, sencilla y segura para administrar políticas CORS. Además, permite configurar orígenes, métodos y cabeceras autorizadas de manera centralizada.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la aplicación validé el origen de las solicitudes mediante la política CORS. La lógica de negocio permaneció independiente de esta configuración y continuó enfocándose exclusivamente en la gestión de recursos y operaciones definidas por la API.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría configuraciones diferenciadas para desarrollo, pruebas y producción. También utilizaría listas de dominios autorizados almacenadas mediante variables de entorno y establecería políticas más restrictivas para credenciales y métodos permitidos.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema apareció durante las solicitudes preflight (OPTIONS). Aunque el endpoint funcionaba correctamente para solicitudes normales, el navegador bloqueaba las operaciones porque la API no respondía adecuadamente a las verificaciones previas requeridas por CORS.

¿Qué aprendiste al corregirlo?

Aprendí que CORS no controla el acceso al servidor directamente, sino que permite a los navegadores decidir si una aplicación web puede consumir recursos desde otro origen. También comprendí la importancia de las solicitudes preflight para validar permisos antes de ejecutar ciertas operaciones.

¿Qué harías distinto la próxima vez?

Definiría desde el inicio una política CORS específica para cada entorno y documentaría claramente los dominios autorizados para evitar configuraciones demasiado permisivas que puedan aumentar la superficie de ataque.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion28.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí el funcionamiento de Cross-Origin Resource Sharing (CORS) y su importancia en la comunicación entre aplicaciones frontend y backend ubicadas en diferentes orígenes. Aprendí a configurar correctamente CORSMiddleware en FastAPI, gestionar solicitudes preflight (OPTIONS) y restringir el acceso a dominios autorizados. También entendí que una configuración incorrecta de CORS puede impedir el funcionamiento de una aplicación web o, en el caso contrario, exponer recursos a sitios no deseados. Esta práctica fortaleció los conocimientos necesarios para desplegar APIs seguras y compatibles con clientes web modernos.

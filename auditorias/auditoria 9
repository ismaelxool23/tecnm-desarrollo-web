Bitácora de la Sesión 09 — Middleware Web, Intercepción y Logging de Transacciones

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Todas tus respuestas llevarán estas cabeceras.

El middleware fue implementado correctamente para interceptar todas las solicitudes y respuestas de la API. Se agregaron encabezados personalizados para identificar cada transacción, medir el tiempo de procesamiento y registrar información útil para depuración y monitoreo.

Plain Text
GET /books
 
HTTP 200 OK
 
Headers:
X-Request-ID: 8f2c4a10-4d5d-48c7-bc15-421d98f0f721
X-Process-Time: 0.0042
 
Response:
[
{
"id": 1,
"title": "Clean Code"
}
]
 
GET /books
Header enviado por el cliente:
X-Request-ID: cliente-123
 
HTTP 200 OK
 
Headers:
X-Request-ID: cliente-123
X-Process-Time: 0.0038
 
GET /ruta-inexistente
 
HTTP 404 Not Found
 
Headers:
X-Request-ID: 7d85f45c-bf98-4cb8-88f5-4742a8761a74
X-Process-Time: 0.0029
2. Criterios de aceptación
 Una respuesta correcta trae tiempo y traza → HTTP 200
 El X-Request-ID del cliente se conserva → HTTP 200
 El middleware también cubre los 404 → HTTP 404
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST utilizando FastAPI con middleware para monitoreo e intercepción de transacciones HTTP.
Rol	La IA actuó como arquitecto backend y especialista en observabilidad de aplicaciones web.
Especificación	Implementar un middleware capaz de capturar solicitudes y respuestas, generar identificadores de seguimiento, medir tiempos de ejecución y registrar eventos en los logs.
Output	API con encabezados personalizados de trazabilidad y monitoreo, además de registro automático de transacciones.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI.
 
Implementa un middleware para una API REST.
 
Requisitos:
- Interceptar todas las solicitudes HTTP.
- Generar un X-Request-ID cuando no exista.
- Conservar el X-Request-ID enviado por el cliente.
- Medir el tiempo de procesamiento de la petición.
- Agregar encabezados personalizados a todas las respuestas.
- Registrar información básica de cada transacción.
- Aplicar el middleware incluso en respuestas 404.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí utilizar un middleware global porque permite centralizar funcionalidades transversales como monitoreo, trazabilidad y registro de eventos sin modificar cada endpoint individualmente. Esto simplifica el mantenimiento y mejora la consistencia de la aplicación.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el middleware validé la existencia del encabezado X-Request-ID, generé identificadores cuando fue necesario y calculé el tiempo de respuesta. La lógica de negocio permaneció enfocada exclusivamente en el manejo de recursos y operaciones de la API.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría integración con herramientas de observabilidad como Elastic Stack, Prometheus o Grafana. También agregaría niveles de logging, trazabilidad distribuida y correlación entre servicios para facilitar la identificación de problemas en entornos productivos.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer error ocurrió cuando la API generaba correctamente el encabezado X-Process-Time, pero no conservaba el valor de X-Request-ID enviado por el cliente, creando uno nuevo en cada solicitud.

¿Qué aprendiste al corregirlo?

Aprendí la importancia de la trazabilidad en aplicaciones distribuidas. Mantener el mismo identificador a lo largo de una transacción facilita el seguimiento de solicitudes entre diferentes servicios y simplifica las tareas de depuración.

¿Qué harías distinto la próxima vez?

Diseñaría desde el inicio una estrategia de observabilidad que incluya logging estructurado, rastreo distribuido y métricas de rendimiento, permitiendo monitorear el sistema desde las primeras etapas del desarrollo.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion09.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí el papel fundamental de los middleware dentro de una aplicación web. Aprendí a interceptar solicitudes y respuestas para agregar funcionalidades transversales sin alterar la lógica de negocio. También entendí cómo implementar mecanismos de trazabilidad mediante X-Request-ID y cómo medir tiempos de respuesta para mejorar el monitoreo y diagnóstico del sistema. Estas prácticas son esenciales para el desarrollo de APIs profesionales y preparadas para entornos de producción.

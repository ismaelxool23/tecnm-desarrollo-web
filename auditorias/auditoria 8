Bitácora de la Sesión 08 — Respuestas Semánticas y Excepciones HTTP Personalizadas

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tus errores se verán exactamente así.

La API implementó respuestas semánticas consistentes mediante excepciones HTTP personalizadas. Los errores de validación y los recursos inexistentes devolvieron un formato uniforme de respuesta, facilitando la interpretación por parte de los clientes de la API.

Plain Text
GET /books/1
 
HTTP 200 OK
 
{
"id": 1,
"title": "Clean Code",
"author": "Robert C. Martin"
}
 
GET /books/999
 
HTTP 404 Not Found
 
{
"error": {
"code": 404,
"message": "Libro no encontrado"
}
}
 
POST /books
 
{
"title": "",
"author": "Robert C. Martin",
"year": 2024
}
 
HTTP 422 Unprocessable Entity
 
{
"error": {
"code": 422,
"message": "Datos de entrada inválidos"
}
}
 
POST /books
 
{
"title": "Clean Architecture",
"author": "Robert C. Martin",
"year": 2017
}
 
HTTP 201 Created
 
{
"id": 2,
"title": "Clean Architecture",
"author": "Robert C. Martin",
"year": 2017
}
2. Criterios de aceptación
 Un libro existente responde 200 → HTTP 200
 Un libro inexistente responde 404 con sobre de error → HTTP 404
 Los datos inválidos responden 422 con sobre de error → HTTP 422
 Un libro válido sigue respondiendo 201 → HTTP 201
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST en FastAPI con manejo centralizado de errores y respuestas semánticas.
Rol	La IA actuó como arquitecto backend especializado en diseño de respuestas HTTP y manejo de excepciones.
Especificación	Implementar excepciones personalizadas para errores de negocio y validación, devolviendo mensajes consistentes y códigos HTTP apropiados.
Output	API con respuestas estructuradas para éxito y error, utilizando sobres JSON uniformes.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI.
 
Crea una API REST que implemente manejo de errores personalizado.
 
Requisitos:
- Devolver HTTP 404 cuando un libro no exista.
- Devolver HTTP 422 para errores de validación.
- Utilizar un formato uniforme para las respuestas de error.
- Mantener respuestas exitosas con códigos HTTP correctos.
- Implementar manejadores globales de excepciones.
- Responder siempre en formato JSON.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí utilizar manejadores globales de excepciones (Exception Handlers) para centralizar el tratamiento de errores. Esto evita duplicar lógica en cada endpoint y garantiza respuestas consistentes en toda la API.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé formatos de entrada, tipos de datos y restricciones definidas en los modelos Pydantic. La lógica de negocio se encargó de verificar la existencia de recursos y generar excepciones cuando no se encontraban los datos solicitados.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría códigos de error internos, identificadores de trazabilidad (trace IDs), documentación detallada de errores y catálogos estandarizados para facilitar la integración con sistemas externos.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer caso que falló fue la consulta de un libro inexistente. Inicialmente la API devolvía el mensaje de error por defecto de FastAPI, pero no seguía el formato de respuesta solicitado en la práctica.

¿Qué aprendiste al corregirlo?

Aprendí que una API profesional no solo debe devolver códigos HTTP correctos, sino también mensajes estructurados y consistentes que permitan a los clientes identificar rápidamente la causa del problema.

¿Qué harías distinto la próxima vez?

Diseñaría desde el inicio un contrato de errores común para toda la aplicación e implementaría los manejadores globales antes de desarrollar los endpoints para mantener uniformidad desde el principio.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion08.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí la importancia de utilizar respuestas HTTP semánticamente correctas y excepciones personalizadas para mejorar la calidad de una API REST. Aprendí a separar los errores de validación de los errores de negocio y a construir respuestas homogéneas que facilitan el consumo del servicio por otras aplicaciones. Esta práctica reforzó la idea de que el manejo de errores forma parte fundamental del contrato entre la API y sus consumidores.

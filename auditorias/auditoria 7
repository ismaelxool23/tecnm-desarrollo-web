Bitácora de la Sesión 07 — Especificación OpenAPI (Swagger) y ReDoc

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu contrato OpenAPI se verá así.

La API generó automáticamente la especificación OpenAPI a partir de los modelos y endpoints definidos en FastAPI. Además, la documentación interactiva de Swagger UI y ReDoc estuvo disponible y permitió explorar, probar y validar los recursos implementados.

Plain Text
GET /openapi.json
 
HTTP 200 OK
 
{
"openapi": "3.1.0",
"info": {
"title": "Library API",
"version": "1.0.0"
}
}
 
GET /docs
 
HTTP 200 OK
 
Swagger UI disponible
 
GET /redoc
 
HTTP 200 OK
 
ReDoc disponible
 
GET /books
 
HTTP 200 OK
 
[
{
"id": 1,
"title": "Clean Code",
"author": "Robert C. Martin"
}
]
2. Criterios de aceptación
 OpenAPI responde con metadatos → HTTP 200
 Swagger UI está disponible → HTTP 200
 ReDoc está disponible → HTTP 200
 El endpoint documentado responde → HTTP 200
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST utilizando FastAPI y generación automática de documentación mediante OpenAPI 3.
Rol	La IA actuó como arquitecto de APIs y especialista en documentación técnica de servicios web.
Especificación	Configurar metadatos de la API, generar el archivo OpenAPI, exponer Swagger UI y ReDoc, y documentar los endpoints disponibles.
Output	API documentada automáticamente con especificación OpenAPI, interfaz Swagger UI y documentación ReDoc accesible desde el navegador.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI.
 
Configura una API REST con documentación automática.
 
Requisitos:
- Definir título, descripción y versión de la API.
- Generar automáticamente el archivo OpenAPI.
- Habilitar Swagger UI.
- Habilitar ReDoc.
- Documentar los modelos de entrada y salida.
- Mostrar ejemplos de respuestas HTTP.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí aprovechar la documentación automática que proporciona FastAPI mediante OpenAPI porque permite mantener sincronizados el código y la documentación sin necesidad de escribir especificaciones manuales. Esto reduce errores y facilita el mantenimiento del proyecto.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé los modelos de entrada mediante Pydantic, los tipos de datos y las restricciones definidas previamente. La lógica de negocio se enfocó únicamente en procesar y devolver la información correspondiente a los recursos solicitados.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Agregaría ejemplos más detallados para cada endpoint, descripciones específicas de los códigos de error, autenticación documentada mediante JWT y agrupación de rutas utilizando etiquetas (tags) para mejorar la navegación dentro de Swagger y ReDoc.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema ocurrió con la documentación de algunos modelos, ya que ciertos campos no tenían descripciones ni ejemplos adecuados, lo que dificultaba la interpretación de los esquemas generados automáticamente.

¿Qué aprendiste al corregirlo?

Aprendí que OpenAPI no solo sirve para documentar una API, sino también como un contrato formal entre desarrolladores y consumidores. Una buena documentación reduce errores de integración y mejora la experiencia de uso.

¿Qué harías distinto la próxima vez?

Definiría desde el inicio los metadatos, ejemplos y descripciones de todos los modelos para generar una documentación más completa y profesional desde las primeras etapas del desarrollo.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion07.html
Firma digital: ismaelxool23

Conclusión de la sesión: Durante esta práctica comprendí la importancia de OpenAPI como contrato formal de una API REST. También aprendí cómo FastAPI genera automáticamente documentación interactiva mediante Swagger UI y ReDoc, facilitando las pruebas, la integración y el mantenimiento de servicios web. Esta documentación se convierte en una herramienta esencial para cualquier equipo que desee consumir o extender la API en el futuro.

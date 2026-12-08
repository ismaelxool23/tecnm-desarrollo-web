Bitácora de la Sesión 10 — Hito 1: Mock API RESTful con OpenAPI y Validation Harness

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu Mock API del Hito 1 se comportará así.

La API desarrollada integró todos los conceptos vistos durante las sesiones anteriores: CRUD RESTful, validaciones con Pydantic, manejo de errores, middleware, documentación OpenAPI y pruebas automatizadas mediante un Validation Harness. Todas las verificaciones fueron superadas satisfactoriamente.

Plain Text
GET /books
 
HTTP 200 OK
 
[]
 
POST /books
 
{
"title": "Clean Code",
"author": "Robert C. Martin",
"year": 2008,
"price": 499.99
}
 
HTTP 201 Created
 
{
"id": 1,
"title": "Clean Code",
"author": "Robert C. Martin",
"year": 2008,
"price": 499.99
}
 
GET /books/1
 
HTTP 200 OK
 
{
"id": 1,
"title": "Clean Code",
"author": "Robert C. Martin",
"year": 2008,
"price": 499.99
}
 
PUT /books/1
 
HTTP 200 OK
 
{
"id": 1,
"title": "Código Limpio",
"author": "Robert C. Martin",
"year": 2008,
"price": 499.99
}
 
DELETE /books/1
 
HTTP 204 No Content
 
GET /books/1
 
HTTP 404 Not Found
 
POST /books
 
{
"title": "AB",
"author": "Autor",
"year": 3000,
"price": -50
}
 
HTTP 422 Unprocessable Entity
 
PATCH /books/1
 
HTTP 405 Method Not Allowed
 
GET /openapi.json
 
HTTP 200 OK
2. Criterios de aceptación
 Listado inicial vacío → HTTP 200
 Creación válida → HTTP 201
 Consulta del libro creado → HTTP 200
 Actualización del libro → HTTP 200
 Eliminación del libro → HTTP 204
 El libro eliminado ya no existe → HTTP 404
 Validación de datos inválidos → HTTP 422
 Método no permitido → HTTP 405
 Contrato OpenAPI disponible → HTTP 200
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una Mock API RESTful utilizando FastAPI, Python 3, Pydantic v2 y documentación OpenAPI para el primer hito del curso.
Rol	La IA actuó como arquitecto backend, asesor técnico y revisor de calidad para la implementación de la API.
Especificación	Implementar una API REST completa con operaciones CRUD, validación estricta, manejo de excepciones, middleware de trazabilidad y documentación automática.
Output	Servicio REST funcional con contrato OpenAPI, respuestas JSON consistentes y validación mediante pruebas automatizadas.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI.
 
Construye una Mock API RESTful para administrar libros.
 
Requisitos:
- Implementar GET, POST, PUT y DELETE.
- Validar entradas mediante Pydantic v2.
- Aplicar restricciones de negocio.
- Implementar manejo personalizado de errores.
- Incorporar middleware para trazabilidad.
- Generar documentación OpenAPI automática.
- Cumplir con códigos HTTP REST estándar.
- Preparar la API para ser validada mediante un Validation Harness.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí una arquitectura REST basada en recursos utilizando el endpoint principal /books. Esta estructura facilita la comprensión de la API, sigue buenas prácticas RESTful y permite extender fácilmente la aplicación mediante nuevos recursos o relaciones.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé tipos de datos, campos obligatorios, restricciones sobre longitud de cadenas, rangos de valores y formatos de entrada utilizando Pydantic. La lógica de negocio quedó encargada de gestionar la colección de libros, búsquedas, actualizaciones y eliminaciones.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Incorporaría autenticación mediante JWT, persistencia en base de datos relacional, paginación avanzada, versionamiento de la API (/api/v1) y pruebas automatizadas de integración para garantizar estabilidad en futuras ampliaciones.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer inconveniente se presentó durante las pruebas de validación porque algunos datos inválidos eran aceptados debido a restricciones insuficientes dentro de los modelos Pydantic.

¿Qué aprendiste al corregirlo?

Aprendí que una validación sólida en la capa de entrada simplifica significativamente el resto de la aplicación. También comprobé la importancia de ejecutar continuamente pruebas automatizadas para detectar errores antes de desplegar el servicio.

¿Qué harías distinto la próxima vez?

Planificaría desde el inicio la arquitectura completa de la API, incluyendo validaciones, documentación y manejo de errores, para reducir retrabajos y asegurar consistencia entre todos los componentes.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion10.html
Firma digital: ismaelxool23
Conclusión de la sesión

El Hito 1 permitió consolidar todos los conocimientos adquiridos durante las primeras diez sesiones del curso. Se integraron conceptos de HTTP, diseño RESTful, validación de datos, OpenAPI, middleware y manejo de excepciones dentro de una única aplicación funcional. La implementación del Validation Harness demostró que la API cumple correctamente con el contrato definido, entregando respuestas predecibles y consistentes. Esta práctica representa la base para la construcción de aplicaciones web más complejas y cercanas a escenarios reales de desarrollo profesional.

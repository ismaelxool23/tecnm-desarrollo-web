Bitácora de la Sesión 02 — Gestión en GitHub Web y Métodos HTTP (GET, POST, PUT, DELETE)

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [Número de control]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu CRUD de libros responderá exactamente así.

La API CRUD de libros funcionó correctamente utilizando los métodos HTTP GET, POST, PUT y DELETE. Todas las pruebas de validación fueron exitosas y los códigos de estado HTTP coincidieron con los requisitos establecidos.

Plain Text
GET /books
HTTP 200 OK
[]
 
POST /books
HTTP 201 Created
{
"id": 1,
"title": "Clean Code",
"author": "Robert C. Martin"
}
 
GET /books
HTTP 200 OK
[
{
"id": 1,
"title": "Clean Code",
"author": "Robert C. Martin"
}
]
 
GET /books/1
HTTP 200 OK
 
PUT /books/1
HTTP 200 OK
{
"id": 1,
"title": "Código Limpio",
"author": "Robert C. Martin"
}
 
DELETE /books/1
HTTP 204 No Content
 
GET /books/1
HTTP 404 Not Found
 
PATCH /books/1
HTTP 405 Method Not Allowed
2. Criterios de aceptación
 La colección inicia vacía → HTTP 200
 POST crea el libro con id 1 → HTTP 201
 GET lista el libro creado → HTTP 200
 GET por id encuentra el libro → HTTP 200
 PUT reemplaza el libro → HTTP 200
 DELETE elimina el libro → HTTP 204
 El libro eliminado ya no existe → HTTP 404
 PATCH no está implementado: 405, no 404 → HTTP 405
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST en Python utilizando FastAPI, ejecutada en un entorno GitHub Codespaces/Notebook y validada mediante solicitudes HTTP.
Rol	La IA actuó como desarrollador backend y asesor técnico en diseño de APIs REST.
Es	Implementar operaciones CRUD para un recurso llamado "books", utilizando GET, POST, PUT y DELETE, con códigos HTTP adecuados y validación de datos de entrada.
Output	API funcional con respuestas JSON estructuradas y cumplimiento de los criterios de aceptación definidos en la sesión.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI.
 
Crea una API REST para administrar libros utilizando una colección en memoria.
 
Requisitos:
- GET /books para listar libros.
- GET /books/{id} para obtener un libro.
- POST /books para crear libros.
- PUT /books/{id} para reemplazar un libro existente.
- DELETE /books/{id} para eliminar un libro.
- Utiliza respuestas JSON.
- Implementa códigos HTTP correctos.
- Devuelve 404 cuando un recurso no exista.
- Devuelve 405 cuando se utilice un método no permitido.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí una arquitectura REST sencilla basada en una colección de libros almacenada en memoria mediante una lista de diccionarios. Esta estructura permitió concentrarme en comprender los métodos HTTP y los códigos de respuesta antes de trabajar con una base de datos real.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé que los datos enviados estuvieran en formato JSON y contuvieran los campos requeridos. La lógica de negocio se encargó de buscar, crear, actualizar y eliminar libros dentro de la colección.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría autenticación con tokens, documentación más detallada mediante Swagger/OpenAPI, persistencia en base de datos, paginación en las búsquedas y versionamiento de la API para garantizar compatibilidad futura.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer error ocurrió durante la actualización mediante el método PUT porque inicialmente no se estaba reemplazando completamente el contenido del libro existente.

¿Qué aprendiste al corregirlo?

Aprendí la diferencia entre actualizar parcialmente un recurso (PATCH) y reemplazarlo completamente (PUT). También comprendí mejor la importancia de utilizar el código HTTP adecuado para cada situación.

¿Qué harías distinto la próxima vez?

Definiría desde el principio el contrato de la API, los modelos de datos y los códigos HTTP esperados antes de implementar los endpoints para reducir errores durante las pruebas.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion02.html
Firma digital: ismaelxool23

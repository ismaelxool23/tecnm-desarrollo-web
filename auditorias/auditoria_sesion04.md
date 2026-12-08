Bitácora de la Sesión 04 — Anatomía RESTful, URIs, Nombres y Recursos

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu jerarquía de recursos responderá así.

La API implementó correctamente una estructura RESTful basada en recursos y relaciones entre autores y libros. Se utilizaron URIs descriptivas y filtros mediante parámetros de consulta para acceder a la información de forma clara y consistente.

Plain Text
GET /authors/1/books
HTTP 200 OK
 
[
{
"id": 1,
"title": "Clean Code",
"genre": "programacion"
},
{
"id": 2,
"title": "Clean Architecture",
"genre": "programacion"
}
]
 
GET /books?genre=programacion&limit=1
HTTP 200 OK
 
[
{
"id": 1,
"title": "Clean Code",
"genre": "programacion"
}
]
 
GET /authors/999/books
HTTP 404 Not Found
 
GET /books
HTTP 200 OK
 
[
{
"id": 1,
"title": "Clean Code"
},
{
"id": 2,
"title": "Clean Architecture"
},
{
"id": 3,
"title": "Don Quijote de la Mancha"
}
]
2. Criterios de aceptación
 Libros del autor 1 → HTTP 200
 Filtro por género y límite → HTTP 200
 Un autor inexistente produce 404 → HTTP 404
 La colección completa de libros → HTTP 200
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST con FastAPI utilizando recursos relacionados mediante URIs jerárquicas y parámetros de consulta.
Rol	La IA actuó como diseñador de APIs REST y asesor en modelado de recursos web.
Especificación	Implementar recursos de autores y libros mediante rutas RESTful, filtros por parámetros de consulta y manejo adecuado de códigos HTTP.
Output	API organizada mediante recursos, colecciones y subrecursos con respuestas JSON estructuradas.
Prompt que utilicé
Plain Text
Actúa como un arquitecto de software especializado en APIs REST.
 
Diseña una API para gestionar autores y libros.
 
Requisitos:
- Implementar la colección /books.
- Implementar /authors/{id}/books para obtener los libros de un autor.
- Permitir filtros mediante query parameters.
- Utilizar nombres de recursos en plural.
- Utilizar códigos HTTP apropiados.
- Responder en formato JSON.
- Devolver 404 cuando un recurso relacionado no exista.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Utilicé una estructura RESTful basada en recursos principales (/authors y /books) y relaciones jerárquicas (/authors/{id}/books). Esta organización refleja claramente la relación entre autores y libros, además de facilitar la navegación y comprensión de la API.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

Validé que los identificadores fueran válidos, que los parámetros de consulta tuvieran formatos correctos y que los recursos solicitados existieran. La lógica de negocio se encargó de filtrar libros, relacionarlos con autores y construir las respuestas correspondientes.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Agregaría paginación, ordenamiento, búsqueda avanzada y documentación OpenAPI más detallada. También incluiría versionamiento de la API mediante rutas como /v1/books para garantizar compatibilidad futura.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema apareció cuando se consultó un autor inexistente. Inicialmente la API devolvía una lista vacía con código 200 en lugar del código 404 requerido.

¿Qué aprendiste al corregirlo?

Aprendí la importancia de diferenciar entre una colección vacía y un recurso inexistente. Un diseño REST correcto debe comunicar claramente el estado del recurso mediante el código HTTP adecuado.

¿Qué harías distinto la próxima vez?

Definiría desde el inicio el modelo de recursos, las relaciones y los criterios de error antes de implementar los endpoints. Esto ayudaría a mantener una estructura más consistente durante todo el desarrollo.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion04.html
Firma digital: ismaelxool23

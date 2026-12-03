Bitácora de la Sesión 22 — Modelado Relacional (1:1, 1:N, N:M) con ORMs

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu relación autor → libros se verá así.

La API implementó correctamente el modelado relacional utilizando un ORM (SQLAlchemy). Se definió una relación de tipo uno a muchos (1:N) entre autores y libros, permitiendo que un autor tenga múltiples libros asociados. Los datos quedaron almacenados en SQLite y las consultas aprovecharon las relaciones declaradas en los modelos ORM.

Plain Text
POST /authors
 
{
"name": "Robert C. Martin"
}
 
HTTP 201 Created
 
{
"id": 1,
"name": "Robert C. Martin"
}
 
------------------------------------------------
 
POST /books
 
{
"title": "Clean Code",
"year": 2008,
"author_id": 1
}
 
HTTP 201 Created
 
{
"id": 1,
"title": "Clean Code",
"year": 2008,
"author_id": 1
}
 
------------------------------------------------
 
GET /authors/1
 
HTTP 200 OK
 
{
"id": 1,
"name": "Robert C. Martin",
"books": [
{
"id": 1,
"title": "Clean Code",
"year": 2008
}
]
}
 
------------------------------------------------
 
GET /books
 
HTTP 200 OK
 
[
{
"id": 1,
"title": "Clean Code",
"year": 2008,
"author_id": 1
}
]
2. Criterios de aceptación
 Se crea el autor → HTTP 201
 Se crea el libro asociado → HTTP 201
 El autor devuelve sus libros → HTTP 200
 El listado de libros funciona → HTTP 200
 La relación ORM está declarada
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST utilizando FastAPI, SQLite y SQLAlchemy para modelar relaciones entre entidades mediante ORM.
Rol	La IA actuó como arquitecto de bases de datos y especialista en modelado relacional.
Especificación	Implementar entidades Autor y Libro con una relación uno a muchos (1:N), utilizando SQLAlchemy y persistencia en SQLite.
Output	API con entidades relacionadas, navegación mediante ORM y consultas relacionales funcionales.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI y SQLAlchemy.
 
Implementa un modelo relacional entre autores y libros.
 
Requisitos:
- Crear la entidad Author.
- Crear la entidad Book.
- Un autor puede tener varios libros.
- Utilizar relaciones ORM de SQLAlchemy.
- Persistir datos en SQLite.
- Mantener la arquitectura Router-Service-Repository.
- Generar documentación OpenAPI.
- Utilizar respuestas JSON consistentes.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí una relación uno a muchos (1:N) entre autores y libros porque refleja adecuadamente el dominio del problema: un autor puede escribir varios libros, pero cada libro pertenece a un único autor. Esta estructura es fácil de comprender y sirve como base para relaciones más complejas.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé que los identificadores fueran válidos y que los datos requeridos estuvieran presentes. La lógica de negocio verificó la existencia del autor antes de asociarle libros y gestionó las relaciones entre entidades utilizando el ORM.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Añadiría paginación en las relaciones, carga diferida (lazy loading), filtros avanzados y serialización optimizada para evitar consultas innecesarias. También implementaría relaciones muchos a muchos para categorías, etiquetas o préstamos de biblioteca.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema ocurrió al consultar un autor con sus libros asociados. Inicialmente los modelos estaban definidos correctamente en la base de datos, pero la relación ORM no estaba configurada en ambos sentidos, por lo que los libros no aparecían al recuperar el autor.

¿Qué aprendiste al corregirlo?

Aprendí que un ORM no solo representa tablas, sino también relaciones entre objetos. Definir correctamente relationship() y las claves foráneas permite navegar entre entidades de manera natural sin escribir consultas SQL complejas.

¿Qué harías distinto la próxima vez?

Diseñaría primero el diagrama entidad-relación y después implementaría los modelos ORM. Esto facilitaría la identificación de relaciones, cardinalidades y restricciones antes de escribir el código.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion22.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí cómo los ORMs (Object-Relational Mappers) permiten conectar el mundo orientado a objetos con las bases de datos relacionales. Aprendí a modelar relaciones 1:1, 1:N y N:M, enfocándome en la relación entre autores y libros mediante SQLAlchemy. También observé cómo las claves foráneas y las relaciones ORM simplifican las consultas y mejoran la mantenibilidad del código. Esta práctica representó un paso importante hacia aplicaciones con modelos de datos más realistas y escalables.

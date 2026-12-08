Bitácora de la Sesión 25 — Consultas Complejas, Joins y Carga Ansiosa (Eager Loading)

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu consulta ansiosa se verá así.

La API implementó consultas relacionales utilizando JOINs y Eager Loading con SQLAlchemy. Las consultas recuperaron autores junto con sus libros asociados en una sola operación hacia la base de datos, evitando consultas adicionales innecesarias y mejorando el rendimiento de la aplicación.

Plain Text
GET /authors
 
HTTP 200 OK
 
[
{
"id": 1,
"name": "Robert C. Martin",
"books": [
{
"id": 1,
"title": "Clean Code"
},
{
"id": 2,
"title": "Clean Architecture"
}
]
},
{
"id": 2,
"name": "Martin Fowler",
"books": [
{
"id": 3,
"title": "Refactoring"
}
]
}
]
 
------------------------------------------------
 
GET /authors/1
 
HTTP 200 OK
 
{
"id": 1,
"name": "Robert C. Martin",
"books": [
{
"id": 1,
"title": "Clean Code"
},
{
"id": 2,
"title": "Clean Architecture"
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
"author_id": 1
},
{
"id": 2,
"title": "Clean Architecture",
"author_id": 1
},
{
"id": 3,
"title": "Refactoring",
"author_id": 2
}
]
2. Criterios de aceptación
 Los autores llegan con sus libros → HTTP 200
 Un autor concreto trae sus libros → HTTP 200
 El listado de libros sigue disponible → HTTP 200
 Se usa carga ansiosa
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST en FastAPI utilizando SQLAlchemy ORM, relaciones entre entidades y técnicas de carga ansiosa (Eager Loading).
Rol	La IA actuó como arquitecto backend y especialista en optimización de consultas relacionales.
Especificación	Implementar consultas mediante JOINs y recuperar autores junto con sus libros asociados utilizando Eager Loading para reducir consultas redundantes.
Output	API optimizada con consultas relacionales eficientes y respuestas JSON que incluyen entidades relacionadas.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI y SQLAlchemy.
 
Implementa consultas relacionales optimizadas.
 
Requisitos:
- Utilizar modelos Author y Book.
- Mantener la relación uno a muchos.
- Consultar autores junto con sus libros.
- Implementar Eager Loading con joinedload o selectinload.
- Evitar problemas N+1.
- Mantener persistencia asíncrona.
- Conservar la arquitectura Router-Service-Repository.
- Responder en formato JSON.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí utilizar SQLAlchemy ORM con relaciones explícitas y carga ansiosa mediante selectinload() porque permite recuperar las entidades relacionadas de forma eficiente evitando múltiples consultas innecesarias. Esto mejora el rendimiento cuando se trabaja con colecciones de autores y libros.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé los parámetros de entrada y los identificadores solicitados. La lógica de negocio gestionó la recuperación de información relacional, mientras que el repositorio ejecutó las consultas optimizadas mediante JOINs y mecanismos de carga ansiosa.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría paginación en relaciones anidadas, filtros dinámicos, ordenamiento por atributos relacionados y proyecciones personalizadas para evitar transferir información innecesaria en consultas de gran volumen.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema apareció cuando se listaban los autores junto con sus libros. Aunque la funcionalidad era correcta, SQLAlchemy ejecutaba múltiples consultas independientes para cada autor, generando el conocido problema N+1 Queries, lo que reducía considerablemente el rendimiento.

¿Qué aprendiste al corregirlo?

Aprendí la diferencia entre Lazy Loading y Eager Loading. También comprendí que una aplicación puede funcionar correctamente desde el punto de vista funcional y aun así presentar problemas de eficiencia debido a consultas mal optimizadas.

¿Qué harías distinto la próxima vez?

Analizaría desde el diseño inicial cuáles entidades serán consultadas frecuentemente de forma conjunta para implementar estrategias de carga adecuadas desde el principio y evitar problemas de rendimiento posteriores.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion25.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí cómo realizar consultas complejas mediante JOINs y Eager Loading utilizando SQLAlchemy ORM. Aprendí a optimizar consultas relacionales para recuperar entidades relacionadas de manera eficiente y a evitar el problema N+1, una de las principales causas de bajo rendimiento en aplicaciones basadas en ORMs. También entendí que la optimización de consultas es tan importante como la correcta implementación funcional, especialmente cuando la aplicación debe escalar y manejar grandes volúmenes de información. Esta práctica fortaleció mis conocimientos sobre persistencia avanzada y acceso eficiente a datos relacionales.

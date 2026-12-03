Bitácora de la Sesión 21 — Fundamentos de Persistencia: SQLite / PostgreSQL y Drivers

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tus libros sobrevivirán al reinicio.

La API dejó de utilizar almacenamiento en memoria y comenzó a utilizar una base de datos SQLite para persistir la información. Los libros almacenados permanecieron disponibles incluso después de reiniciar la aplicación, demostrando que los datos se guardaban correctamente en el archivo de base de datos.

Plain Text
GET /books
 
HTTP 200 OK
 
[]
 
------------------------------------------------
 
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
 
------------------------------------------------
 
GET /books
 
HTTP 200 OK
 
[
{
"id": 1,
"title": "Clean Code",
"author": "Robert C. Martin",
"year": 2008,
"price": 499.99
}
]
 
------------------------------------------------
 
Verificación SQLite
 
SELECT * FROM books;
 
1 | Clean Code | Robert C. Martin | 2008 | 499.99
 
------------------------------------------------
 
Reinicio de la aplicación
 
GET /books
 
HTTP 200 OK
 
[
{
"id": 1,
"title": "Clean Code",
"author": "Robert C. Martin",
"year": 2008,
"price": 499.99
}
]
2. Criterios de aceptación
 La base inicia sin libros → HTTP 200
 El libro se inserta en SQLite → HTTP 201
 El listado lee la base → HTTP 200
 La fila existe en el archivo SQLite
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST utilizando FastAPI y SQLite como mecanismo de persistencia de datos.
Rol	La IA actuó como arquitecto backend y asesor en integración de bases de datos relacionales.
Especificación	Sustituir el almacenamiento en memoria por una base de datos SQLite, manteniendo el contrato existente de la API.
Output	API con persistencia permanente de datos mediante SQLite y acceso a través de drivers de base de datos.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI y bases de datos.
 
Refactoriza la API para utilizar SQLite.
 
Requisitos:
- Crear una base de datos SQLite.
- Crear la tabla books.
- Mantener los endpoints existentes.
- Persistir los registros en disco.
- Utilizar un driver compatible con Python.
- Mantener la arquitectura Router-Service-Repository.
- Conservar las validaciones existentes.
- Mantener compatibilidad con OpenAPI.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Mantuve la arquitectura Router-Service-Repository e incorporé SQLite dentro de la capa de repositorio. Esta decisión permitió reemplazar el almacenamiento en memoria sin afectar la lógica de negocio ni los endpoints ya existentes, respetando el principio de separación de responsabilidades.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

Las validaciones de entrada continuaron realizándose mediante FastAPI y Pydantic en el borde de la aplicación. La lógica de negocio administró las operaciones sobre libros y el repositorio se encargó exclusivamente de las consultas, inserciones y lecturas desde SQLite.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Migraría a PostgreSQL para escenarios multiusuario, implementaría migraciones de esquema con Alembic, configuraría variables de entorno para la conexión y añadiría mecanismos de respaldo y recuperación de información.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema ocurrió porque los datos seguían almacenándose en memoria mientras SQLite únicamente se utilizaba para consultas de prueba. Al reiniciar la aplicación, los registros desaparecían, demostrando que la persistencia todavía no estaba integrada completamente.

¿Qué aprendiste al corregirlo?

Aprendí la diferencia entre almacenamiento temporal y persistente. También comprendí que la persistencia debe implementarse en todas las operaciones CRUD para garantizar la consistencia de los datos.

¿Qué harías distinto la próxima vez?

Diseñaría primero el modelo relacional y la estructura de tablas antes de implementar la lógica de acceso a datos. Además, incorporaría pruebas automatizadas que verificaran la persistencia después de reinicios de la aplicación.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion21.html
Firma digital: ismaelxool23
Conclusión de la sesión

En esta sesión comprendí la importancia de la persistencia de datos dentro de las aplicaciones web. Aprendí a sustituir estructuras en memoria por una base de datos SQLite, permitiendo que la información sobreviva a reinicios del servidor. También entendí el papel de los drivers de base de datos en la comunicación entre la aplicación y el sistema gestor, así como la relevancia de mantener una arquitectura desacoplada que facilite futuras migraciones hacia motores más robustos como PostgreSQL. Esta práctica marcó la transición de una API de demostración hacia una aplicación con almacenamiento persistente real.

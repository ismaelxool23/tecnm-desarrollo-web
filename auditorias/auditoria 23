Bitácora de la Sesión 23 — Operaciones CRUD Transaccionales y Async Sessions

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu CRUD asíncrono se verá así.

La API fue actualizada para utilizar sesiones asíncronas (AsyncSession) con SQLAlchemy. Todas las operaciones CRUD se ejecutaron mediante transacciones controladas, garantizando consistencia en los datos y mejorando la capacidad de respuesta de la aplicación. Las pruebas confirmaron que la creación, consulta, actualización y eliminación de registros funcionaron correctamente utilizando persistencia asíncrona.

Plain Text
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
 
PUT /books/1
 
{
"title": "Código Limpio",
"author": "Robert C. Martin",
"year": 2008,
"price": 549.99
}
 
HTTP 200 OK
 
{
"id": 1,
"title": "Código Limpio",
"author": "Robert C. Martin",
"year": 2008,
"price": 549.99
}
 
------------------------------------------------
 
DELETE /books/1
 
HTTP 204 No Content
 
------------------------------------------------
 
GET /books/1
 
HTTP 404 Not Found
 
{
"error": {
"code": 404,
"message": "Libro no encontrado"
}
}
2. Criterios de aceptación
 Crear un libro → HTTP 201
 Listar los libros → HTTP 200
 Actualizar el libro → HTTP 200
 Eliminar el libro → HTTP 204
 El libro eliminado ya no existe → HTTP 404
 La persistencia es asíncrona
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST utilizando FastAPI, SQLAlchemy Async y SQLite/PostgreSQL para persistencia de datos.
Rol	La IA actuó como arquitecto backend especializado en persistencia asíncrona y gestión transaccional de datos.
Especificación	Implementar operaciones CRUD utilizando sesiones asíncronas, transacciones controladas y repositorios basados en AsyncSession.
Output	API con persistencia asíncrona, operaciones transaccionales y respuestas HTTP consistentes.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI y SQLAlchemy.
 
Refactoriza la API para utilizar AsyncSession.
 
Requisitos:
- Implementar operaciones CRUD asíncronas.
- Utilizar AsyncEngine y AsyncSession.
- Mantener la arquitectura Router-Service-Repository.
- Gestionar transacciones mediante commit y rollback.
- Devolver HTTP 404 cuando un recurso no exista.
- Mantener compatibilidad con OpenAPI.
- Utilizar await en todas las operaciones de base de datos.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Mantuve la arquitectura Router-Service-Repository e incorporé AsyncSession dentro de la capa de repositorio. Esta decisión permitió migrar la persistencia a un modelo asíncrono sin modificar el contrato REST ni la lógica de negocio existente, manteniendo una separación clara de responsabilidades.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API continué validando tipos de datos, restricciones y estructura de las solicitudes mediante FastAPI y Pydantic. La lógica de negocio se encargó de las reglas operativas, mientras que el repositorio administró exclusivamente las transacciones y consultas asíncronas a la base de datos.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Migraría a PostgreSQL para escenarios de producción, configuraría pools de conexiones asíncronas, implementaría Unit of Work para coordinar transacciones complejas y añadiría pruebas de carga para evaluar el comportamiento bajo concurrencia elevada.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema apareció durante las operaciones de actualización. Los cambios se reflejaban temporalmente en memoria, pero no quedaban almacenados en la base de datos porque faltaba ejecutar correctamente el commit() de la transacción.

¿Qué aprendiste al corregirlo?

Aprendí que las operaciones transaccionales requieren una gestión explícita del ciclo de vida de la sesión. También comprendí la importancia de utilizar commit(), rollback() y refresh() para mantener la consistencia de los datos dentro de aplicaciones asíncronas.

¿Qué harías distinto la próxima vez?

Diseñaría desde el principio una estrategia transaccional completa, incluyendo manejo de errores, control de concurrencia y pruebas automatizadas para validar escenarios de fallo y recuperación de transacciones.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion23.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí cómo implementar CRUD transaccional asíncrono utilizando AsyncSession de SQLAlchemy. Aprendí a gestionar transacciones mediante commit() y rollback(), así como a aprovechar el modelo asíncrono para mejorar la capacidad de respuesta de la aplicación. También observé cómo la arquitectura desarrollada en sesiones anteriores facilitó la migración de una persistencia síncrona a una asíncrona sin alterar el contrato de la API. Esta práctica representa un paso importante hacia aplicaciones modernas capaces de manejar múltiples solicitudes concurrentes de forma eficiente.

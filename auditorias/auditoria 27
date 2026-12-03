Bitácora de la Sesión 27 — Blindaje OWASP: Prevención Total de SQL Injection (SQLi)

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu búsqueda segura se verá así.

La API implementó correctamente consultas parametrizadas mediante SQLAlchemy ORM, evitando la construcción dinámica de sentencias SQL. Las búsquedas normales funcionaron correctamente y los intentos de inyección SQL fueron tratados como simples cadenas de texto, impidiendo el acceso no autorizado a los datos almacenados.

Plain Text
GET /books/search?q=Clean
 
HTTP 200 OK
 
[
{
"id": 1,
"title": "Clean Code"
},
{
"id": 2,
"title": "Clean Architecture"
}
]
 
------------------------------------------------
 
GET /books/search?q=' OR 1=1 --
 
HTTP 200 OK
 
[]
 
La consulta no devuelve toda la tabla.
El texto se interpreta como dato y no como SQL.
 
------------------------------------------------
 
GET /books/1
 
HTTP 200 OK
 
{
"id": 1,
"title": "Clean Code",
"author": "Robert C. Martin"
}
 
------------------------------------------------
 
Consulta segura utilizada
 
SELECT * FROM books
WHERE title LIKE :search_term
 
Parámetro:
search_term = "%Clean%"
2. Criterios de aceptación
 Una búsqueda normal encuentra un libro → HTTP 200
 El payload de inyección no devuelve toda la tabla → HTTP 200
 El acceso por id sigue funcionando → HTTP 200
 La consulta usa parámetros
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST utilizando FastAPI, SQLAlchemy ORM y bases de datos relacionales con mecanismos de protección contra SQL Injection.
Rol	La IA actuó como especialista en seguridad OWASP y protección de aplicaciones web contra ataques de inyección.
Especificación	Implementar búsquedas seguras mediante consultas parametrizadas, evitando concatenación de cadenas SQL y validando adecuadamente las entradas de usuario.
Output	API resistente a ataques SQL Injection, con consultas ORM seguras y respuestas JSON consistentes.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI,
SQLAlchemy y seguridad OWASP.
 
Implementa un buscador de libros seguro.
 
Requisitos:
- Permitir búsquedas por título.
- Utilizar consultas parametrizadas.
- Evitar concatenación manual de SQL.
- Utilizar SQLAlchemy ORM.
- Proteger contra SQL Injection.
- Responder en formato JSON.
- Mantener persistencia en SQLite/PostgreSQL.
- Conservar la arquitectura Router-Service-Repository.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí utilizar consultas a través de SQLAlchemy ORM porque genera automáticamente consultas parametrizadas, reduciendo significativamente el riesgo de SQL Injection. Además, mantiene el código más limpio, portable y fácil de mantener que las consultas SQL construidas manualmente.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé que los parámetros de búsqueda fueran cadenas válidas y cumplieran con los formatos esperados. La lógica de negocio se encargó de ejecutar las búsquedas utilizando filtros ORM seguros, mientras que la base de datos recibió únicamente parámetros previamente controlados.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Añadiría validación avanzada de parámetros de búsqueda, listas blancas para filtros dinámicos, monitoreo de intentos sospechosos, auditoría de consultas y herramientas automáticas de análisis de vulnerabilidades para reforzar aún más la seguridad.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema apareció cuando la búsqueda se implementó mediante concatenación de texto dentro de una consulta SQL. Aunque la funcionalidad parecía correcta, una cadena maliciosa podía modificar la lógica de la consulta y devolver resultados no autorizados.

¿Qué aprendiste al corregirlo?

Aprendí que la principal defensa contra SQL Injection es utilizar consultas parametrizadas y ORMs modernos en lugar de construir sentencias SQL manualmente. También comprendí la importancia de seguir las recomendaciones de OWASP para el manejo seguro de datos proporcionados por los usuarios.

¿Qué harías distinto la próxima vez?

Diseñaría desde el principio todas las operaciones de acceso a datos utilizando ORM o consultas preparadas. Además, incorporaría pruebas de seguridad automatizadas que intenten ejecutar cargas maliciosas para verificar continuamente la resistencia de la aplicación.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion27.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí la gravedad de las vulnerabilidades de SQL Injection (SQLi) y su posición dentro de los riesgos identificados por OWASP. Aprendí a proteger una API utilizando consultas parametrizadas y SQLAlchemy ORM, evitando que las entradas de usuario alteren la lógica interna de las consultas SQL. También entendí que la seguridad debe considerarse desde el diseño inicial de las operaciones de acceso a datos y que las pruebas de ataques controlados son fundamentales para verificar la robustez del sistema. Esta práctica fortaleció significativamente la seguridad de la aplicación al eliminar uno de los vectores de ataque más comunes en aplicaciones web.

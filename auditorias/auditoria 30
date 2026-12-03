Bitácora de la Sesión 30 — Hito 3: API Persistente con ORM, Migraciones y Blindaje OWASP

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu Hito 3 completo se verá así.

La API integró exitosamente persistencia real mediante SQLite y SQLAlchemy ORM, migraciones controladas con Alembic y diversas medidas de seguridad basadas en recomendaciones OWASP. El sistema mantiene los datos después de reinicios, protege las consultas contra SQL Injection y permite el acceso desde orígenes autorizados mediante CORS.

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
 
GET /books/search?q=' OR 1=1 --
 
HTTP 200 OK
 
[]
 
El intento de inyección es tratado
como una cadena normal.
 
------------------------------------------------
 
GET /books
 
Origin: http://localhost:3000
 
HTTP 200 OK
 
Headers:
 
Access-Control-Allow-Origin:
http://localhost:3000
 
------------------------------------------------
 
GET /health
 
HTTP 200 OK
 
{
"status": "ok",
"database": "connected"
}
 
------------------------------------------------
 
Verificación SQLite
 
SELECT * FROM books;
 
1 | Clean Code | Robert C. Martin | 2008 | 499.99
 
Los datos permanecen después
de reiniciar la aplicación.
2. Criterios de aceptación
 Crear un libro persistente → HTTP 201
 Listar los libros persistidos → HTTP 200
 La búsqueda resiste inyección → HTTP 200
 CORS autoriza el origen permitido → HTTP 200
 El healthcheck responde → HTTP 200
 Hay persistencia real
 CORS está configurado
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST completa utilizando FastAPI, SQLAlchemy ORM, SQLite, Alembic y medidas de seguridad OWASP.
Rol	La IA actuó como arquitecto backend y especialista en persistencia, seguridad y despliegue de APIs.
Especificación	Integrar persistencia real, ORM, migraciones de base de datos, protección contra inyecciones SQL y configuración segura de CORS dentro de una única aplicación.
Output	API persistente, segura, documentada y preparada para entornos cercanos a producción.
Prompt que utilicé
Plain Text
Actúa como un arquitecto backend experto en FastAPI.
 
Construye una API persistente para administración de libros.
 
Requisitos:
- Utilizar SQLAlchemy ORM.
- Implementar persistencia mediante SQLite.
- Configurar migraciones con Alembic.
- Implementar búsquedas seguras contra SQL Injection.
- Configurar CORS para clientes autorizados.
- Mantener arquitectura Router-Service-Repository.
- Utilizar AsyncSession.
- Implementar endpoint /health.
- Mantener compatibilidad con OpenAPI.
- Seguir buenas prácticas OWASP.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Mantuve la arquitectura Router-Service-Repository porque permitió incorporar nuevas tecnologías sin modificar el contrato de la API. Las responsabilidades permanecieron claramente separadas: los routers gestionaron HTTP, los servicios la lógica de negocio y los repositorios el acceso a la base de datos mediante ORM.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé formatos de entrada, restricciones de datos, autenticación, autorización y políticas CORS. La lógica de negocio gestionó operaciones CRUD, búsquedas, relaciones entre entidades y reglas de persistencia utilizando SQLAlchemy y transacciones seguras.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Migraría a PostgreSQL para producción, incorporaría monitoreo centralizado, despliegue mediante contenedores Docker, pruebas automatizadas de seguridad y pipelines CI/CD que ejecuten migraciones y verificaciones antes de cada liberación.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer inconveniente ocurrió durante las búsquedas. Inicialmente se utilizaba una construcción de consulta insegura que permitía alterar la lógica SQL mediante entradas manipuladas. Aunque las pruebas funcionales eran correctas, las pruebas de seguridad detectaron el riesgo.

¿Qué aprendiste al corregirlo?

Aprendí que una aplicación no puede considerarse completa únicamente porque funcione correctamente. También debe ser resistente a ataques comunes como SQL Injection, errores de configuración CORS y problemas de persistencia que comprometan la disponibilidad o integridad de los datos.

¿Qué harías distinto la próxima vez?

Planificaría los requisitos funcionales y no funcionales desde el inicio. Incorporaría seguridad, persistencia y monitoreo como parte del diseño base del proyecto para evitar refactorizaciones posteriores.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion30.html
Firma digital: ismaelxool23
Conclusión de la sesión

El Hito 3 representó la consolidación de los conocimientos adquiridos desde las sesiones 21 a 30. La aplicación evolucionó desde una API básica hacia una solución con persistencia real mediante ORM, migraciones controladas, consultas optimizadas, transacciones ACID y mecanismos de seguridad alineados con OWASP, incluyendo protección frente a SQL Injection, CORS y CSRF. Además, la arquitectura en capas permitió integrar todas estas capacidades manteniendo un diseño modular y escalable. Este hito constituye una aproximación muy cercana a las prácticas utilizadas en el desarrollo profesional de servicios backend modernos.

Bitácora de la Sesión 11 — Arquitectura en Capas: Router, Servicio y Capa de Datos

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: El mismo contrato, ahora repartido en capas.

La API mantuvo el mismo comportamiento funcional de las sesiones anteriores, pero fue reorganizada siguiendo una arquitectura en capas. La responsabilidad de recibir peticiones quedó en el router, la lógica de negocio se movió al servicio y el acceso a datos se concentró en el repositorio. Todas las pruebas del Validation Harness continuaron siendo exitosas.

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
 
POST /books
 
{
"title": "AB",
"author": "Autor",
"year": 2024,
"price": 100
}
 
HTTP 422 Unprocessable Entity
2. Criterios de aceptación
 El listado inicia vacío → HTTP 200
 El servicio crea un libro → HTTP 201
 El listado conserva el contrato → HTTP 200
 La validación del router sigue funcionando → HTTP 422
 Existe la capa de router
 La app incluye el router
 Existe la capa de servicio
 Existe la capa de repositorio
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST en FastAPI utilizando una arquitectura en capas compuesta por Router, Servicio y Repositorio.
Rol	La IA actuó como arquitecto de software y asesor en diseño de aplicaciones backend escalables.
Especificación	Reorganizar la API existente separando responsabilidades entre la capa de presentación, lógica de negocio y acceso a datos, manteniendo el mismo contrato HTTP.
Output	API modular con separación de responsabilidades, conservando validaciones, respuestas HTTP y documentación OpenAPI.
Prompt que utilicé
Plain Text
Actúa como un arquitecto de software especializado en FastAPI.
 
Refactoriza una API REST utilizando arquitectura en capas.
 
Requisitos:
- Crear una capa Router para exponer endpoints.
- Crear una capa Service para la lógica de negocio.
- Crear una capa Repository para acceso a datos.
- Mantener el mismo contrato HTTP existente.
- Conservar las validaciones de Pydantic.
- Mantener compatibilidad con OpenAPI.
- Seguir principios de separación de responsabilidades.
 
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí una arquitectura en tres capas:

Router: recibe y responde solicitudes HTTP.
Service: contiene las reglas de negocio.
Repository: administra la persistencia y búsqueda de datos.

Esta estructura mejora la organización del código, evita dependencias innecesarias y facilita futuras ampliaciones del proyecto.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el router permanecieron las validaciones automáticas de FastAPI y Pydantic, incluyendo formatos, restricciones y tipos de datos. En la capa de servicio coloqué las reglas de negocio relacionadas con la creación, consulta y modificación de libros. El repositorio quedó encargado únicamente de almacenar y recuperar información.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Agregaría interfaces o contratos para los repositorios, inyección de dependencias y persistencia real mediante una base de datos. También implementaría pruebas unitarias independientes para cada capa con el fin de facilitar el mantenimiento y la evolución del sistema.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema apareció al mover la lógica hacia la capa de servicio. Algunas rutas seguían accediendo directamente a la colección de datos, rompiendo el principio de separación de responsabilidades.

¿Qué aprendiste al corregirlo?

Aprendí que una arquitectura en capas no consiste únicamente en crear carpetas o archivos separados, sino en definir responsabilidades claras y evitar que una capa conozca detalles internos de otra.

¿Qué harías distinto la próxima vez?

Planificaría la arquitectura antes de implementar los endpoints. De esta forma definiría desde el inicio las responsabilidades de cada componente y reduciría el esfuerzo de refactorización posterior.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion11.html
Firma digital: ismaelxool23
Conclusión de la sesión

Esta sesión permitió comprender la importancia de la separación de responsabilidades dentro de una aplicación web. Al dividir el sistema en capas de Router, Servicio y Repositorio, el código se volvió más modular, mantenible y escalable. Además, se comprobó que es posible mejorar la arquitectura interna sin modificar el contrato REST consumido por los clientes, uno de los principios fundamentales del desarrollo profesional de APIs.

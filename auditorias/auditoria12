Bitácora de la Sesión 12 — Inyección de Dependencias (FastAPI Depends / Contenedor IoC)

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu endpoint recibirá el repositorio inyectado.

La API fue refactorizada para utilizar Inyección de Dependencias mediante Depends() de FastAPI. Los endpoints dejaron de crear manualmente sus dependencias y comenzaron a recibir instancias del repositorio a través de funciones proveedoras. El comportamiento funcional de la API se mantuvo sin cambios y todas las pruebas fueron exitosas.

Plain Text
GET /diagnostics
 
HTTP 200 OK
 
{
"repository": "MemoryBookRepository",
"injected": true
}
 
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
 El diagnóstico revela el repositorio inyectado → HTTP 200
 El endpoint inyectado crea un libro → HTTP 201
 El repositorio conserva el estado → HTTP 200
 La validación sigue en el borde → HTTP 422
 El endpoint usa Depends
 Existe la función de inyección
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST en FastAPI aplicando Inyección de Dependencias mediante el sistema Depends() incluido en el framework.
Rol	La IA actuó como arquitecto backend especializado en desacoplamiento, mantenibilidad y buenas prácticas de diseño de software.
Especificación	Implementar proveedores de dependencias para inyectar repositorios y servicios dentro de los endpoints sin crear instancias directamente.
Output	API desacoplada, modular y preparada para sustituir implementaciones sin modificar los controladores HTTP.
Prompt que utilicé
Plain Text
Actúa como un arquitecto de software experto en FastAPI.
 
Refactoriza la API para utilizar Inyección de Dependencias.
 
Requisitos:
- Utilizar Depends() en los endpoints.
- Crear funciones proveedoras para los repositorios.
- Mantener la arquitectura Router-Service-Repository.
- Evitar crear dependencias directamente dentro de los endpoints.
- Conservar las validaciones existentes.
- Mantener compatibilidad con OpenAPI.
- Facilitar futuras pruebas unitarias.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Mantuve la arquitectura de tres capas (Router, Service y Repository) e incorporé una capa de inyección mediante funciones proveedoras. Los routers reciben los servicios a través de Depends() y los servicios reciben los repositorios mediante el mismo mecanismo. Esto permite reemplazar implementaciones fácilmente sin modificar el resto del sistema.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

Las validaciones de entrada continuaron realizándose en el borde de la aplicación usando FastAPI y Pydantic. La lógica de negocio permaneció en la capa de servicio, mientras que el acceso a datos quedó exclusivamente en el repositorio. La inyección de dependencias se encargó únicamente de suministrar las instancias necesarias.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría interfaces abstractas para los repositorios y configuraría un contenedor IoC más avanzado para permitir cambios dinámicos entre repositorios en memoria, bases de datos SQL o servicios externos sin afectar los controladores.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema surgió porque cada solicitud creaba una nueva instancia del repositorio. Como resultado, los libros creados desaparecían al realizar una nueva consulta y el estado no se conservaba entre peticiones.

¿Qué aprendiste al corregirlo?

Aprendí que la inyección de dependencias no consiste únicamente en proporcionar objetos, sino también en controlar correctamente su ciclo de vida. La forma en que se crean y comparten las instancias afecta directamente al comportamiento del sistema.

¿Qué harías distinto la próxima vez?

Diseñaría desde el principio las dependencias y sus alcances (scope) antes de implementar la lógica de negocio. Esto evitaría problemas relacionados con la persistencia de estado y facilitaría la creación de pruebas automatizadas.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion12.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí cómo la Inyección de Dependencias ayuda a desacoplar los componentes de una aplicación web. Al utilizar Depends() en FastAPI, los endpoints dejan de depender de implementaciones concretas y pasan a trabajar con dependencias suministradas externamente. Esto mejora la reutilización, facilita las pruebas unitarias y permite reemplazar componentes sin modificar la lógica principal de la aplicación. Además, comprobé cómo este enfoque se integra naturalmente con la arquitectura en capas desarrollada en las sesiones anteriores.

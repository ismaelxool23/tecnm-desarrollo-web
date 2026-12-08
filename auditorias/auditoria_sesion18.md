Bitácora de la Sesión 18 — Rate Limiting, Throttling y Prevención de Abuso

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu límite de peticiones se verá así.

La API implementó correctamente un mecanismo de Rate Limiting para controlar la cantidad de solicitudes que un cliente puede realizar dentro de una ventana de tiempo determinada. Las primeras tres solicitudes fueron aceptadas y la cuarta fue bloqueada con el código HTTP 429 (Too Many Requests), evitando el abuso de recursos del servidor.

Plain Text
GET /limited-resource
 
Petición #1
 
HTTP 200 OK
 
{
"message": "Petición permitida"
}
 
------------------------------------------------
 
GET /limited-resource
 
Petición #2
 
HTTP 200 OK
 
{
"message": "Petición permitida"
}
 
------------------------------------------------
 
GET /limited-resource
 
Petición #3
 
HTTP 200 OK
 
{
"message": "Petición permitida"
}
 
------------------------------------------------
 
GET /limited-resource
 
Petición #4
 
HTTP 429 Too Many Requests
 
{
"error": {
"code": 429,
"message": "Límite de solicitudes excedido. Intente nuevamente más tarde."
}
}
2. Criterios de aceptación
 Primera petición permitida → HTTP 200
 Segunda petición permitida → HTTP 200
 Tercera petición permitida → HTTP 200
 La cuarta petición se limita → HTTP 429
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST en FastAPI implementando mecanismos de protección contra abuso mediante Rate Limiting y Throttling.
Rol	La IA actuó como especialista en seguridad, rendimiento y protección de servicios web.
Especificación	Limitar el número de solicitudes permitidas por cliente durante una ventana de tiempo definida y responder con HTTP 429 cuando se supere el límite.
Output	API protegida contra abuso mediante control de frecuencia de solicitudes y respuestas HTTP consistentes.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI.
 
Implementa Rate Limiting en una API REST.
 
Requisitos:
- Permitir únicamente 3 solicitudes por cliente.
- Identificar clientes mediante IP o Request ID.
- Rechazar solicitudes que excedan el límite.
- Responder con HTTP 429 Too Many Requests.
- Mantener respuestas JSON consistentes.
- Integrar la solución con middleware o dependencias.
- Registrar los eventos de limitación.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí implementar el control de acceso mediante middleware porque permite interceptar todas las solicitudes antes de llegar a los endpoints. Esta estrategia centraliza la lógica de protección y permite aplicar límites uniformes en toda la aplicación.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé el número de solicitudes realizadas por cada cliente dentro de la ventana de tiempo configurada. La lógica de negocio permaneció enfocada únicamente en el procesamiento de recursos, sin preocuparse por la protección contra abuso.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría límites diferenciados según roles de usuario, tipos de endpoints y planes de servicio. También incorporaría almacenamiento distribuido mediante Redis para soportar múltiples instancias de la aplicación en producción.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema ocurrió porque el contador de solicitudes nunca se reiniciaba después de transcurrido el tiempo límite, provocando que los usuarios quedaran bloqueados permanentemente tras alcanzar el máximo permitido.

¿Qué aprendiste al corregirlo?

Aprendí que un sistema de Rate Limiting requiere no solo contar peticiones, sino también administrar correctamente ventanas temporales y reinicios de contadores. La gestión del tiempo es tan importante como el conteo de solicitudes.

¿Qué harías distinto la próxima vez?

Diseñaría desde el principio el algoritmo de limitación considerando escalabilidad, persistencia y escenarios distribuidos. También documentaría claramente los encabezados relacionados con límites de consumo para facilitar la integración de clientes.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion18.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí la importancia del Rate Limiting y el Throttling como mecanismos fundamentales para proteger una API contra abusos, ataques de fuerza bruta y consumo excesivo de recursos. Aprendí a limitar la cantidad de solicitudes permitidas dentro de una ventana temporal y a utilizar el código HTTP 429 (Too Many Requests) para informar al cliente cuando se supera el límite establecido. Además, observé cómo estas técnicas mejoran la disponibilidad, estabilidad y seguridad de los servicios web modernos, convirtiéndose en una práctica esencial para aplicaciones desplegadas en entornos reales de producción.

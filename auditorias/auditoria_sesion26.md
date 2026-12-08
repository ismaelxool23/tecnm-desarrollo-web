Bitácora de la Sesión 26 — Transacciones ACID, Aislamiento y Rollback

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu préstamo transaccional se verá así.

La API implementó correctamente una operación transaccional para el préstamo de libros. Cada préstamo verificó la disponibilidad de ejemplares antes de descontar existencias. Cuando se intentó realizar un préstamo sin stock disponible, la operación fue revertida mediante rollback, evitando inconsistencias en la base de datos.

Plain Text
GET /books/1
 
HTTP 200 OK
 
{
"id": 1,
"title": "Clean Code",
"stock": 1
}
 
------------------------------------------------
 
POST /loans
 
{
"book_id": 1,
"user_id": 100
}
 
HTTP 201 Created
 
{
"loan_id": 1,
"book_id": 1,
"status": "approved"
}
 
------------------------------------------------
 
GET /books/1
 
HTTP 200 OK
 
{
"id": 1,
"title": "Clean Code",
"stock": 0
}
 
------------------------------------------------
 
POST /loans
 
{
"book_id": 1,
"user_id": 101
}
 
HTTP 409 Conflict
 
{
"error": {
"code": 409,
"message": "No hay existencias disponibles"
}
}
 
------------------------------------------------
 
GET /books/1
 
HTTP 200 OK
 
{
"id": 1,
"title": "Clean Code",
"stock": 0
}
2. Criterios de aceptación
 El libro inicia con un ejemplar → HTTP 200
 El primer préstamo se completa → HTTP 201
 El stock quedó en cero → HTTP 200
 El segundo préstamo falla con 409 → HTTP 409
 El stock no quedó negativo → HTTP 200
 La operación usa una transacción
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST en FastAPI utilizando SQLAlchemy Async, transacciones y persistencia relacional.
Rol	La IA actuó como arquitecto backend especializado en integridad transaccional y consistencia de datos.
Especificación	Implementar una operación de préstamo que actualice existencias y registre préstamos utilizando transacciones ACID con soporte de rollback ante errores.
Output	API capaz de ejecutar operaciones atómicas garantizando consistencia e integridad de datos.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI,
SQLAlchemy y bases de datos transaccionales.
 
Implementa un sistema de préstamos.
 
Requisitos:
- Un libro tiene stock disponible.
- Registrar préstamos en una tabla loans.
- Descontar existencias al prestar.
- Utilizar transacciones ACID.
- Aplicar rollback si no existe stock.
- Evitar cantidades negativas.
- Responder con HTTP 409 cuando no existan ejemplares.
- Mantener persistencia asíncrona.
 
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Implementé la operación de préstamo dentro de la capa de servicio utilizando una única transacción. Tanto el registro del préstamo como la actualización del inventario se ejecutaron como una unidad indivisible. Esto garantiza que ambas operaciones ocurran juntas o ninguna se aplique.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé formatos de entrada, identificadores y restricciones básicas de los datos. La lógica de negocio verificó la disponibilidad del libro, administró las existencias y decidió cuándo confirmar (commit) o revertir (rollback) la transacción.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría bloqueo optimista o pesimista para escenarios de alta concurrencia, auditoría de transacciones, historial de movimientos de inventario y métricas de monitoreo para detectar conflictos o intentos de acceso simultáneo.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer error ocurrió cuando dos solicitudes consecutivas lograban descontar existencias simultáneamente. Como resultado, el stock terminaba con valores negativos, algo incompatible con las reglas de negocio.

¿Qué aprendiste al corregirlo?

Aprendí que las transacciones no solo sirven para agrupar operaciones, sino también para proteger la integridad de los datos frente a errores y accesos concurrentes. También comprendí mejor los principios ACID, especialmente Atomicidad y Consistencia.

¿Qué harías distinto la próxima vez?

Diseñaría desde el principio las operaciones críticas como transacciones completas e identificaría los escenarios donde pueden existir conflictos de concurrencia para contemplarlos desde las fases iniciales del desarrollo.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion26.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí la importancia de las transacciones ACID para garantizar la integridad de los datos en aplicaciones reales. Aprendí cómo utilizar commit y rollback para asegurar que un conjunto de operaciones se ejecute completamente o no se aplique en absoluto. También entendí que los niveles de aislamiento ayudan a controlar problemas de concurrencia cuando múltiples usuarios interactúan simultáneamente con la misma información. Esta práctica reforzó conceptos esenciales para construir sistemas robustos, especialmente en escenarios donde los errores podrían provocar inconsistencias críticas en la base de datos.

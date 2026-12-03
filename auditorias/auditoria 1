Bitácora de la Sesión 01 — Encuadre, Diagnóstico HTTP y Servidores en la Nube

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu servidor responderá exactamente así.

La API se ejecutó correctamente y respondió a las solicitudes realizadas durante las pruebas. Los endpoints devolvieron los códigos HTTP esperados y las respuestas en formato JSON.

Plain Text
GET /health
HTTP 200 OK
{"status":"ok"}
 
POST /echo
HTTP 200 OK
{"message":"Hola mundo"}
 
POST /echo (JSON inválido)
HTTP 422 Unprocessable Entity
 
GET /echo
HTTP 405 Method Not Allowed
2. Criterios de aceptación
 El servidor está vivo y responde JSON → HTTP 200
 El eco devuelve el mensaje recibido → HTTP 200
 Un JSON roto no tumba el servidor → HTTP 422
 El método incorrecto se rechaza con 405 → HTTP 405
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST con FastAPI en un entorno de nube utilizando Python 3.
Rol	La IA actuó como asistente técnico especializado en desarrollo backend y validación de APIs.
Especificación	Crear endpoints que respondieran en formato JSON, validaran entradas, devolvieran códigos HTTP correctos y manejaran errores sin detener el servidor.
Output	Código funcional de la API, respuestas JSON estructuradas y validación mediante pruebas HTTP.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI.
Crea una API con un endpoint GET /health que responda
{"status":"ok"} y un endpoint POST /echo que reciba un JSON
con el campo "message" y devuelva el mismo mensaje.
Implementa validación automática y códigos HTTP correctos.
 
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí una estructura simple basada en FastAPI, con un endpoint para verificar el estado del servicio y otro para realizar pruebas de envío y recepción de datos. Esta organización facilita las pruebas iniciales y el mantenimiento del proyecto.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé que las solicitudes tuvieran un formato JSON correcto y que incluyeran los campos requeridos. La lógica de negocio quedó limitada al procesamiento y devolución del mensaje recibido.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Agregaría documentación más detallada, versionamiento de la API, autenticación mediante tokens, manejo estandarizado de errores y pruebas automatizadas para facilitar la integración con otros sistemas.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

Inicialmente falló la prueba del endpoint /echo porque el JSON enviado no coincidía exactamente con la estructura esperada por el modelo de datos.

¿Qué aprendiste al corregirlo?

Aprendí la importancia de definir claramente los esquemas de entrada y aprovechar las validaciones automáticas de FastAPI para detectar errores desde el inicio.

¿Qué harías distinto la próxima vez?

Diseñaría primero el contrato de la API y los modelos de datos antes de implementar los endpoints para reducir errores y agilizar las pruebas.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web


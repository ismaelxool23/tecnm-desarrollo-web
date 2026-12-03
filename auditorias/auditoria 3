Bitácora de la Sesión 03 — Headers, Content-Type y Negociación de Contenido

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [Número de control]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu API negociará el formato exactamente así.

La API validó correctamente los encabezados HTTP Content-Type y Accept, permitiendo únicamente peticiones y respuestas en formato JSON. Los códigos de estado HTTP correspondieron a los escenarios definidos en la práctica.

Plain Text
POST /books
Content-Type: application/json
HTTP 201 Created
 
POST /books
Content-Type: text/plain
HTTP 415 Unsupported Media Type
 
GET /books
Accept: application/xml
HTTP 406 Not Acceptable
 
GET /books
Accept: application/json
HTTP 200 OK
[
{
"id": 1,
"title": "Clean Code",
"author": "Robert C. Martin"
}
]
2. Criterios de aceptación
 POST válido en JSON → HTTP 201
 POST en texto plano se rechaza con 415 → HTTP 415
 GET que pide XML se rechaza con 406 → HTTP 406
 GET que acepta JSON responde 200 → HTTP 200
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST con FastAPI y Python 3, enfocada en el manejo de encabezados HTTP y la negociación de contenido.
Rol	La IA actuó como arquitecto de APIs REST y asesor técnico en validación de protocolos HTTP.
Especificación	Implementar validaciones para los encabezados Content-Type y Accept, aceptar únicamente JSON y responder con los códigos HTTP 201, 200, 406 y 415 según el caso.
Output	API funcional con respuestas JSON y manejo correcto de negociación de contenido mediante encabezados HTTP.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI.
 
Crea una API REST que acepte únicamente contenido JSON.
 
Requisitos:
- Validar el encabezado Content-Type en peticiones POST.
- Rechazar formatos distintos a application/json con HTTP 415.
- Validar el encabezado Accept en peticiones GET.
- Rechazar solicitudes que pidan XML u otros formatos no soportados con HTTP 406.
- Responder siempre en formato JSON.
- Utilizar códigos HTTP apropiados.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí una API REST sencilla con validaciones centralizadas para los encabezados HTTP. Esto permitió separar claramente la validación del protocolo de la lógica del recurso y mantener un diseño fácil de escalar.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé los encabezados Content-Type y Accept, verificando que el cliente enviara y solicitara datos en formato JSON. La lógica de negocio quedó enfocada únicamente en el manejo de los recursos y datos de la aplicación.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Añadiría soporte para múltiples formatos de salida como XML o CSV, documentaría explícitamente los encabezados requeridos y establecería estándares de versionamiento para evitar problemas de compatibilidad.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

Inicialmente falló la validación del encabezado Accept, ya que la API respondía con JSON aun cuando el cliente solicitaba XML, devolviendo un código 200 en lugar de 406.

¿Qué aprendiste al corregirlo?

Aprendí que la negociación de contenido es una responsabilidad importante de las APIs REST y que los encabezados HTTP permiten que cliente y servidor acuerden el formato de intercambio de información.

¿Qué harías distinto la próxima vez?

Definiría desde el inicio todos los encabezados admitidos y las respuestas esperadas para cada escenario, implementando pruebas automatizadas desde las primeras etapas del desarrollo.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion03.html
Firma digital: ismaelxool23

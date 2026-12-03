Bitácora de la Sesión 19 — Sanitización de Entradas, Prevención de XSS e Inyecciones

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu API neutralizará el HTML peligroso.

La API implementó correctamente mecanismos de sanitización para neutralizar contenido potencialmente peligroso antes de almacenarlo o devolverlo al cliente. Los comentarios normales se almacenaron sin modificaciones, mientras que el HTML y los scripts potencialmente maliciosos fueron convertidos a texto seguro, evitando riesgos de Cross-Site Scripting (XSS).

Plain Text
POST /comments
 
{
"author": "Ismael",
"content": "Excelente libro de programación."
}
 
HTTP 201 Created
 
{
"author": "Ismael",
"content": "Excelente libro de programación."
}
 
------------------------------------------------
 
POST /comments
 
{
"author": "Usuario",
"content": "<script>alert('XSS')</script>Muy buen libro"
}
 
HTTP 201 Created
 
{
"author": "Usuario",
"content": "&lt;script&gt;alert('XSS')&lt;/script&gt;Muy buen libro"
}
 
------------------------------------------------
 
GET /comments
 
HTTP 200 OK
 
[
{
"author": "Ismael",
"content": "Excelente libro de programación."
},
{
"author": "Usuario",
"content": "&lt;script&gt;alert('XSS')&lt;/script&gt;Muy buen libro"
}
]
2. Criterios de aceptación
 Un comentario normal se guarda → HTTP 201
 El script se neutraliza → HTTP 201
 El listado tampoco devuelve scripts → HTTP 200
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST en FastAPI aplicando sanitización de entradas y protección contra ataques XSS e inyecciones.
Rol	La IA actuó como especialista en seguridad de aplicaciones web y validación de entradas de usuario.
Especificación	Implementar validación y sanitización de comentarios enviados por usuarios, neutralizando contenido HTML o scripts peligrosos antes del almacenamiento y recuperación.
Output	API capaz de almacenar comentarios de forma segura, evitando la ejecución de contenido malicioso y manteniendo respuestas JSON válidas.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI y seguridad web.
 
Implementa un sistema de comentarios seguro.
 
Requisitos:
- Aceptar comentarios enviados por usuarios.
- Sanitizar etiquetas HTML peligrosas.
- Neutralizar scripts potencialmente maliciosos.
- Evitar riesgos de XSS.
- Almacenar solamente contenido seguro.
- Devolver siempre contenido sanitizado.
- Mantener respuestas JSON consistentes.
- Utilizar códigos HTTP apropiados.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí aplicar una capa de sanitización antes del almacenamiento de datos. De esta manera, todo contenido recibido es procesado y limpiado antes de ingresar al sistema, reduciendo el riesgo de almacenar información potencialmente dañina y garantizando que cualquier lectura posterior sea segura.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé formatos, tipos de datos y contenido potencialmente peligroso proveniente de la entrada del usuario. La lógica de negocio quedó encargada únicamente de gestionar la creación y recuperación de comentarios ya sanitizados.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Incorporaría políticas de validación más detalladas, listas blancas de etiquetas HTML permitidas, bibliotecas especializadas de sanitización y análisis de seguridad automatizados dentro del proceso de integración continua para reforzar la protección de la aplicación.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema ocurrió cuando el comentario con etiquetas <script> era almacenado y devuelto exactamente igual que fue recibido. Aunque la API funcionaba correctamente desde el punto de vista funcional, seguía siendo vulnerable a ataques XSS si una aplicación cliente mostraba ese contenido sin protección adicional.

¿Qué aprendiste al corregirlo?

Aprendí que validar tipos de datos no es suficiente para garantizar la seguridad. También es necesario validar y sanear el contenido recibido para evitar que datos aparentemente válidos puedan convertirse en vectores de ataque al ser presentados en interfaces web.

¿Qué harías distinto la próxima vez?

Definiría desde el inicio una estrategia completa de validación y sanitización de entradas, considerando distintos tipos de ataques comunes como XSS, inyección de comandos e inyecciones sobre sistemas de almacenamiento. Además, incorporaría pruebas de seguridad automatizadas desde las primeras fases del desarrollo.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion19.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí la importancia de la sanitización de entradas como mecanismo fundamental para proteger aplicaciones web. Aprendí a identificar riesgos asociados con contenido HTML no confiable y a neutralizar elementos potencialmente peligrosos antes de almacenarlos o mostrarlos a otros usuarios. También entendí que la seguridad debe aplicarse desde la entrada de datos y no únicamente durante la autenticación o autorización. Esta práctica fortaleció el diseño seguro de la API y reforzó conceptos esenciales relacionados con la prevención de vulnerabilidades XSS y otros ataques basados en entradas maliciosas.

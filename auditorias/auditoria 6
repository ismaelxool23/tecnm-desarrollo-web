Bitácora de la Sesión 06 — Validación Estricta, Constraints y Params Query/Body

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tus límites de negocio responderán así.

La API aplicó correctamente las restricciones de validación definidas mediante Pydantic y parámetros de consulta. Los datos que cumplían las reglas de negocio fueron aceptados, mientras que aquellos fuera de los límites establecidos fueron rechazados con código HTTP 422.

Plain Text
POST /books
 
{
"title": "Clean Code",
"author": "Robert C. Martin",
"year": 2008,
"price": 499.99
}
 
HTTP 201 Created
 
POST /books
 
{
"title": "AB",
"author": "Autor",
"year": 2020,
"price": 300
}
 
HTTP 422 Unprocessable Entity
 
POST /books
 
{
"title": "Libro de Prueba",
"author": "Autor",
"year": 3000,
"price": 300
}
 
HTTP 422 Unprocessable Entity
 
POST /books
 
{
"title": "Libro de Prueba",
"author": "Autor",
"year": 2020,
"price": -10
}
 
HTTP 422 Unprocessable Entity
 
GET /books?limit=0
 
HTTP 422 Unprocessable Entity
 
GET /books?limit=5
 
HTTP 200 OK
 
[
{
"title": "Clean Code",
"author": "Robert C. Martin",
"year": 2008,
"price": 499.99
}
]
2. Criterios de aceptación
 Un libro dentro de los límites se crea → HTTP 201
 Un título demasiado corto produce 422 → HTTP 422
 Un año fuera de rango produce 422 → HTTP 422
 Un precio no positivo produce 422 → HTTP 422
 El límite de paginación debe ser al menos 1 → HTTP 422
 Un límite válido responde 200 → HTTP 200
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST utilizando FastAPI, Python 3 y Pydantic v2 para implementar validaciones estrictas y reglas de negocio.
Rol	La IA actuó como especialista en modelado de datos, validación de entradas y diseño de restricciones en APIs REST.
Especificación	Implementar validaciones para longitud mínima de cadenas, rangos numéricos, valores positivos y parámetros de consulta utilizando Constraints y Query Parameters.
Output	API con validación automática, mensajes de error consistentes y respuestas HTTP acordes a las reglas de negocio.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI y Pydantic v2.
 
Crea una API para administrar libros.
 
Requisitos:
- El título debe tener al menos 3 caracteres.
- El año debe estar dentro de un rango válido.
- El precio debe ser mayor que cero.
- El parámetro limit debe ser un entero mayor o igual a 1.
- Utiliza validaciones mediante Constraints.
- Devuelve HTTP 422 cuando una regla de validación no se cumpla.
- Devuelve HTTP 201 cuando el recurso se cree correctamente.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí utilizar modelos Pydantic con restricciones integradas (min_length, gt, ge, le) porque permiten expresar claramente las reglas de negocio dentro del modelo de datos y reducen la necesidad de validaciones manuales.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé formatos, tipos de datos, longitud mínima del título, rango permitido para el año, valores positivos para el precio y parámetros de consulta válidos. La lógica de negocio quedó enfocada únicamente en almacenar y recuperar información.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Agregaría mensajes de error más descriptivos, catálogos de validaciones documentados en OpenAPI y reglas configurables para facilitar la adaptación de la API a diferentes necesidades de negocio.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer error ocurrió con el parámetro limit, ya que inicialmente aceptaba el valor cero y devolvía una colección vacía en lugar de generar un error de validación.

¿Qué aprendiste al corregirlo?

Aprendí que los parámetros de consulta también forman parte de la entrada del sistema y deben validarse con el mismo rigor que el cuerpo de una petición. Además, comprobé que las restricciones automáticas simplifican enormemente la implementación.

¿Qué harías distinto la próxima vez?

Definiría desde el inicio todas las reglas de negocio y sus restricciones para incorporarlas directamente en los modelos y evitar correcciones posteriores durante las pruebas.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion06.html
Firma digital: ismaelxool23

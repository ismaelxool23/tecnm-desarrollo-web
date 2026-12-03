Bitácora de la Sesión 05 — Pydantic v2 / DTOs en PHP y Tipado Estático

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [Número de control]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu DTO aceptará y rechazará exactamente esto.

La API implementó correctamente la validación de datos mediante modelos Pydantic v2. Los tipos de datos fueron verificados automáticamente, se realizó conversión de tipos cuando fue posible y se rechazaron entradas inválidas mediante respuestas HTTP 422.

Plain Text
POST /books
{
"title": "Clean Code",
"author": "Robert C. Martin",
"year": 2008
}
 
HTTP 201 Created
 
POST /books
{
"title": "Clean Architecture",
"author": "Robert C. Martin",
"year": "2017"
}
 
HTTP 201 Created
(year convertido automáticamente a entero)
 
POST /books
{
"title": "Refactoring",
"author": "Martin Fowler",
"year": "dos mil"
}
 
HTTP 422 Unprocessable Entity
 
POST /books
{
"title": "Domain Driven Design",
"author": "Eric Evans",
"year": 2003,
"publisher": "Addison Wesley"
}
 
HTTP 422 Unprocessable Entity
 
GET /books
 
HTTP 200 OK
 
[
{
"title": "Clean Code",
"author": "Robert C. Martin",
"year": 2008
},
{
"title": "Clean Architecture",
"author": "Robert C. Martin",
"year": 2017
}
]
2. Criterios de aceptación
 Un libro válido se crea con 201 → HTTP 201
 La cadena numérica se convierte a entero → HTTP 201
 Un año no numérico produce 422 → HTTP 422
 Un campo extra produce 422 → HTTP 422
 El listado devuelve los libros creados → HTTP 200
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST en FastAPI utilizando Python 3 y Pydantic v2 para validación y tipado de datos.
Rol	La IA actuó como especialista en modelado de datos, validación de entradas y diseño de DTOs.
Especificación	Crear DTOs para representar libros, validar tipos de datos, rechazar atributos no definidos y devolver códigos HTTP adecuados ante errores de validación.
Output	API con modelos tipados, validaciones automáticas y respuestas JSON consistentes.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI y Pydantic v2.
 
Crea un DTO llamado BookDTO con los siguientes campos:
- title: string
- author: string
- year: int
 
Requisitos:
- Validar automáticamente los datos de entrada.
- Permitir conversión de cadenas numéricas a enteros.
- Rechazar valores incompatibles con el tipo esperado.
- Rechazar campos adicionales no definidos.
- Utilizar respuestas JSON.
- Devolver HTTP 422 cuando existan errores de validación.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí utilizar un DTO (Data Transfer Object) mediante un modelo Pydantic porque permite centralizar las reglas de validación, mantener consistencia en los datos y reducir significativamente código repetitivo dentro de los endpoints.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé los tipos de datos, campos requeridos, estructura del JSON y restricciones definidas en el DTO. La lógica de negocio únicamente procesó los datos una vez que habían sido considerados válidos por el modelo.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Agregaría más reglas de validación, documentación detallada de los esquemas JSON, mensajes de error personalizados y ejemplos de peticiones y respuestas para facilitar la integración de terceros.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer error ocurrió al enviar campos adicionales en el JSON. Inicialmente estos campos eran aceptados porque el modelo permitía atributos extra por defecto.

¿Qué aprendiste al corregirlo?

Aprendí la importancia de definir DTOs estrictos para evitar que información no prevista llegue a la lógica de negocio. También comprendí mejor cómo Pydantic v2 realiza validaciones y conversiones automáticas de tipos.

¿Qué harías distinto la próxima vez?

Diseñaría primero los modelos de datos y las reglas de validación antes de implementar los endpoints. Esto permitiría detectar inconsistencias tempranamente y simplificar el desarrollo posterior.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion05.html
Firma digital: ismaelxool23

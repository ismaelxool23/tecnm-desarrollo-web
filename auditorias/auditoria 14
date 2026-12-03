Bitácora de la Sesión 14 — Hashing Seguro de Contraseñas (Bcrypt / Argon2)

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu registro y login se verán así.

La API implementó correctamente el almacenamiento seguro de contraseñas mediante hashing utilizando Bcrypt/Argon2. Durante el registro, las contraseñas nunca fueron almacenadas ni devueltas en texto plano. La autenticación verificó el hash almacenado y respondió adecuadamente según la validez de las credenciales.

Plain Text
POST /register
 
{
"username": "ismael",
"password": "MiPassword123"
}
 
HTTP 201 Created
 
{
"id": 1,
"username": "ismael"
}
 
Nota:
La contraseña no aparece en la respuesta.
El sistema almacenó únicamente el hash.
 
------------------------------------------------
 
POST /login
 
{
"username": "ismael",
"password": "MiPassword123"
}
 
HTTP 200 OK
 
{
"message": "Autenticación exitosa"
}
 
------------------------------------------------
 
POST /login
 
{
"username": "ismael",
"password": "PasswordIncorrecto"
}
 
HTTP 401 Unauthorized
 
{
"error": {
"code": 401,
"message": "Credenciales inválidas"
}
}
 
------------------------------------------------
 
Registro interno
 
username: ismael
password_hash: $2b$12$....
 
Contraseña real:
NO almacenada
 
2. Criterios de aceptación
 El registro responde sin filtrar la contraseña → HTTP 201
 El login correcto autentica → HTTP 200
 La contraseña incorrecta se rechaza → HTTP 401
 Se usa un algoritmo de hashing para contraseñas
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST en FastAPI con autenticación segura utilizando hashing de contraseñas mediante Bcrypt o Argon2.
Rol	La IA actuó como especialista en seguridad de aplicaciones web y autenticación de usuarios.
Especificación	Implementar registro y login utilizando hashes seguros en lugar de almacenar contraseñas en texto plano. Verificar credenciales mediante comparación segura de hashes.
Output	API con autenticación segura, almacenamiento protegido de credenciales y respuestas HTTP consistentes.
Prompt que utilicé
Plain Text
Actúa como un experto en seguridad y FastAPI.
 
Implementa un sistema de registro y autenticación seguro.
 
Requisitos:
- Registrar usuarios con contraseña.
- Nunca almacenar contraseñas en texto plano.
- Utilizar Bcrypt o Argon2 para generar hashes.
- Verificar contraseñas mediante comparación segura.
- Implementar endpoint /register.
- Implementar endpoint /login.
- Responder con HTTP 201 al registrar.
- Responder con HTTP 200 al autenticar.
- Responder con HTTP 401 cuando las credenciales sean inválidas.
- Nunca devolver contraseñas en las respuestas.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Mantuve la arquitectura en capas desarrollada anteriormente (Router → Service → Repository) e incorporé un componente de seguridad encargado exclusivamente del hashing y verificación de contraseñas. Esta separación evita mezclar la lógica de autenticación con la lógica de negocio y facilita futuras mejoras de seguridad.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En el borde de la API validé que el usuario enviara credenciales correctamente estructuradas y que los campos obligatorios estuvieran presentes. La lógica de negocio se encargó de verificar la existencia del usuario, generar el hash durante el registro y comparar hashes durante la autenticación.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría políticas de fortaleza de contraseñas, bloqueo temporal tras múltiples intentos fallidos, autenticación multifactor (MFA), gestión de recuperación de contraseñas y auditoría de accesos para mejorar la seguridad global de la aplicación.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer error ocurrió porque inicialmente la contraseña se devolvía accidentalmente dentro de la respuesta JSON del registro. Aunque el hash estaba siendo generado correctamente, la información sensible seguía expuesta al cliente.

¿Qué aprendiste al corregirlo?

Aprendí que la seguridad no depende únicamente de almacenar hashes en la base de datos. También es necesario controlar cuidadosamente la información que viaja en respuestas, registros y mensajes de depuración para evitar filtraciones de datos sensibles.

¿Qué harías distinto la próxima vez?

Diseñaría desde el principio modelos DTO específicos para entrada y salida, asegurando que campos sensibles como contraseñas, hashes y tokens nunca puedan aparecer accidentalmente en las respuestas de la API.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion14.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí la importancia de proteger adecuadamente las credenciales de los usuarios mediante algoritmos de hashing especializados como Bcrypt o Argon2. Aprendí que las contraseñas nunca deben almacenarse ni transmitirse en texto plano y que el proceso de autenticación debe basarse en la comparación segura de hashes. Además, entendí que la seguridad debe aplicarse en todas las capas de la aplicación, desde el almacenamiento hasta las respuestas enviadas al cliente. Esta práctica fortaleció significativamente la seguridad de la API desarrollada durante el curso.

Bitácora de la Sesión 32 — Despliegue en la Nube (Render / Codespaces) y Variables de Entorno

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu configuración se verá así.

La API fue desplegada exitosamente en un entorno de nube utilizando Render/GitHub Codespaces. La configuración del sistema fue externalizada mediante variables de entorno, eliminando secretos del código fuente y permitiendo configurar distintos ambientes de ejecución sin modificar la aplicación.

Plain Text
GET /config
 
HTTP 200 OK
 
{
"app_name": "Library API",
"environment": "production",
"debug": false
}
 
------------------------------------------------
 
Variables configuradas
 
APP_NAME=Library API
ENVIRONMENT=production
DATABASE_URL=sqlite:///library.db
JWT_SECRET_KEY=********
 
------------------------------------------------
 
Inicio correcto
 
INFO: Application startup complete
 
------------------------------------------------
 
Prueba sin variable obligatoria
 
DATABASE_URL no definida
 
ERROR:
Environment variable DATABASE_URL is required
 
Application startup failed
 
------------------------------------------------
 
Archivo .gitignore
 
.env
.env.*
secrets/
2. Criterios de aceptación
 La configuración no secreta se expone → HTTP 200
 La configuración obligatoria falla rápido
 Variables documentadas
 .env fuera del repositorio
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Despliegue de una API FastAPI en Render/GitHub Codespaces utilizando variables de entorno para configuración y seguridad.
Rol	La IA actuó como ingeniero DevOps y arquitecto de despliegue en la nube.
Especificación	Configurar variables de entorno para separar la configuración del código fuente, validar variables obligatorias y desplegar la aplicación en un entorno cloud.
Output	API desplegada en la nube con configuración segura, portable y fácil de mantener.
Prompt que utilicé
Plain Text
Actúa como un ingeniero DevOps experto en FastAPI y despliegue cloud.
 
Configura una aplicación para ejecutarse en Render o GitHub Codespaces.
 
Requisitos:
- Utilizar variables de entorno para toda la configuración.
- No almacenar secretos en el código fuente.
- Validar variables obligatorias al iniciar la aplicación.
- Configurar un endpoint para visualizar únicamente información no sensible.
- Utilizar archivos .env para desarrollo local.
- Excluir .env mediante .gitignore.
- Preparar la aplicación para producción.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí centralizar toda la configuración mediante una clase Settings utilizando variables de entorno. Esto permite cambiar parámetros entre desarrollo, pruebas y producción sin modificar el código fuente, siguiendo el principio de configuración externa recomendado por aplicaciones cloud modernas.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

Validé que las variables obligatorias estuvieran presentes durante el arranque de la aplicación. La lógica de negocio permaneció independiente de la configuración, consumiendo únicamente valores ya validados por el sistema de configuración centralizada.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría gestión de secretos mediante servicios dedicados, configuraciones independientes por ambiente, despliegues automatizados mediante CI/CD y monitoreo centralizado de variables críticas para facilitar la operación en producción.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema apareció porque algunas configuraciones sensibles, como claves JWT y cadenas de conexión, se encontraban directamente escritas dentro del código fuente. Esto dificultaba la administración entre ambientes y representaba un riesgo de seguridad.

¿Qué aprendiste al corregirlo?

Aprendí que la configuración debe mantenerse separada de la aplicación. También comprendí la importancia de validar variables obligatorias al iniciar el sistema para detectar errores de configuración tempranamente y evitar fallos durante la ejecución.

¿Qué harías distinto la próxima vez?

Definiría desde el inicio un archivo de ejemplo (.env.example) y una documentación completa de variables requeridas. De esta forma cualquier desarrollador podría configurar rápidamente el entorno sin necesidad de revisar el código interno.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion32.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí la importancia de la configuración mediante variables de entorno en aplicaciones desplegadas en la nube. Aprendí a separar la configuración del código fuente, proteger información sensible y preparar la aplicación para ejecutarse en entornos como Render o GitHub Codespaces. También entendí que una aplicación profesional debe ser capaz de detectar configuraciones incompletas desde su fase de arranque y documentar claramente las variables requeridas para su funcionamiento. Esta práctica cerró el ciclo de construcción, seguridad, persistencia y despliegue de la API desarrollada durante el curso, acercándola a un escenario real de producción.

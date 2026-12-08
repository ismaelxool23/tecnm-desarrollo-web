Bitácora de la Sesión 31 — Contenedorización Básica con Docker y Dockerfiles

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu imagen se construirá y ejecutará así.

La API fue empaquetada exitosamente en una imagen Docker reproducible. La aplicación pudo construirse desde un Dockerfile, ejecutarse dentro de un contenedor aislado y exponer el servicio FastAPI mediante Uvicorn. Además, se aplicaron buenas prácticas de seguridad como el uso de un usuario sin privilegios y la exclusión de archivos innecesarios mediante .dockerignore.

Plain Text
docker build -t library-api .
 
[+] Building ...
[+] Successfully built
[+] Successfully tagged library-api:latest
 
------------------------------------------------
 
docker run -p 8000:8000 library-api
 
INFO: Started server process
INFO: Application startup complete
INFO: Uvicorn running on http://0.0.0.0:8000
 
------------------------------------------------
 
GET /health
 
HTTP 200 OK
 
{
"status": "ok",
"database": "connected"
}
 
------------------------------------------------
 
Dockerfile
 
FROM python:3.12-slim
 
WORKDIR /app
 
COPY requirements.txt .
 
RUN pip install --no-cache-dir -r requirements.txt
 
COPY . .
 
RUN useradd -m appuser
 
USER appuser
 
CMD [
"uvicorn",
"app.main:app",
"--host",
"0.0.0.0",
"--port",
"8000"
]
 
------------------------------------------------
 
.dockerignore
 
__pycache__/
.git/
.env
*.db
2. Criterios de aceptación
 Dockerfile reproducible y sin secretos
 Usuario sin privilegios y arranque con uvicorn
 Contexto de construcción limpio
 Dependencias declaradas
3. Mi contrato C-R-E-O
Elemento	Definición
Contexto	Desarrollo de una API REST utilizando FastAPI, Docker y contenedores para empaquetar la aplicación de forma reproducible.
Rol	La IA actuó como ingeniero DevOps y arquitecto de despliegue para aplicaciones backend.
Especificación	Crear un Dockerfile funcional, definir dependencias, excluir archivos innecesarios y ejecutar la API mediante Uvicorn dentro de un contenedor seguro.
Output	Imagen Docker reproducible capaz de ejecutar la API en cualquier entorno compatible con Docker.
Prompt que utilicé
Plain Text
Actúa como un ingeniero DevOps experto en Docker y FastAPI.
 
Crea un Dockerfile para una API REST.
 
Requisitos:
- Utilizar una imagen oficial de Python.
- Instalar dependencias desde requirements.txt.
- Ejecutar FastAPI mediante Uvicorn.
- Utilizar un usuario sin privilegios.
- Excluir archivos innecesarios mediante .dockerignore.
- No incluir secretos dentro de la imagen.
- Exponer el puerto 8000.
- Mantener compatibilidad con SQLite y SQLAlchemy.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí una imagen basada en python:slim porque reduce el tamaño final del contenedor y acelera el proceso de despliegue. Además, separé claramente la instalación de dependencias y la copia del código para aprovechar el sistema de caché de Docker durante futuras reconstrucciones.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

En esta sesión la atención se centró principalmente en el despliegue. Validé que las variables de entorno, dependencias y puertos estuvieran correctamente configurados dentro del contenedor. La lógica de negocio de la API permaneció sin modificaciones y continuó operando dentro del entorno aislado proporcionado por Docker.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría imágenes multi-stage para optimizar aún más el tamaño final, almacenamiento persistente mediante volúmenes Docker, variables de entorno administradas con Docker Compose y escaneo automático de vulnerabilidades en las imágenes antes de cada despliegue.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema apareció porque la aplicación se ejecutaba como usuario root dentro del contenedor. Aunque el funcionamiento era correcto, esto representaba un riesgo de seguridad en caso de que el servicio fuera comprometido.

¿Qué aprendiste al corregirlo?

Aprendí que la contenedorización no consiste únicamente en empaquetar una aplicación. También implica aplicar buenas prácticas de seguridad, minimización de privilegios y control del contenido incluido en la imagen.

¿Qué harías distinto la próxima vez?

Diseñaría desde el principio el entorno de contenedorización junto con la estructura del proyecto. Además, configuraría variables de entorno externas y almacenamiento persistente desde las primeras etapas del desarrollo para facilitar el despliegue en producción.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion31.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí los fundamentos de la contenedorización con Docker y la importancia de crear entornos reproducibles para el desarrollo y despliegue de aplicaciones web. Aprendí a construir imágenes mediante un Dockerfile, gestionar dependencias, utilizar usuarios sin privilegios y reducir riesgos mediante archivos .dockerignore. También entendí cómo Docker facilita la portabilidad de una aplicación al garantizar que se ejecute de la misma manera en distintos equipos y plataformas. Esta práctica representa un paso fundamental hacia procesos modernos de desarrollo, integración continua y despliegue en entornos productivos.

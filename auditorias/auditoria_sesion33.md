
🧪 Sesión 33 · Servidores ASGI / WSGI en Producción (Uvicorn / Nginx)
Desarrollo de Aplicaciones Web (DAB-2201) · TecNM Cancún
Docente: MCC. Iván Márquez Larios (ijmarquezl)
Repositorio: https://github.com/ijmarquezl/tecnm-desarrollo-web

La pregunta de hoy: ¿Quién atiende a miles de usuarios a la vez?

🖥️ Así se verá el resultado final
$ gunicorn -c gunicorn_conf.py app:app
[INFO] Starting gunicorn 21.2.0
[INFO] Listening at: http://0.0.0.0:8000
[INFO] Using worker: uvicorn.workers.UvicornWorker
[INFO] Booting worker with pid: 101
[INFO] Booting worker with pid: 102
[INFO] Booting worker with pid: 103

$ curl -I https://api.ejemplo.com/api/libros
HTTP/2 200
server: nginx
content-type: application/json

nginx.conf: proxy_pass -> 127.0.0.1:8000
gunicorn_conf.py: workers = 2 * cpu_count() + 1
start.sh: sin --reload
En producción no se usa uvicorn --reload: consume memoria y reinicia el proceso en cada cambio.

No hay pasos intermedios. El cuaderno declara el resultado que debe existir al final; tú decides la estructura, los modelos y el orden de tu implementación. La celda de verificación compara tu resultado con este contrato.

🎯 Al finalizar podrás
Configurar workers de Gunicorn/Uvicorn.
Escribir un proxy inverso con Nginx.
Verificar que no se usa --reload en producción.
✅ Criterios de aceptación
El verificador comprobará estos criterios sobre los archivos que produzcas:

Gunicorn usa la fórmula de workers
Nginx hace proxy y limita el cuerpo
Arranque de producción sin reload
La fórmula de workers es la esperada
🧩 El reto
Escribe la configuración de Gunicorn, el proxy inverso de Nginx y el script de arranque para producción.

Requisitos del contrato

gunicorn_conf.py calcula workers = 2 * CPU + 1.
Usa uvicorn.workers.UvicornWorker como clase de worker.
nginx.conf hace proxy_pass hacia la aplicación y activa gzip.
Nginx escucha en el puerto 80 y limita el tamaño del cuerpo.
start.sh arranca con gunicorn y no contiene --reload.
Pista conceptual: La fórmula de workers no es un número mágico: equilibra CPU e I/O. Nginx absorbe la red; Gunicorn atiende la aplicación.

📦 Entregable
Cuaderno en verde y bitácora auditorias/auditoria_sesion33.md con la arquitectura Nginx → Gunicorn → Uvicorn.

⚙️ Preparación del entorno
Ejecuta esta celda una sola vez. Instala las herramientas del track Python / FastAPI y descarga el motor de verificación del repositorio. No necesitas instalar nada en tu computadora: todo corre en Colab.


import os, sys
print("⏳ Preparando el entorno de Desarrollo Web...")
!pip install -q fastapi uvicorn httpx pydantic "passlib[bcrypt]" bcrypt python-jose[cryptography] PyJWT "sqlalchemy[asyncio]" greenlet aiosqlite alembic python-multipart
!wget -q -O verificar.py https://raw.githubusercontent.com/ijmarquezl/tecnm-desarrollo-web/c275993ba69ef2a8cf650b2f127b55c8356279d7/laboratorios/verificar.py
if not os.path.exists("verificar.py") or os.path.getsize("verificar.py") < 1000:
    raise RuntimeError("No se pudo descargar verificar.py. Revisa tu conexión o abre el cuaderno desde el repositorio del curso.")
print("✅ Entorno listo")
print("Python:", sys.version.split()[0])
print("Motor de verificación:", os.path.getsize("verificar.py"), "bytes")

     
⏳ Preparando el entorno de Desarrollo Web...
✅ Entorno listo
Python: 3.13.18
Motor de verificación: 13395 bytes
🧩 El reto: escribe el resultado
Crea el o los archivos del contrato. No hay una plantilla de pasos: el esqueleto solo te da el punto de partida. Todo lo que sigue lo decides tú.

Archivos que debes producir: gunicorn_conf.py, nginx.conf, start.sh

📄 gunicorn_conf.py
Configuración de Gunicorn.


%%writefile gunicorn_conf.py
import multiprocessing

# Fórmula clásica: 2 x núcleos + 1
workers = 2 * multiprocessing.cpu_count() + 1
worker_class = "uvicorn.workers.UvicornWorker"
bind = "127.0.0.1:8000"
timeout = 30

     
Writing gunicorn_conf.py
📄 nginx.conf
Proxy inverso.


%%writefile nginx.conf
events {}

http {
    gzip on;
    gzip_types application/json text/plain text/css application/javascript;

    upstream api {
        server 127.0.0.1:8000;
    }

    server {
        listen 80;
        client_max_body_size 5m;

        location / {
            proxy_pass http://api;
            proxy_set_header Host 
remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
}

     
Writing nginx.conf
📄 start.sh
Script de arranque.


%%writefile start.sh
#!/usr/bin/env bash
set -e
# Arranca la aplicación en modo producción.
exec gunicorn -c gunicorn_conf.py main:app

     
Writing start.sh
🧪 Tu contrato C-R-E-O
Antes de pedir ayuda a la IA, escribe el contrato que describe el resultado. Esto alimenta tu bitácora y te obliga a pensar como arquitecto:

Elemento	Tu definición
Contexto	Framework, versión y restricciones del entorno.
Rol	Qué papel técnico debe asumir el modelo.
Especificación	Rutas, entradas, salidas, validaciones y códigos HTTP.
Output	Qué formato exacto esperas de vuelta.
No pegues código de la IA sin auditarlo. La responsabilidad técnica del resultado es tuya.

🔍 Verificación del resultado
Ejecuta esta celda cuando tu implementación esté lista. La verificación no modifica tu código: solo observa el comportamiento y compara con el contrato. Si algo falla, el mensaje te dice qué esperaba y qué recibió.


from verificar import revisar_archivo, resumen

resultados = []
resultados.append(revisar_archivo("gunicorn_conf.py", regex=["workers\s*=\s*\(?\s*2\s*\*", "cpu_count|multiprocessing", "UvicornWorker"], descripcion="Gunicorn usa la fórmula de workers"))
resultados.append(revisar_archivo("nginx.conf", regex=["proxy_pass\s+http://(127\.0\.0\.1|localhost|api)", "gzip\s+on", "client_max_body_size", "listen\s+80"], descripcion="Nginx hace proxy y limita el cuerpo"))
resultados.append(revisar_archivo("start.sh", exigir=["gunicorn"], prohibir=["--reload"], descripcion="Arranque de producción sin reload"))
resumen(resultados)

     
✅ Gunicorn usa la fórmula de workers
✅ Nginx hace proxy y limita el cuerpo
✅ Arranque de producción sin reload
------------------------------------------------------------------------------
RESULTADO: 3/3 comprobaciones correctas. ¡Resultado logrado!

from verificar import revisar_python, resumen

resultados = []
resultados.append(revisar_python("import multiprocessing\nimport gunicorn_conf as g\nassert g.workers == 2 * multiprocessing.cpu_count() + 1, g.workers\nassert \"UvicornWorker\" in g.worker_class, g.worker_class\n", "La fórmula de workers es la esperada"))
resumen(resultados)

     
✅ La fórmula de workers es la esperada
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!
📝 Cierre y bitácora
Copia la plantilla plantillas/auditoria_sesion33.md a auditorias/auditoria_sesion33.md en tu fork.
Responde con tus palabras:
¿Qué resultado te costó más alcanzar y por qué?
¿Qué decisión de diseño tomaste que no estaba escrita en el contrato?
¿Qué error detectó la verificación que tú no habías previsto?
Haz commit de tu cuaderno ejecutado y de tu bitácora.
La sesión termina cuando el resultado está en verde, no cuando el código "parece funcionar".

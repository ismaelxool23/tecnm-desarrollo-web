
🧪 Sesión 36 · Arquitectura Single Page Application (SPA) Ligera
Desarrollo de Aplicaciones Web (DAB-2201) · TecNM Cancún
Docente: MCC. Iván Márquez Larios (ijmarquezl)
Repositorio: https://github.com/ijmarquezl/tecnm-desarrollo-web

La pregunta de hoy: ¿Cómo navegas entre vistas sin recargar la página?

🖥️ Así se verá el resultado final
http://localhost:8000/#/libros
  -> vista de lista de libros

http://localhost:8000/#/libros/1
  -> vista de detalle del libro 1

http://localhost:8000/#/no-existe
  -> vista 404

Al cambiar el hash no se recarga el documento:
solo se reemplaza el contenido de <div id="app">.
El hash no viaja al servidor: el navegador lo entrega a JavaScript y el ruteador decide.

No hay pasos intermedios. El cuaderno declara el resultado que debe existir al final; tú decides la estructura, los modelos y el orden de tu implementación. La celda de verificación compara tu resultado con este contrato.

🎯 Al finalizar podrás
Implementar un ruteador por hash.
Renderizar una vista según la URL.
Verificar que la navegación no recarga el documento.
✅ Criterios de aceptación
El verificador comprobará estos criterios sobre los archivos que produzcas:

El ruteador escucha el hash y renderiza vistas
La página contiene el contenedor y los enlaces
🧩 El reto
Implementa una SPA ligera con rutas por hash para listar y ver el detalle de libros.

Requisitos del contrato

Escucha el evento hashchange.
La ruta #/libros muestra la lista.
La ruta #/libros/{id} muestra el detalle.
Una ruta desconocida muestra 404.
La vista se renderiza dentro de #app sin recargar la página.
Pista conceptual: El ruteador es una función que lee location.hash, elige una vista y la pinta. Si usas enlaces con href="#/...", el navegador no recarga.

📦 Entregable
Cuaderno en verde y bitácora auditorias/auditoria_sesion36.md con la captura de las tres rutas.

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

Archivos que debes producir: index.html, router.js

📄 index.html
Página única de la SPA.


%%writefile index.html


Biblioteca SPA

  
    Libros
  
  
  



     
Overwriting index.html
📄 router.js
Ruteador y vistas.


%%writefile -a router.js

window.addEventListener("hashchange", renderRoute);
window.addEventListener("DOMContentLoaded", renderRoute);
     
Appending to router.js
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
resultados.append(revisar_archivo("router.js", regex=["hashchange", "location\.hash", "#/libros", "renderRoute|function\s+render", "fetch\(", "app"], descripcion="El ruteador escucha el hash y renderiza vistas"))
resultados.append(revisar_archivo("index.html", exigir=["id=\"app\"", "router.js", "href=\"#/libros\""], descripcion="La página contiene el contenedor y los enlaces"))
resumen(resultados)

     
✅ El ruteador escucha el hash y renderiza vistas
✅ La página contiene el contenedor y los enlaces
------------------------------------------------------------------------------
RESULTADO: 2/2 comprobaciones correctas. ¡Resultado logrado!
📝 Cierre y bitácora
Copia la plantilla plantillas/auditoria_sesion36.md a auditorias/auditoria_sesion36.md en tu fork.
Responde con tus palabras:
¿Qué resultado te costó más alcanzar y por qué?
¿Qué decisión de diseño tomaste que no estaba escrita en el contrato?
¿Qué error detectó la verificación que tú no habías previsto?
Haz commit de tu cuaderno ejecutado y de tu bitácora.
La sesión termina cuando el resultado está en verde, no cuando el código "parece funcionar".

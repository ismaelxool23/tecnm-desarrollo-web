
🧪 Sesión 40 · Hito 4: Demostración API Full-Stack en Producción con SPA
Desarrollo de Aplicaciones Web (DAB-2201) · TecNM Cancún
Docente: MCC. Iván Márquez Larios (ijmarquezl)
Repositorio: https://github.com/ijmarquezl/tecnm-desarrollo-web

La pregunta de hoy: ¿Tu aplicación completa resiste una demostración en vivo?

🖥️ Así se verá el resultado final
GET  /health                     -> 200 {"status":"ok"}
POST /api/libros                -> 201
GET  /api/libros                -> 200
POST /api/token  (ana)          -> 200 + token
GET  /api/perfil (Bearer ana)   -> 200
GET  /api/admin/panel (ana)     -> 403
GET  /api/admin/panel (admin)   -> 200
OPTIONS /api/libros (CORS)      -> 200

RESUMEN: 8/8 casos correctos. ¡Hito 4 listo!
La demo no es un video: es el sistema respondiendo en vivo, con evidencia en el repositorio.

No hay pasos intermedios. El cuaderno declara el resultado que debe existir al final; tú decides la estructura, los modelos y el orden de tu implementación. La celda de verificación compara tu resultado con este contrato.

🎯 Al finalizar podrás
Integrar API, base de datos, seguridad y salud en una demo.
Verificar el flujo completo con un solo comando.
Presentar la evidencia en GitHub y en la nube.
✅ Criterios de aceptación
El verificador ejecutará los casos HTTP y comprobará los archivos del contrato. Todo debe quedar en verde:

El sistema está sano → HTTP 200
Se crea un libro persistente → HTTP 201
El libro se lista → HTTP 200
El usuario se autentica → HTTP 200
El usuario consulta su perfil → HTTP 200
El usuario no entra al panel admin → HTTP 403
El administrador sí entra → HTTP 200
El administrador consulta el panel → HTTP 200
CORS autoriza al cliente → HTTP 200
Cliente SPA presente
El cliente consume la API
🧩 El reto
Integra y demuestra tu API full-stack: persistencia, autenticación, roles, CORS, salud y cliente SPA.

Requisitos del contrato

Usuarios de prueba: ana/secreta (user) y admin/admin123 (admin).
La API usa SQLite y conserva los libros entre peticiones.
Existe login con token y roles admin/user.
El panel admin responde 200 a admin y 403 a user.
CORS autoriza https://app.ejemplo.com.
GET /health responde 200.
El cliente SPA (index.html y app.js) consume la API con fetch.
Pista conceptual: Para la demo, prepara datos de prueba y un guion de tres minutos: salud, crear, listar, login, perfil y panel. Si algo falla, el verificador te dice exactamente qué.

📦 Entregable
Cuaderno en verde, bitácora auditorias/auditoria_sesion40.md, demo en vivo y tag v1.0-final en tu repositorio.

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

Archivos que debes producir: app.py, index.html, app.js

📄 app.py
API completa del hito final.


%%writefile app.py
import os
import sqlite3
from contextlib import contextmanager
from datetime import datetime, timedelta, timezone

import bcrypt
import jwt
from fastapi import Depends, FastAPI, Header, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import FileResponse, JSONResponse
from pydantic import BaseModel

app = FastAPI(title="Biblioteca Full-Stack")

DB_PATH = "biblioteca.db"
SECRET_KEY = os.getenv("SECRET_KEY", "cambia-esta-clave-en-produccion")
ALGORITMO = "HS256"

# --- CORS: orígenes explícitos, nunca "*" ---
app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "https://app.ejemplo.com",
        "http://localhost:8000",
        "http://127.0.0.1:8000",
    ],
    allow_methods=["GET", "POST", "PUT", "DELETE", "OPTIONS"],
    allow_headers=["Authorization", "Content-Type"],
)


# --- Persistencia (SQLite) ---
@contextmanager
def conexion():
    conn = sqlite3.connect(DB_PATH)
    conn.row_factory = sqlite3.Row
    try:
        yield conn
        conn.commit()
    finally:
        conn.close()


def hashear(password: str) -> str:
    return bcrypt.hashpw(password.encode("utf-8"), bcrypt.gensalt()).decode("utf-8")


def verificar(password: str, hash_guardado: str) -> bool:
    return bcrypt.checkpw(password.encode("utf-8"), hash_guardado.encode("utf-8"))


def iniciar_bd() -> None:
    with conexion() as conn:
        conn.execute(
            "CREATE TABLE IF NOT EXISTS libros ("
            "id INTEGER PRIMARY KEY AUTOINCREMENT, titulo TEXT NOT NULL, anio INTEGER)"
        )
        conn.execute(
            "CREATE TABLE IF NOT EXISTS usuarios ("
            "usuario TEXT PRIMARY KEY, password_hash TEXT NOT NULL, rol TEXT NOT NULL)"
        )
        total = conn.execute("SELECT COUNT(*) FROM usuarios").fetchone()[0]
        if total == 0:
            conn.executemany(
                "INSERT INTO usuarios (usuario, password_hash, rol) VALUES (?, ?, ?)",
                [
                    ("ana", hashear("secreta"), "usuario"),
                    ("admin", hashear("admin123"), "admin"),
                ],
            )


iniciar_bd()


# --- Modelos ---
class LibroIn(BaseModel):
    titulo: str
    anio: int | None = None


class LoginIn(BaseModel):
    usuario: str
    password: str


# --- Autenticación y roles ---
def usuario_actual(authorization: str | None = Header(default=None)) -> dict:
    if not authorization or not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Falta el token")
    token = authorization.removeprefix("Bearer ").strip()
    try:
        datos = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITMO])
    except jwt.PyJWTError:
        raise HTTPException(status_code=401, detail="Token inválido o expirado")
    return {"usuario": datos["sub"], "rol": datos["rol"]}


def solo_admin(actual: dict = Depends(usuario_actual)) -> dict:
    if actual["rol"] != "admin":
        raise HTTPException(status_code=403, detail="Se requiere rol admin")
    return actual


# --- Salud ---
@app.get("/health")
def health():
    try:
        with conexion() as conn:
            conn.execute("SELECT 1")
        return {"status": "ok", "db": "ok"}
    except sqlite3.Error:
        return JSONResponse(status_code=503, content={"status": "error", "db": "error"})


# --- Libros ---
@app.post("/api/libros", status_code=201)
def crear_libro(libro: LibroIn):
    with conexion() as conn:
        cursor = conn.execute(
            "INSERT INTO libros (titulo, anio) VALUES (?, ?)", (libro.titulo, libro.anio)
        )
        nuevo_id = cursor.lastrowid
    return {"id": nuevo_id, "titulo": libro.titulo, "anio": libro.anio}


@app.get("/api/libros")
def listar_libros():
    with conexion() as conn:
        filas = conn.execute("SELECT id, titulo, anio FROM libros ORDER BY id").fetchall()
    return {"libros": [dict(f) for f in filas]}


# --- Token, perfil y panel admin ---
@app.post("/api/token")
def obtener_token(datos: LoginIn):
    with conexion() as conn:
        fila = conn.execute(
            "SELECT password_hash, rol FROM usuarios WHERE usuario = ?", (datos.usuario,)
        ).fetchone()
    if fila is None or not verificar(datos.password, fila["password_hash"]):
        raise HTTPException(status_code=401, detail="Credenciales incorrectas")
    expira = datetime.now(timezone.utc) + timedelta(minutes=30)
    token = jwt.encode(
        {"sub": datos.usuario, "rol": fila["rol"], "exp": expira},
        SECRET_KEY,
        algorithm=ALGORITMO,
    )
    return {"access_token": token, "token_type": "bearer"}


@app.get("/api/perfil")
def perfil(actual: dict = Depends(usuario_actual)):
    return actual


@app.get("/api/admin/panel")
def panel_admin(actual: dict = Depends(solo_admin)):
    return {"mensaje": f"Bienvenido al panel, {actual['usuario']}"}


# --- Archivos del cliente ---
@app.get("/", include_in_schema=False)
def pagina_inicio():
    return FileResponse("index.html")


@app.get("/app.js", include_in_schema=False)
def script_cliente():
    return FileResponse("app.js", media_type="application/javascript")

     
Writing app.py
📄 index.html
Cliente SPA.



%%writefile index.html


Biblioteca Full-Stack

  Biblioteca
  
  



     
Writing index.html
📄 app.js
Lógica del cliente.


%%writefile app.js
// Cliente Full-Stack: consume la API con fetch y renderiza la lista.
const lista = document.getElementById("lista");

function cabeceras() {
  const h = { "Content-Type": "application/json" };
  const token = localStorage.getItem("token");
  if (token) {
    h["Authorization"] = `Bearer ${token}`;
  }
  return h;
}

async function iniciarSesion(usuario, password) {
  const respuesta = await fetch("/api/token", {
    method: "POST",
    headers: cabeceras(),
    body: JSON.stringify({ usuario, password }),
  });
  if (!respuesta.ok) {
    throw new Error("Credenciales incorrectas");
  }
  const datos = await respuesta.json();
  localStorage.setItem("token", datos.access_token);
}

async function cargarLibros() {
  try {
    const respuesta = await fetch("/api/libros", { headers: cabeceras() });
    if (!respuesta.ok) {
      throw new Error(`Error ${respuesta.status}`);
    }
    const datos = await respuesta.json();
    lista.innerHTML = "";
    datos.libros.forEach((libro) => {
      const item = document.createElement("li");
      item.textContent = `
{libro.anio ?? "s/f"})`;
      lista.appendChild(item);
    });
  } catch (error) {
    lista.innerHTML = "";
    const item = document.createElement("li");
    item.textContent = `No se pudieron cargar los libros: ${error.message}`;
    lista.appendChild(item);
  }
}

document.addEventListener("DOMContentLoaded", cargarLibros);

     
Overwriting app.js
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


from verificar import probar_http

casos = [{'descripcion': 'El sistema está sano',
  'metodo': 'GET',
  'ruta': '/health',
  'estado': 200,
  'json_contiene': {'status': 'ok'}},
 {'descripcion': 'Se crea un libro persistente',
  'metodo': 'POST',
  'ruta': '/api/libros',
  'json': {'titulo': 'Rayuela', 'anio': 1963},
  'estado': 201,
  'json_contiene': {'id': 1, 'titulo': 'Rayuela'}},
 {'descripcion': 'El libro se lista',
  'metodo': 'GET',
  'ruta': '/api/libros',
  'estado': 200,
  'json_contiene': {'libros': [{'id': 1}]}},
 {'descripcion': 'El usuario se autentica',
  'metodo': 'POST',
  'ruta': '/api/token',
  'json': {'usuario': 'ana', 'password': 'secreta'},
  'estado': 200,
  'guardar': {'token_user': 'access_token'}},
 {'descripcion': 'El usuario consulta su perfil',
  'metodo': 'GET',
  'ruta': '/api/perfil',
  'headers': {'Authorization': 'Bearer {token_user}'},
  'estado': 200},
 {'descripcion': 'El usuario no entra al panel admin',
  'metodo': 'GET',
  'ruta': '/api/admin/panel',
  'headers': {'Authorization': 'Bearer {token_user}'},
  'estado': 403},
 {'descripcion': 'El administrador sí entra',
  'metodo': 'POST',
  'ruta': '/api/token',
  'json': {'usuario': 'admin', 'password': 'admin123'},
  'estado': 200,
  'guardar': {'token_admin': 'access_token'}},
 {'descripcion': 'El administrador consulta el panel',
  'metodo': 'GET',
  'ruta': '/api/admin/panel',
  'headers': {'Authorization': 'Bearer {token_admin}'},
  'estado': 200},
 {'descripcion': 'CORS autoriza al cliente',
  'metodo': 'OPTIONS',
  'ruta': '/api/libros',
  'headers': {'Origin': 'https://app.ejemplo.com', 'Access-Control-Request-Method': 'POST'},
  'estado': 200,
  'headers_contiene': {'access-control-allow-origin': 'https://app.ejemplo.com'},
  'headers_no_contiene': {'access-control-allow-origin': '*'}}]

probar_http(casos, archivo="app.py", limpiar=['biblioteca.db'], env={})

     
==============================================================================
VERIFICACIÓN DEL RESULTADO · 9 casos · app.py
==============================================================================
✅ 01. El sistema está sano
✅ 02. Se crea un libro persistente
✅ 03. El libro se lista
/usr/local/lib/python3.13/dist-packages/jwt/api_jwt.py:149: InsecureKeyLengthWarning: The HMAC key is 31 bytes long, which is below the minimum recommended length of 32 bytes for SHA256. See RFC 7518 Section 3.2.
  return self._jws.encode(
/usr/local/lib/python3.13/dist-packages/jwt/api_jwt.py:370: InsecureKeyLengthWarning: The HMAC key is 31 bytes long, which is below the minimum recommended length of 32 bytes for SHA256. See RFC 7518 Section 3.2.
  decoded = self.decode_complete(
✅ 04. El usuario se autentica
✅ 05. El usuario consulta su perfil
✅ 06. El usuario no entra al panel admin
✅ 07. El administrador sí entra
✅ 08. El administrador consulta el panel
✅ 09. CORS autoriza al cliente
------------------------------------------------------------------------------
RESULTADO: 9/9 casos correctos. ¡Resultado logrado!

from verificar import revisar_archivo, resumen

resultados = []
resultados.append(revisar_archivo("index.html", exigir=["id=\"lista\"", "app.js"], descripcion="Cliente SPA presente"))
resultados.append(revisar_archivo("app.js", regex=["fetch\(", "await\s+.*\.json\(\)", "Authorization"], descripcion="El cliente consume la API"))
resumen(resultados)

     
✅ Cliente SPA presente
✅ El cliente consume la API
------------------------------------------------------------------------------
RESULTADO: 2/2 comprobaciones correctas. ¡Resultado logrado!
📝 Cierre y bitácora
Copia la plantilla plantillas/auditoria_sesion40.md a auditorias/auditoria_sesion40.md en tu fork.
Responde con tus palabras:
¿Qué resultado te costó más alcanzar y por qué?
¿Qué decisión de diseño tomaste que no estaba escrita en el contrato?
¿Qué error detectó la verificación que tú no habías previsto?
Haz commit de tu cuaderno ejecutado y de tu bitácora.
La sesión termina cuando el resultado está en verde, no cuando el código "parece funcionar".

Auditoría · Sesión 40 (Hito 4)
Contrato C-R-E-O
Contexto: Python, FastAPI, Google Colab.
Rol: Desarrollador backend.
Especificación: Cliente HTML y JavaScript servido por la misma API, usuarios de prueba y despliegue con render.yaml. Limitación: las rutas de libros son públicas y las claves de prueba son conocidas.
Output: código comentado y ejecutable.
Salida del verificador
VERIFICACIÓN DEL RESULTADO · 9 casos · app.py
==============================================================================
✅ 01. El sistema está sano
✅ 02. Se crea un libro persistente
✅ 03. El libro se lista
✅ 04. El usuario se autentica
✅ 05. El usuario consulta su perfil
✅ 06. El usuario no entra al panel admin
✅ 07. El administrador sí entra
✅ 08. El administrador consulta el panel
✅ 09. CORS autoriza al cliente
------------------------------------------------------------------------------
RESULTADO: 9/9 casos correctos. ¡Resultado logrado!
✅ Cliente SPA presente
✅ El cliente consume la API
------------------------------------------------------------------------------
RESULTADO: 2/2 comprobaciones correctas. ¡Resultado logrado!
Reflexión
¿Qué resultado te costó más alcanzar y por qué?
¿Qué decisión de diseño tomaste que no estaba escrita en el contrato?
¿Qué error detectó la verificación que no habías previsto?

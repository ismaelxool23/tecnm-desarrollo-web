Auditoría · Sesión 20 (Hito 2)
Contrato C-R-E-O
Contexto: Python, FastAPI, Google Colab.
Rol: Desarrollador backend.
Especificación: Registro con bcrypt, token JWT de 30 minutos con rol y dependencias para perfil (401) y panel admin (403).
Output: código comentado y ejecutable.
Salida del verificador
VERIFICACIÓN DEL RESULTADO · 7 casos · app.py
==============================================================================
✅ 01. Registro sin filtrar contraseñas
✅ 02. Login del usuario registrado
✅ 03. El usuario accede a su perfil
✅ 04. El usuario no entra al panel admin
✅ 05. El administrador obtiene su token
✅ 06. El administrador entra al panel
✅ 07. Sin token no hay acceso
------------------------------------------------------------------------------
RESULTADO: 7/7 casos correctos. ¡Resultado logrado!
Reflexión
¿Qué resultado te costó más alcanzar y por qué?
¿Qué decisión de diseño tomaste que no estaba escrita en el contrato?
¿Qué error detectó la verificación que no habías previsto?

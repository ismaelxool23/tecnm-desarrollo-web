Auditoría · Sesión 10 (Hito 1)
Contrato C-R-E-O
Contexto: Python, FastAPI, Google Colab.
Rol: Desarrollador backend.
Especificación: CRUD de libros en memoria, validación con Pydantic (422), errores 404/405 y esquema en /openapi.json.
Output: código comentado y ejecutable.
Salida del verificador
VERIFICACIÓN DEL RESULTADO · 9 casos · app.py
==============================================================================
✅ 01. Listado inicial vacío
✅ 02. Creación válida
✅ 03. Consulta del libro creado
✅ 04. Actualización del libro
✅ 05. Eliminación del libro
✅ 06. El libro eliminado ya no existe
✅ 07. Validación de datos inválidos
✅ 08. Método no permitido
✅ 09. Contrato OpenAPI disponible
------------------------------------------------------------------------------
RESULTADO: 9/9 casos correctos. ¡Resultado logrado!
Reflexión
¿Qué resultado te costó más alcanzar y por qué?
¿Qué decisión de diseño tomaste que no estaba escrita en el contrato?
¿Qué error detectó la verificación que no habías previsto?

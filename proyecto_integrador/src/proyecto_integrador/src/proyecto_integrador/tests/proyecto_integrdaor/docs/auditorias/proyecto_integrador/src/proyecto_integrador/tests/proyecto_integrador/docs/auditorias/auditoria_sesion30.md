Auditoría · Sesión 30 (Hito 3)
Contrato C-R-E-O
Contexto: Python, FastAPI, Google Colab.
Rol: Desarrollador backend.
Especificación: SQLite con SQLAlchemy, migración inicial con Alembic, búsqueda parametrizada y CORS restringido. Limitación: las rutas de libros son públicas.
Output: código comentado y ejecutable.
Salida del verificador
VERIFICACIÓN DEL RESULTADO · 5 casos · app.py
==============================================================================
✅ 01. Crear un libro persistente
✅ 02. Listar los libros persistidos
✅ 03. La búsqueda resiste inyección
✅ 04. CORS autoriza el origen permitido
✅ 05. El healthcheck responde
------------------------------------------------------------------------------
RESULTADO: 5/5 casos correctos. ¡Resultado logrado!
✅ Hay persistencia real
✅ CORS está configurado
------------------------------------------------------------------------------
RESULTADO: 2/2 comprobaciones correctas. ¡Resultado logrado!
Reflexión
¿Qué resultado te costó más alcanzar y por qué?
¿Qué decisión de diseño tomaste que no estaba escrita en el contrato?
¿Qué error detectó la verificación que no habías previsto?

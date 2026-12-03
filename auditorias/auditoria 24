Bitácora de la Sesión 24 — Migraciones de Base de Datos con Alembic / Phinx

Materia: Desarrollo de Aplicaciones Web (DAB-2201)
 Docente Titular: MCC. Iván Márquez Larios (ijmarquezl)
 Estudiante: Ismael Xool
 Matrícula: [23531063]
 Track: Python/FastAPI
 Fecha: [DD/MM/AAAA]

1. Resultado al que llegué

Resultado esperado: Tu migración se verá así.

La aplicación incorporó un sistema formal de migraciones mediante Alembic, permitiendo controlar los cambios del esquema de la base de datos de manera versionada y reproducible. Se generó una migración para crear la tabla books, se aplicó correctamente sobre la base de datos y posteriormente se verificó que la migración podía revertirse sin errores.

Plain Text
alembic revision --autogenerate -m "create books table"
 
Generating migration...
Migration generated successfully.
 
------------------------------------------------
 
alembic upgrade head
 
INFO Running upgrade
INFO Creating table books
 
Migration applied successfully.
 
------------------------------------------------
 
Verificación SQLite
 
.tables
 
books
alembic_version
 
------------------------------------------------
 
alembic downgrade -1
 
INFO Running downgrade
INFO Dropping table books
 
Migration reverted successfully.
 
------------------------------------------------
 
Verificación SQLite
 
.tables
 
alembic_version
2. Criterios de aceptación
 El modelo Libro existe
 Alembic está configurado
 Env.py conoce los metadatos
 La migración crea y revierte la tabla libros
3. Mi contrato C-R-E-O
Elemento	Definición
Context	Desarrollo de una API REST con FastAPI, SQLAlchemy y Alembic para control de versiones del esquema de base de datos.
Rol	La IA actuó como arquitecto backend y especialista en administración evolutiva de bases de datos.
Especificación	Configurar Alembic, conectar los metadatos de SQLAlchemy y generar migraciones automáticas para administrar cambios estructurales de la base de datos.
Output	Sistema de migraciones funcional capaz de crear, actualizar y revertir estructuras de base de datos de forma controlada.
Prompt que utilicé
Plain Text
Actúa como un desarrollador backend experto en FastAPI,
SQLAlchemy y Alembic.
 
Configura migraciones para una API REST.
 
Requisitos:
- Crear un modelo Book.
- Configurar Alembic.
- Conectar env.py con SQLAlchemy Base.metadata.
- Generar una migración automática.
- Crear la tabla books mediante upgrade.
- Permitir revertir cambios mediante downgrade.
- Mantener compatibilidad con SQLite.
- Conservar la arquitectura existente.
4. Decisiones de diseño
¿Qué estructura elegiste y por qué?

Elegí utilizar Alembic porque permite mantener un historial completo de cambios en la base de datos. Cada modificación queda registrada como una migración independiente, facilitando la colaboración entre desarrolladores y la sincronización de ambientes.

¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?

Las validaciones de datos continuaron realizándose mediante FastAPI y Pydantic. La lógica de negocio permaneció sin cambios. Las migraciones se enfocaron exclusivamente en administrar la evolución del esquema de base de datos sin afectar el comportamiento de los endpoints.

¿Qué cambiarías si mañana otro equipo consumiera tu API?

Implementaría entornos separados para desarrollo, pruebas y producción, además de automatizar la ejecución de migraciones dentro del pipeline CI/CD. También agregaría validaciones previas para evitar cambios destructivos en producción.

5. Errores, hallazgos y correcciones
¿Qué caso de la verificación falló primero?

El primer problema ocurrió porque Alembic generaba migraciones vacías. La causa fue que el archivo env.py no estaba conectado correctamente con Base.metadata, por lo que Alembic no detectaba los modelos definidos en SQLAlchemy.

¿Qué aprendiste al corregirlo?

Aprendí que Alembic depende completamente de los metadatos del ORM para detectar cambios estructurales. Si los modelos no están correctamente registrados, las migraciones no reflejan el estado real de la aplicación.

¿Qué harías distinto la próxima vez?

Configurar desde el inicio la estructura de migraciones junto con los modelos ORM. También incorporaría revisiones periódicas de las migraciones generadas automáticamente antes de aplicarlas sobre entornos compartidos.

6. Evidencia
Commit: https://github.com/ismaelxool23/tecnm-desarrollo-web/commit/[ID_DEL_COMMIT]
Cuaderno ejecutado: https://github.com/ismaelxool23/tecnm-desarrollo-web
Presentación: https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion24.html
Firma digital: ismaelxool23
Conclusión de la sesión

Durante esta sesión comprendí la importancia de las migraciones de base de datos como mecanismo para controlar la evolución del esquema de una aplicación. Aprendí a configurar Alembic junto con SQLAlchemy, generar migraciones automáticamente a partir de los modelos y aplicar cambios mediante los comandos upgrade y downgrade. También entendí cómo las migraciones facilitan el trabajo colaborativo y reducen riesgos al desplegar nuevas versiones de una aplicación. Esta práctica fortaleció el proceso de desarrollo profesional al incorporar control de versiones también en la estructura de la base de datos, no solamente en el código fuente.

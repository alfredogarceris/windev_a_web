# SISTEMA.md

## Descripción general

Repositorio base para la migración de una aplicación WinDev a una aplicación web con paridad funcional 1:1. Actualmente contiene la documentación metodológica y los estándares de trabajo; el código de implementación (`apps/web`, `apps/api`, `packages/`) se creará en fases posteriores.

## Stack tecnológico

- Documentación y guías: Markdown.
- Extracción de evidencia PDF (referencia): Node.js + `unpdf` (ejecutado en entorno temporal/scratchpad).
- Implementación objetivo (planificada): TypeScript estricto, frontend web, backend/API y paquetes compartidos. Las versiones exactas de runtime, framework, ORM y librerías se definirán y documentarán aquí al iniciar la implementación, verificando versiones estables compatibles.

## Estructura de carpetas y archivos principales

```text
windev_a_web/
  AGENTS.md                              # Reglas operativas, de calidad, versiones y documentación
  README.md                              # Pasos de migración WinDev -> web
  SISTEMA.md                             # Este archivo: estado del sistema
  CAMBIOS.md                             # Registro de cambios
  Primeros comandos a la IA.md           # Prompts iniciales de arranque
  guia-traduccion-windev-a-web.md        # Guía detallada de traducción de pantallas
  tablas-reutilizables.md                # Estándar del componente de tablas (TablaDatos)
  Pantallas/                             # Evidencia: PDF/imágenes exportados desde WinDev
```

Estructura objetivo cuando exista implementación:

```text
docs/
  inventario.md
  paridad.md
  fase-0-evidencia.md
  windev-export/
  specs/
  db/
apps/
  web/
  api/
packages/
  shared/
  db/
```

## Arquitectura, módulos y flujos

Fase actual: documentación y evidencia. El flujo de trabajo definido es:

0. Primer chat: la IA (según `AGENTS.md` y `Primeros comandos a la IA.md`) lee la documentación, revisa `Pantallas/` (exportación WinDev en PDF/TXT), pregunta los datos de conexión a la BD si faltan (motor, `ip_servidor`, base de datos, `login`, `contraseña`) y elabora su propio plan de migración a partir de la guía (no hay un plan predefinido).
1. Recolectar evidencia (documentación WinDev exportada en PDF/TXT en `Pantallas/`, capturas de apoyo y esquema de BD). El proyecto WinDev original es opcional.
2. Inventario y matriz de paridad (`docs/inventario.md`, `docs/paridad.md`).
3. Extraer y limpiar PDFs en `docs/windev-export/`.
4. Analizar ventanas, controles, eventos, procedimientos y consultas.
5. Escribir especificación por pantalla en `docs/specs/`.
6. Implementar backend y frontend con tipos compartidos y validación en el borde.
7. Validar paridad funcional y ejecutar verificaciones técnicas.
8. Actualizar `paridad.md`, `SISTEMA.md` y `CAMBIOS.md`.

El detalle completo está en `README.md`, `Primeros comandos a la IA.md` y `guia-traduccion-windev-a-web.md`.

## Base de datos

No hay esquema de base de datos versionado todavía. La evidencia de BD (esquema, diccionario, vistas, rutinas y consultas SQL extraídas) se documentará en `docs/db/` y `docs/windev-export/sql/` cuando se procesen las exportaciones. Las consultas originales se conservan sin modificar; toda adaptación de motor se hace en copias separadas y documentadas.

## Endpoints / APIs

No hay endpoints implementados en esta fase. Los contratos se definirán por pantalla en `docs/specs/<VENTANA>.md` y se documentarán aquí al implementar `apps/api`.

## Variables de entorno

No hay variables de entorno definidas todavía. `.env` está ignorado por Git y se usará para credenciales operativas de la base de datos; cuando exista código se creará `.env.example` con solo nombres y descripciones (nunca valores reales ni secretos). Datos de BD requeridos al inicio: motor, `ip_servidor`, nombre de la base de datos, `login` y `contraseña`.

## Comandos

Repositorio de documentación (fase actual): no requiere comandos de build.

Comandos objetivo para el proyecto de implementación (cuando exista `package.json`):

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

## Estándar de tablas

Toda tabla/listado debe seguir `tablas-reutilizables.md` (componente `TablaDatos<T>`): columnas declarativas, orden, búsqueda por columna, reorder/visibilidad, selección simple/múltiple, estados vacío/cargando, pie de totales, menú contextual y exportación. No se permiten tablas ad-hoc paralelas.

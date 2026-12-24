# Migración de WinDev a Web

Repositorio base para migrar una aplicación WinDev a una aplicación web manteniendo paridad funcional 1:1. Contiene la guía operativa, el estándar de tablas y las reglas de trabajo para ejecutar la migración por pantallas.

## Objetivo

- Migrar ventanas, consultas y reportes WinDev a web sin perder reglas de negocio.
- Trabajar con evidencia trazable (exportaciones WinDev, esquema de BD, código original).
- Implementar por incrementos pequeños: una pantalla/flujo por vez, validada antes de cerrar.

## Contenido del repositorio

- `guia-traduccion-windev-a-web.md`: guía detallada de extracción de PDFs y traducción a web.
- `tablas-reutilizables.md`: estándar obligatorio para tablas/listados.
- `Primeros comandos a la IA.md`: prompt inicial y datos que la IA debe pedir al abrir el primer chat.
- `AGENTS.md`: reglas operativas, de calidad, versiones y documentación.
- `Pantallas/`: colocar aquí la documentación exportada desde WinDev en PDF o TXT (fuente principal).

## Inicio rápido (primer chat de IA)

1. Exportar desde WinDev la documentación de las pantallas (PDF o TXT) y colocarla en `Pantallas/`.
2. Abrir el chat de la IA en este repositorio y pegar el prompt de `Primeros comandos a la IA.md`.
3. La IA lee la guía y el estándar, revisa `Pantallas/` y pregunta los datos de acceso a la base de datos:
   motor, `ip_servidor`, nombre de la base de datos, `login` y `contraseña`.
4. Con esos datos, la IA analiza la evidencia y elabora su propio plan de migración (no hay un plan fijo en el repositorio; cada IA lo genera a partir de la guía).
5. Luego ejecuta el plan y se migra pantalla por pantalla con especificación, implementación y validación.

## Prerrequisitos

- Documentación exportada desde WinDev a PDF (o TXT) — es la fuente principal de evidencia.
- Opcional: capturas de pantalla como apoyo visual y proyecto WinDev original (`.wdw`, `.wdg`, `.WDR`) si está disponible.
- Datos de conexión a la base de datos: motor, `ip_servidor`, nombre de la base de datos, `login` y `contraseña`.
- Credenciales/configuración solo como referencia operativa: nunca subir secretos al repo (usar `.env`, fuera de Git).
- Node.js LTS estable y gestor de paquetes del proyecto (cuando exista el código web).
- Git.

## Estructura recomendada al iniciar la implementación

```text
Pantallas/                 # PDF/imágenes exportados desde WinDev (fuente original)
docs/
  inventario.md            # módulos, ventanas, reportes, consultas, tablas
  paridad.md               # matriz 1:1 ventana/reporte -> módulo web -> estado -> evidencia
  fase-0-evidencia.md      # qué se obtuvo, qué falta, bloqueos
  windev-export/
    README.md              # cómo se extrajo y qué cubre
    *.txt                  # texto fiel extraído de cada PDF
    md/*.md                # versión limpia por documento
    ventanas/*.md          # una ventana por archivo
    sql/*.sql              # una consulta por archivo
  specs/                   # una especificación funcional por pantalla/flujo web
  db/                      # esquema, diccionario, vistas, rutinas, notas de BD
apps/
  web/                     # frontend web
  api/                     # backend/API
packages/
  shared/                  # tipos, esquemas y reglas compartidas
  db/                      # acceso a datos
```

Regla: `Pantallas/` y `docs/windev-export/` son evidencia; `docs/specs/` es especificación derivada; `apps/` y `packages/` son implementación.

## Pasos para la migración

### 1. Levantar evidencia (Fase 0)

1. Copiar a `Pantallas/` la documentación exportada desde WinDev en PDF o TXT. Si existen capturas de apoyo, copiarlas también.
   - No es obligatorio tener el proyecto WinDev original (`.wdw`, `.wdg`, `.WDR`); si está disponible, sirve como referencia adicional.
2. Pedir/confirmar los datos de conexión a la base de datos (necesarios para adaptar consultas y validar el esquema):
   - motor de base de datos;
   - `ip_servidor`;
   - nombre de la base de datos;
   - `login`;
   - `contraseña` (solo para uso operativo; nunca escribirla en el repo, usar `.env`).
3. Crear `docs/inventario.md` con:
   - plataforma original (WinDev, runtime, BD);
   - cantidad de ventanas, procedimientos globales, reportes, consultas y plantillas;
   - módulos funcionales detectados;
   - tablas principales y relaciones;
   - riesgos (fuentes binarias, credenciales en claro, PDFs incompletos, versión de BD).
4. Crear `docs/paridad.md` (matriz 1:1) con una fila por ventana/reporte:

   | Elemento original | Tipo | Módulo web | Estado | Evidencia | Observaciones |
   |---|---|---|---|---|---|

   Estados sugeridos: `pendiente`, `especificada`, `en-progreso`, `portada`, `validada`, `descartada`.
5. Crear `docs/fase-0-evidencia.md` con lo obtenido, lo faltante y los bloqueos.

**Criterio de cierre de Fase 0:** lista completa de pantallas/reportes/consultas, exportación legible de las pantallas prioritarias, esquema de BD documentado y bloqueos explícitos.

### 2. Extraer los PDF a texto utilizable

1. Clasificar cada PDF en `Pantallas/`:
   - documentación WinDev (controles + código): fuente principal;
   - captura/imagen: solo referencia visual;
   - archivo mal nombrado/extensión incorrecta: verificar tipo real;
   - exportación incompleta: marcar como incompleta.
2. Extraer texto fiel a `docs/windev-export/<Nombre>.txt` (sin resumir ni reinterpretar).
   - Herramienta usada de referencia: `unpdf` (Node.js) en un scratchpad temporal.
   - Si el PDF no tiene capa de texto, aplicar OCR y marcar el resultado como OCR.
3. Generar versión limpia en `docs/windev-export/md/<Nombre>.md` conservando:
   - Información general.
   - Información sobre los controles.
   - Código.
   - Código de los controles.
   - Procedimientos.
4. Separar ventanas grandes en `docs/windev-export/ventanas/<WIN_Nombre>.md` (una ventana por archivo).
5. Extraer consultas a `docs/windev-export/sql/<Nombre>.sql` (una consulta por archivo). Preservar el SQL original; si se adapta a la BD destino, crear copia con sufijo claro (ej. `_MariaDB.sql`) sin pisar el original.
6. Documentar el proceso y hallazgos en `docs/windev-export/README.md`.

### 3. Analizar la exportación WinDev

Por cada ventana revisar y registrar:

- **Información general:** nombre interno, título, tipo (libre/modal/interna), tamaño, plantilla, variables globales.
- **Controles:** nombre, tipo, etiqueta, estado inicial, tabulación, máscara/obligatoriedad, origen de datos.
- **Código/eventos:** apertura, validaciones, clic/cambio/selección, habilitar/deshabilitar, navegación, mensajes, permisos.
- **Procedimientos/consultas:** parámetros, entradas/salidas, tablas tocadas, cálculos, efectos secundarios.

Convertir cada evento a una regla funcional en lenguaje claro (sin copiar lógica a ciegas).

### 4. Escribir la especificación de la pantalla

Crear `docs/specs/<VENTANA>.md` antes de implementar. Plantilla mínima:

```md
# <VENTANA>

## Fuente
- Pantalla: `Pantallas/<archivo>.pdf|png`
- Export: `docs/windev-export/md/<...>.md` / `ventanas/<...>.md`
- Consultas: `docs/windev-export/sql/<...>.sql`
- Tablas: ...

## Objetivo funcional
Qué hace la pantalla y en qué flujo participa.

## Campos y controles
| Control original | Tipo | Etiqueta | Regla/validación | Mapeo web |
|---|---|---|---|---|

## Eventos y reglas
- Al abrir: ...
- Al validar/guardar: ...
- Al eliminar: ...
- Al seleccionar fila: ...

## Datos y contratos
- Entidad/DTO: ...
- Endpoint/acción: ...
- Consulta origen: ...

## Permisos y seguridad
- Quién puede ver/editar/eliminar.

## Casos borde
- vacíos, duplicados, sin resultados, conflictos, registros en uso.

## Criterio de aceptación
- [ ] Campos visibles y obligatorios.
- [ ] Validaciones.
- [ ] Flujo principal.
- [ ] Casos borde.
- [ ] Paridad con pantalla original.
```

### 5. Definir el mapeo WinDev → Web

- Campo de entrada → input/select/textarea con validación equivalente.
- Tabla WinDev → tabla web siguiendo `tablas-reutilizables.md` (sin tablas ad-hoc).
- Botón → acción explícita (guardar, cancelar, buscar, nuevo, eliminar).
- Ventana modal → ruta o diálogo modal web según el flujo.
- Pestañas → tabs/rutas internas.
- Mensajes WinDev → feedback UI consistente (error, confirmación, éxito).

Definir por pantalla: estados de carga/vacío/error/guardado, confirmaciones destructivas y recarga tras cambios.

### 6. Implementar

1. **Contrato de datos:** tipos de dominio en TypeScript (shared), schemas de validación en el borde (API y web cuando aplique).
2. **Backend:** validación, servicio/consulta parametrizada, manejo de errores, permisos.
3. **Frontend:** ruta/pantalla, estado, formulario/tabla, acciones.
4. **Tablas/listados:** usar obligatoriamente el patrón de `tablas-reutilizables.md` (orden, filtros, búsqueda, paginación, selección, estados, exportación). Si falta un caso, extender el componente base, no duplicarlo.

### 7. Validar paridad

- Flujo feliz completo.
- Validaciones y campos obligatorios.
- Casos vacíos, duplicados, sin resultados, conflictos y registros en uso.
- Permisos por rol/acción.
- Errores de red/servidor con mensajes seguros.
- Reportes/documentos: salida en formato real (no simulada).

### 8. Verificación técnica (antes de cerrar una tarea)

Ejecutar en el proyecto de implementación (cuando exista):

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

No cerrar con errores introducidos por el cambio. Si un comando no aplica, dejar constancia.

### 9. Actualizar documentación y paridad

- Actualizar `docs/paridad.md` con el estado real (`portada` o `validada` solo con evidencia).
- Actualizar `SISTEMA.md` cuando cambie arquitectura, BD, endpoints, variables, comandos o comportamiento.
- Registrar el cambio en `CAMBIOS.md` (fecha, hora y descripción).

## Checklist de paridad por pantalla

- [ ] Existe evidencia en `Pantallas/` y/o `docs/windev-export/`.
- [ ] Existe spec en `docs/specs/` con campos, eventos y reglas.
- [ ] Etiquetas y sentido de negocio coinciden con el original.
- [ ] Campos obligatorios y formatos validados.
- [ ] Consultas/acciones usan datos reales y SQL parametrizado.
- [ ] Permisos aplicados (ver/crear/editar/eliminar).
- [ ] Confirmaciones para acciones destructivas/ambiguas.
- [ ] Estados de carga/vacío/error/sin permisos.
- [ ] Tablas: orden, filtro, selección y actualización tras cambios.
- [ ] Tablas implementadas con el estándar de `tablas-reutilizables.md`.
- [ ] Reportes en formato real cuando aplique.
- [ ] Verificaciones técnicas ejecutadas.
- [ ] `docs/paridad.md` actualizado.

## Reglas clave

- **Fuente de verdad:** el sistema original y la BD; no la memoria.
- **Sin suposiciones:** si hay ambigüedad funcional relevante, preguntar antes de implementar.
- **TypeScript estricto:** todo el código propio en TS (`strict: true`), sin `any` injustificado.
- **Seguridad:** sin secretos en código/docs/commits; validar toda entrada externa; SQL parametrizado; hash para contraseñas.
- **Versiones:** usar versiones estables más recientes compatibles; verificar antes de instalar/actualizar.
- **Evidencia intacta:** no borrar PDFs originales ni `.txt` fieles.
- **No duplicar:** reutilizar componentes/servicios; extender el componente base de tablas.

## Definición de terminado (por pantalla)

Una pantalla está terminada cuando:

- su evidencia está localizada;
- su spec está escrita;
- la implementación reproduce el flujo esperado;
- las validaciones técnicas pasan;
- la matriz de paridad queda actualizada;
- los cambios quedan registrados en `CAMBIOS.md` (y `SISTEMA.md` si aplica).

## Cómo empezar

1. Coloca los PDF de WinDev en `Pantallas/`.
2. Pide a la IA que lea `guia-traduccion-windev-a-web.md` y genere el plan de migración (ver `Primeros comandos a la IA.md`).
3. Ejecuta la Fase 0 y luego migra pantalla por pantalla siguiendo este README.

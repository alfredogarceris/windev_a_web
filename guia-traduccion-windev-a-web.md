# Guía paso a paso: traducir pantallas WinDev (PDF) a web

Guía reutilizable para un proyecto nuevo. Resume el flujo aprendido: tomar los PDF exportados por WinDev, extraerlos a documentación utilizable en `docs/windev-export/`, convertir esa evidencia en especificaciones y luego implementar la pantalla web con paridad funcional.

## 1. Principio de trabajo

- La fuente de verdad es el sistema original (pantalla, código, consultas, reportes y BD), no la memoria ni una interpretación visual.
- Objetivo: paridad 1:1 de comportamiento, datos y reglas de negocio; la UI web puede adaptarse a responsive, pero no debe cambiar reglas.
- No implementar “a ojo”. Cada pantalla web debe rastrearse a evidencia concreta: PDF/imagen de pantalla, exportación WinDev, consulta SQL, procedimiento y esquema de BD.
- Trabajar por incrementos pequeños: una pantalla o flujo por vez, cerrada con validación.

## 2. Estructura recomendada del proyecto nuevo

Crear desde el inicio una estructura que separe evidencia, especificación e implementación:

```text
Pantallas/                 # PDF/imágenes exportados desde WinDev (fuente original)
docs/
  inventario.md            # módulos, ventanas, reportes, consultas, tablas
  paridad.md               # matriz 1:1: ventana/report -> módulo web -> estado -> evidencia
  fase-0-evidencia.md      # qué se obtuvo, qué falta, bloqueos
  windev-export/
    README.md              # cómo se extrajo y qué cubre
    *.txt                  # texto fiel extraído de cada PDF
    md/*.md                # versión limpia por documento/ventana exportada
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

Regla: `Pantallas/` y `docs/windev-export/` son evidencia; `docs/specs/` es la especificación derivada; `apps/packages` es la implementación.

## 3. Fase 0: levantar evidencia antes de programar

### 3.1 Recolectar fuentes

Pedir/ubicar:

- PDF de pantallas exportados por WinDev (idealmente documentación del IDE, no solo capturas).
- Capturas PNG/JPG cuando existan (útiles para validar layout visual).
- Proyecto WinDev original (`.wdw`, `.wdg`, `.wde`, `.WDR`, `.wdp`, etc.) como referencia.
- Diccionario/esquema de BD, dump o acceso de solo lectura a una copia.
- Credenciales/configuración solo como referencia operativa: nunca copiar secretos reales al repo.

### 3.2 Inventario inicial

Crear `docs/inventario.md` con:

- Plataforma original (WinDev, runtime, BD).
- Cantidad de ventanas, procedimientos globales, reportes, consultas, plantillas.
- Módulos funcionales detectados por nombre de ventanas/tablas.
- Tablas principales y relaciones visibles.
- Hallazgos de riesgo (fuentes binarias, credenciales en claro, PDFs incompletos, versión de BD).

Crear `docs/paridad.md` con una fila por ventana/reporte:

| Elemento original | Tipo | Módulo web | Estado | Evidencia | Observaciones |
|---|---|---|---|---|---|

Estados sugeridos: `pendiente`, `especificada`, `en-progreso`, `portada`, `validada`, `descartada`.

### 3.3 Evidencia mínima para cerrar la fase

- Lista completa de pantallas/reportes/consultas.
- Exportación o texto legible de las pantallas prioritarias.
- Esquema de BD documentado.
- Bloqueos explícitos en `docs/fase-0-evidencia.md` (lo que falta y quién lo provee).

## 4. Procesar PDFs de `Pantallas/` a `docs/windev-export/`

Esta es la fase clave para que la IA y el equipo trabajen sobre texto confiable.

### 4.1 Clasificar los PDF

Antes de extraer, revisar cada archivo de `Pantallas/`:

- **PDF de documentación WinDev**: contiene “Información general”, controles, propiedades, código de ventana, código de controles y procedimientos. Es la mejor fuente.
- **Captura/imagen dentro de PDF**: sirve para layout, pero no trae lógica.
- **Archivo mal nombrado**: puede ser PDF con extensión `.png` u otro formato. Verificar tipo real antes de procesar.
- **Exportación incompleta**: páginas faltantes o ventana con solo encabezado. Marcarla como incompleta.

Registrar el resultado en `docs/windev-export/README.md`.

### 4.2 Extracción a texto fiel (`*.txt`)

Objetivo: obtener el contenido completo sin perder detalle.

- Extraer cada PDF a `docs/windev-export/<Nombre>.txt`.
- Conservar el texto tal cual salió del PDF (incluye marcas de página); este archivo es la referencia “fiel”.
- No editar manualmente el `.txt` salvo para corregir un problema de extracción evidente; si se corrige, documentarlo.

Herramienta usada en este aprendizaje:

- `unpdf` (Node.js) ejecutado en un directorio de trabajo temporal/scratchpad, para no ensuciar el repo.
- Instalación aislada en scratchpad: `npm install unpdf`.
- Script típico: leer PDF, extraer texto por páginas, guardar un `.txt` por documento.

Recomendación operativa:

- Procesar por lotes pequeños y verificar salida.
- Si el PDF no tiene capa de texto (escaneado), aplicar OCR y marcar el resultado como OCR (puede contener errores).
- Si el PDF mezcla imagen y texto, conservar ambos: texto extraído + imagen original.

### 4.3 Limpieza a Markdown (`md/*.md`)

Objetivo: versión fácil de leer y buscar.

- Generar `docs/windev-export/md/<Nombre>.md` a partir del `.txt`.
- Quitar artefactos de paginación, encabezados/pies repetidos y saltos rotos.
- Conservar la estructura útil:
  - Información general.
  - Información sobre los controles.
  - Código.
  - Código de los controles.
  - Procedimientos.
- No resumir ni “interpretar” lógica en esta etapa: solo limpiar formato.

### 4.4 Separar ventanas completas (`ventanas/*.md`)

Cuando existe un PDF grande con muchas ventanas (por ejemplo un export masivo):

- Partirlo en un archivo por ventana: `docs/windev-export/ventanas/<WIN_Nombre>.md`.
- Usar el nombre real de la ventana/archivo físico WinDev.
- Mantener el contenido completo de la ventana en su archivo.
- Verificar que no se mezclen controles o procedimientos de otra ventana.

### 4.5 Extraer consultas SQL (`sql/*.sql`)

Cuando el export incluye consultas (`QRY_*`, `CONS_*`):

- Guardar una consulta por archivo en `docs/windev-export/sql/<Nombre>.sql`.
- Preservar el SQL original.
- Si hace falta adaptar luego a la BD destino, crear una copia adaptada con sufijo claro (por ejemplo `_MariaDB.sql`) y documentar diferencias; no pisar el original.
- Registrar parámetros esperados (`p_sLogin`, fechas, IDs, etc.) en la spec de la pantalla que los usa.

### 4.6 Índice y trazabilidad

En `docs/windev-export/README.md` dejar:

- lista de documentos procesados;
- cantidad de páginas/tamaño aproximado;
- qué se generó (`txt`, `md`, `ventanas`, `sql`);
- problemas encontrados (PDF incompleto, renombrado, sin texto, OCR dudoso);
- regla: ante duda, revisar el `.txt` fiel y/o el PDF original.

## 5. Cómo leer la exportación WinDev

### 5.1 Información general de la ventana

Extraer:

- nombre interno y archivo físico;
- título visible;
- tipo de ventana (libre, modal, interna);
- tamaño, posición, modalidad, menú, botones de sistema;
- plantilla/estilo;
- variables globales o contexto esperado.

Sirve para definir ruta/página/modal web y layout base.

### 5.2 Controles

Para cada control registrar:

- nombre interno (`BTN_`, `EDT_`, `TABLE_`, `STC_`, etc.);
- tipo (entrada, botón, tabla, combo, pestaña, check, imagen, etc.);
- etiqueta/título;
- posición/tamaño aproximado (para entender jerarquía, no para pixel-perfect rígido);
- estado inicial (visible, activo, grisado);
- orden de tabulación;
- máscara/tipo de entrada/obligatoriedad;
- origen de datos (tabla/campo/consulta/variable).

Resultado: inventario de campos y componentes UI.

### 5.3 Código de ventana y de controles

Es la parte más importante para la paridad.

Revisar:

- inicialización/apertura de ventana;
- validaciones al guardar/cerrar;
- eventos de clic, cambio de valor, doble clic, selección de fila;
- habilitar/deshabilitar controles según estado;
- navegación entre ventanas;
- mensajes de error/confirmación;
- permisos por usuario/pantalla.

Convertir cada evento a una regla funcional en lenguaje claro.

### 5.4 Procedimientos locales/globales

Identificar:

- nombre del procedimiento;
- parámetros;
- entradas/salidas;
- consultas o tablas que toca;
- reglas de cálculo;
- efectos secundarios (insert/update/delete, auditoría, impresión, abrir ventana).

Los procedimientos globales y consultas suelen contener la regla real de negocio; no copiarlos a ciegas, traducirlos a servicios/módulos web tipados.

## 6. Convertir evidencia en especificación web

Crear `docs/specs/<VENTANA>.md` por cada pantalla a migrar.

Plantilla mínima:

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

## 7. Mapear WinDev a web (destino)

### 7.1 UI

- Campo de entrada -> input/select/textarea con tipo y validación equivalente.
- Tabla WinDev -> tabla web con selección, orden, búsqueda/filtro, paginación si aplica.
- Botón -> acción explícita (guardar, cancelar, buscar, nuevo, eliminar).
- Ventana modal -> ruta o diálogo modal web, según el flujo.
- Pestañas -> tabs/rutas internas.
- Mensajes WinDev -> feedback UI consistente (error, confirmación, éxito).

Mantener etiquetas y sentido de negocio; mejorar ergonomía solo si no rompe el flujo.

### 7.2 Estado y flujo

Definir para cada pantalla:

- estado de carga;
- estado vacío;
- estado de error;
- estado de guardado/proceso;
- confirmaciones destructivas;
- recarga de datos tras crear/editar/eliminar.

### 7.3 Datos

- Definir tipos de dominio en TypeScript (shared).
- Validar entradas en el borde con schemas (por ejemplo Zod) en API y, cuando convenga, en web.
- Usar consultas parametrizadas; nunca interpolar datos del usuario.
- Mantener reglas de cálculo en un lugar testeable (shared/servicio), no dispersas en la vista.

## 8. Consideraciones obligatorias (AGENTS.md / proyecto nuevo)

Estas reglas deben quedar escritas en el `AGENTS.md` del proyecto nuevo y cumplirse en cada tarea.

### 8.1 Operación

- Analizar contexto y código existente antes de cambiar.
- Ejecutar sin pedir confirmaciones innecesarias cuando la tarea esté clara.
- No hacer cambios grandes basados en suposiciones funcionales ambiguas.
- Respuestas técnicas, directas y en español.
- Gestionar contexto: si la conversación crece mucho, resumir/compactar; si el contexto está al límite, pedir abrir un chat nuevo con resumen de continuidad.

### 8.2 Versiones y dependencias

- Usar solo versiones estables, mantenidas y compatibles.
- Antes de instalar/actualizar: verificar última versión estable en fuente oficial.
- No usar `alpha`, `beta`, `canary`, `nightly`, `rc` o forks no oficiales salvo instrucción explícita.
- Verificar compatibilidad en cadena: runtime -> TypeScript -> framework -> bundler -> ORM/DB -> librerías -> tooling.
- No degradar versiones sin motivo técnico documentado.
- No agregar dependencias innecesarias; preferir APIs nativas si alcanzan.
- Mantener lockfile sincronizado; no regenerarlo arbitrariamente.

### 8.3 TypeScript y calidad

- Todo el código propio en TypeScript estricto (`strict: true`).
- No usar JavaScript como lenguaje de implementación del proyecto.
- Evitar `any`; preferir tipos explícitos, `unknown`, unions y type guards.
- Validar todo dato externo (requests, params, formularios, env, archivos, respuestas de terceros).
- No duplicar lógica; reutilizar componentes/servicios existentes.
- Manejar errores con mensajes útiles y seguros.

### 8.4 Seguridad

- No guardar secretos en código, docs, tests, logs ni commits.
- Usar `.env` y `.env.example` (solo nombres/ejemplo, sin valores reales).
- Contraseñas: hash robusto (no texto plano); migrar esquemas heredados con cuidado.
- Autenticación/autorización por rol o permisos según el original.
- No confiar en input del usuario; revisar OWASP básico (inyección, XSS, auth rota, exposición de datos).

### 8.5 BD y contratos

- Documentar esquema real y diferencias con el original.
- Mantener migraciones/versionado de cambios de BD.
- No cambiar semántica de datos sin documentarlo.
- Para consultas complejas heredadas, conservar el SQL original como referencia y probar equivalencia.

### 8.6 Pruebas y cierre

Antes de dar por terminada una tarea:

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

Si algún comando no aplica, dejar constancia. No cerrar con errores introducidos por el cambio.

## 9. Flujo recomendado por cada pantalla

1. **Seleccionar pantalla** desde `docs/paridad.md`.
2. **Reunir evidencia**: PDF, `.txt` fiel, `.md` limpio, SQL, tablas, captura.
3. **Escribir spec** en `docs/specs/`.
4. **Definir contrato de datos**: tipos, schema de entrada/salida, endpoint/acción.
5. **Implementar backend**: validación, consulta/servicio, errores, permisos.
6. **Implementar frontend**: pantalla/ruta, estado, formulario/tabla, acciones.
7. **Probar paridad**: flujo feliz, validaciones, vacíos, duplicados, permisos, errores.
8. **Actualizar documentación**: `paridad.md`, `SISTEMA.md` si aplica, y registro de cambios.
9. **Marcar estado**: `portada` o `validada` solo con evidencia.

## 10. Checklist de paridad por pantalla

- [ ] Existe evidencia en `Pantallas/` y/o `docs/windev-export/`.
- [ ] Existe spec en `docs/specs/` con campos, eventos y reglas.
- [ ] Los nombres/etiquetas importantes coinciden con el negocio.
- [ ] Campos obligatorios y formatos validados.
- [ ] Consultas/acciones usan datos reales de BD y SQL parametrizado.
- [ ] Permisos aplicados (ver/crear/editar/eliminar).
- [ ] Mensajes y confirmaciones cubren casos destructivos o ambiguos.
- [ ] Estados de carga/vacío/error/sin permisos.
- [ ] Tablas/listados: orden, filtro, selección y actualización tras cambios.
- [ ] Reportes/documentos: si existen, salida en formato real (no simulada).
- [ ] Pruebas y verificaciones técnicas ejecutadas.
- [ ] `docs/paridad.md` actualizado.
- [ ] Tablas/listados implementados usando el estándar definido en `tablas-reutilizables.md` (sin tablas *ad-hoc*).

## 11. Riesgos y aprendizajes a vigilar

- **PDF incompleto**: falta código o páginas; pedir reexportación desde WinDev.
- **PDF sin texto**: requiere OCR; validar manualmente campos y nombres.
- **Archivo mal nombrado**: un `.png` puede ser PDF real; comprobar tipo.
- **Lógica oculta en procedimientos globales**: una ventana puede verse simple pero depender de `.wdg` o `.WDR`.
- **Consultas con sintaxis específica**: adaptar a la BD destino sin cambiar resultado.
- **Diferencias de tipo/fecha/nulos**: normalizar en contratos y pruebas.
- **Reglas de negocio en UI original**: moverlas a backend/shared testeable.
- **No borrar evidencia**: mantener `.txt` fiel y PDF original para auditoría.

## 12. Definición de terminado

Una pantalla se considera terminada cuando:

- su evidencia está localizada;
- su spec está escrita;
- la implementación web reproduce el flujo esperado;
- las validaciones técnicas pasan;
- la matriz de paridad queda actualizada;
- los cambios quedan registrados en `CAMBIOS.md` (y `SISTEMA.md` si el sistema cambió).

## 13. Entregables mínimos del proceso

- `Pantallas/` con PDFs/imágenes fuente.
- `docs/windev-export/README.md`.
- `docs/windev-export/*.txt` y `md/*.md`.
- `docs/windev-export/ventanas/*.md` y `sql/*.sql` cuando aplique.
- `docs/inventario.md` y `docs/paridad.md`.
- `docs/specs/<pantalla>.md` por pantalla migrada.
- `AGENTS.md` del proyecto con reglas operativas y de calidad.
- `SISTEMA.md` y `CAMBIOS.md` vivos.
- `.env.example` sin secretos.


## 14. Estándar obligatorio para tablas (`tablas-reutilizables.md`)

Todas las tablas y listados de datos del sistema deben diseñarse e implementarse siguiendo estrictamente el archivo `docs/tablas-reutilizables.md` (ajusta la ruta si está en la raíz).

Reglas obligatorias:
- Leer `tablas-reutilizables.md` antes de crear o modificar cualquier pantalla que incluya tablas o listados.
- Reutilizar el componente base y aplicar todas las características definidas en ese documento (orden, filtros, búsqueda, paginación, selección, acciones, estados vacíos/carga, etc.).
- No crear implementaciones de tabla paralelas o *ad-hoc* fuera de ese estándar.
- Si una tabla heredada de WinDev requiere un comportamiento no cubierto por `tablas-reutilizables.md`, documentarlo primero en la spec de la pantalla (`docs/specs/<VENTANA>.md`) y extender el componente base en lugar de duplicarlo.
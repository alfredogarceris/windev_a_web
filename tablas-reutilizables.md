# Tablas reutilizables (patrón `TablaDatos`)

Guía del patrón de tablas reutilizables usado en este proyecto, para replicarlo en otro proyecto.

## 1. Ubicación de referencia

- Componente principal: `apps/web/src/componentes/TablaDatos.tsx`
- Utilidades de soporte:
  - `apps/web/src/util/orden.ts` (ordenamiento)
  - `apps/web/src/util/preferenciasTabla.ts` (persistencia en `localStorage`)
  - `apps/web/src/util/salidaTabla.ts` (copiar / exportar / imprimir)
- Identidad de usuario (para preferencias): `apps/web/src/sesion/usuarioActual.ts`
- Estilos globales: `apps/web/src/estilos.css` (clases `win-tabla`, `win-scroll`, menú contextual, etc.)
- Pruebas: `apps/web/src/componentes/TablaDatos.test.tsx`

No hay paquete UI compartido: la tabla es un componente de app (`apps/web`) basado en `<table>` HTML nativo.

## 2. Arquitectura

- **Tabla genérica client-side**: `TablaDatos<T>` recibe filas ya cargadas y resuelve en cliente orden, búsqueda por columna, reorder/visibilidad de columnas y selección.
- **Separación de responsabilidades**:
  - La página/contenedor obtiene datos (ej. React Query), pagina/filtra en servidor o por negocio, define acciones y posee el estado de selección.
  - `TablaDatos` maneja estado de vista (UI): orden, filtros por columna, orden/ocultamiento de columnas, menú contextual, exportación/copias/impresión.
- **Columnas declarativas**: cada columna define renderizado y, opcionalmente, valor de orden/búsqueda/exportación.

## 3. API

```ts
export interface ColumnaTabla<T> {
  clave: string;                 // id estable de la columna
  titulo: string;                // encabezado visible ("" => columna no exportable)
  ancho?: number;                // px; default 100 para cálculo de ancho mínimo
  alinear?: "izq" | "der" | "centro";
  valor?: (fila: T) => string | number | boolean | null; // base para ordenar/buscar/exportar
  texto?: (fila: T) => string;   // override de texto para búsqueda/exportación
  render: (fila: T, indice: number) => ReactNode;        // celda UI
}

export type ModoSeleccion = "simple" | "multiple";

export interface TablaDatosProps<T> {
  columnas: ColumnaTabla<T>[];
  filas: readonly T[];
  claveFila: (fila: T) => number;              // key numérica estable
  modoSeleccion?: ModoSeleccion;               // default: "multiple"
  seleccion?: readonly number[];               // selección controlada (ids)
  onSeleccion?: (claves: number[]) => void;
  onDobleClic?: (fila: T) => void;
  vacio?: string;                              // default: "Sin datos"
  cargando?: boolean;                          // default: false
  pie?: (filasVisibles: readonly T[], columnasVisibles: readonly ColumnaTabla<T>[]) => ReactNode;
  idTabla?: string;                            // habilita persistencia por usuario+tabla
}
```

## 4. Comportamiento

### 4.1 Render y layout
- Renderiza `<table className="win-tabla">` con `<colgroup>`, `thead` sticky y `tbody`.
- Calcula ancho mínimo sumando anchos visibles (`ancho ?? 100`) y lo aplica como `minWidth` y CSS var `--ancho-tabla`.
- Usa `table-layout: fixed`; el overflow/scroll lo provee el contenedor externo (`.win-scroll`).

### 4.2 Ordenamiento
- Click en cabecera ordenable (`columna.valor` definida): ascendente/descendente (toggle).
- Implementación: `ordenarFilas()` sobre copia del arreglo (no muta).
- Comparación: numérica cuando ambos valores son `number`; si no, `localeCompare("es", { numeric: true, sensitivity: "base" })`.
- Valores vacíos (`null | undefined | ""`) se envían al final.

```ts
export function siguienteOrden(orden: Orden | null, columna: string): Orden {
  if (orden !== null && orden.columna === columna) {
    return { columna, dir: orden.dir === "asc" ? "desc" : "asc" };
  }
  return { columna, dir: "asc" };
}
```

### 4.3 Búsqueda por columna
- Botón `⌕` en columnas ordenables abre un input bajo el encabezado.
- Filtrado por texto normalizado (sin acentos, minúsculas, locale `es`): `normalize("NFD")` + eliminación de diacríticos.
- Todos los filtros activos se combinan con AND.
- Texto evaluado: `columna.texto(fila)` o `String(columna.valor(fila))`.

### 4.4 Reordenar columnas (drag & drop)
- Cada cabecera tiene handle `⠿` draggable.
- Al soltar sobre otra columna se reordena y se persiste.
- Clase visual de destino: `win-col-sobre`.
- Si el set de columnas cambia, las columnas nuevas se agregan al final.

### 4.5 Visibilidad de columnas
- Menú contextual > “Seleccionar las columnas...” (checkbox por columna).
- No permite dejar 0 columnas visibles.
- Si la tabla define `pie` (totales), el submenú se deshabilita.

### 4.6 Persistencia por usuario y tabla
- Solo orden de columnas y columnas ocultas (no persiste búsqueda/orden de filas).
- `localStorage`:
  - `alquileris.columnas.<usuario|anon>.<tabla>`
  - `alquileris.columnas.ocultas.<usuario|anon>.<tabla>`
- `idTabla` identifica la tabla/pantalla; `leerUsuarioActual()` define el usuario.
- Lectura tolerante: JSON inválido/shape incorrecto => fallback seguro; claves desconocidas se descartan.

### 4.7 Selección de filas
- Selección controlada por IDs numéricos (`claveFila` + `seleccion` + `onSeleccion`).
- `simple`: click selecciona una sola fila.
- `multiple`: click reemplaza; Ctrl/Meta alterna; Shift selecciona rango sobre filas visibles (usa ancla).
- Fila seleccionada: clase `win-sel`.
- Doble click: `onDobleClic(fila)`.

### 4.8 Estados vacío/cargando
- Sin filas visibles: una fila con `colSpan={columnasVisibles.length}` mostrando `Cargando…` (si `cargando`) o `vacio`.

### 4.9 Pie / totales
- `pie(visibles, columnasVisibles)` se renderiza al final del `<tbody>`.
- Recibe filas ya filtradas/ordenadas y las columnas visibles (útil para totales alineados).

### 4.10 Menú contextual (clic derecho)
- Acciones: copiar línea (selección), copiar todo, exportar a Excel, exportar a Word, exportar a XML, seleccionar columnas, imprimir.
- Exporta solo columnas con `titulo !== ""` y filas visibles.
- Excel (`exceljs`) y Word (`docx`) se cargan con import dinámico; XML/copia/impresión son síncronos/locales.
- No hay exportación directa a PDF; la opción “Imprimir...” abre el diálogo de impresión del navegador (desde ahí se puede guardar como PDF).
- Copia: `navigator.clipboard.writeText` con fallback a `textarea + document.execCommand("copy")`.
- Impresión: HTML en `iframe` oculto + `window.print()`.
- Aviso temporal de estado (`Generando…`, éxito/error).

## 5. Utilidades de soporte

### `orden.ts`
- Tipos: `Direccion`, `Orden`, `Accesores<T>`.
- `ordenarFilas(filas, orden, accesores)`.
- `siguienteOrden(orden, columna)`.

### `preferenciasTabla.ts`
- `leerOrdenColumnas(usuario, tabla, claves)`.
- `guardarOrdenColumnas(usuario, tabla, orden)`.
- `leerColumnasOcultas(usuario, tabla, claves)`.
- `guardarColumnasOcultas(usuario, tabla, ocultas)`.

### `salidaTabla.ts`
- Tipos: `ColumnaSalida<T>`, `DatosSalida<T>`.
- `copiarFilas / copiarTabla` (TSV con encabezado en “copiar todo”).
- `exportarExcel / exportarWord / exportarXml / imprimirTabla`.
- Nombres de archivo saneados: `<base>_YYYY-MM-DD.<ext>`.

## 6. Ejemplos de uso

### 6.1 Lista maestra (selección simple, doble clic, paginación externa)

```tsx
const COLUMNAS: ColumnaTabla<InquilinoResumen>[] = [
  { clave: "rif", titulo: "RIF", ancho: 120, valor: (f) => f.rif, render: (f) => f.rif },
  { clave: "nombre", titulo: "Nombre", ancho: 200, valor: (f) => f.nombre, render: (f) => f.nombre },
];

<div className="win-scroll" style={{ flex: 1, minHeight: 320 }}>
  <TablaDatos
    columnas={COLUMNAS}
    filas={filas}                 // datos de la página actual
    idTabla="inquilinos"
    claveFila={(f) => f.id}
    modoSeleccion="simple"
    seleccion={seleccion}
    onSeleccion={setSeleccion}
    onDobleClic={(fila) => abrir(fila.id)}
    vacio="Sin inquilinos"
    cargando={consulta.isFetching}
  />
</div>
```

### 6.2 Selección múltiple + valor crudo vs texto visible

```tsx
const COLUMNAS: ColumnaTabla<ContratoResumen>[] = [
  { clave: "activo", titulo: "Activo", ancho: 60, alinear: "centro",
    valor: (f) => Number(f.activo),
    render: (f) => <input type="checkbox" checked={Boolean(f.activo)} readOnly /> },
  { clave: "periodicidad", titulo: "Periodicidad", valor: (f) => f.periodicidad,
    texto: (f) => PERIODICIDAD[f.periodicidad] ?? String(f.periodicidad),
    render: (f) => PERIODICIDAD[f.periodicidad] ?? f.periodicidad },
  { clave: "monto", titulo: "Monto", ancho: 100, alinear: "der",
    valor: (f) => f.monto, render: (f) => formatoMoneda.format(f.monto) },
];
```

### 6.3 Totales (`pie`) y columna de acción no exportable

```tsx
function pieLocales(visibles: readonly LocalResumen[]) {
  const suma = visibles.reduce((acc, f) => acc + f.metraje, 0);
  return (
    <tr className="win-totales">
      <td colSpan={9} style={{ textAlign: "right" }}>Suma</td>
      <td />
      <td className="num">{formatoMoneda.format(suma)}</td>
      <td colSpan={4} />
    </tr>
  );
}

// Columna de acción: sin valor y con título vacío => no se exporta.
{ clave: "recibo-btn", titulo: "", ancho: 56, alinear: "centro",
  render: (f) => (
    <button onClick={(e) => { e.stopPropagation(); imprimirRecibo(f); }}>
      <IconoDocumento />
    </button>
  ) }

<TablaDatos ... pie={pieLocales} />
```

### 6.4 Dos tablas en diálogo / `idTabla` dinámico

```tsx
<TablaDatos idTabla={`grupo:${idGrupo}:locales`} ... />
<TablaDatos idTabla={`grupo:${idGrupo}:disponibles`} ... />
```

## 7. Estilos / dependencias

- Dependencias usadas por el patrón: `react`; exportación: `exceljs` y `docx` (import dinámico).
- Clases CSS clave: `.win-tabla`, `.win-scroll`, `.win-sel`, `.win-totales`, `.win-vacia`, `.win-agarre`, `.win-lupa`, `.win-busqueda-input`, `.win-col-sobre`, `.win-menu-contextual*`, `.win-tabla-aviso`.

## 8. Notas para portar a otro proyecto

- Contrato mínimo: `columnas`, `filas`, `claveFila` (numérica). Agregar `idTabla` estable para persistir preferencias.
- Definir `valor` en columnas que deban ordenar/buscar/exportar; usar `texto` cuando el texto visible/exportable difiera del valor crudo.
- Para botones de acción por fila: columna sin `valor`, `titulo: ""` (no exportable) y `e.stopPropagation()` en el click.
- La paginación/fetch de datos queda fuera del componente; la tabla opera sobre el arreglo `filas` recibido.
- Limitaciones del diseño actual: selección basada en IDs numéricos; persistencia solo en `localStorage`; no persiste texto de búsqueda ni orden de filas.
- Si se cambia la librería de exportación, mantener la interfaz de `DatosSalida` para no tocar `TablaDatos`.

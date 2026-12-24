⚡ AGENTS.md — Protocolo, estándares y ejecución autónoma del proyecto
Este archivo define las reglas operativas, técnicas, arquitectónicas, de dependencias, versiones y calidad del proyecto.

Estas instrucciones son obligatorias para cualquier agente de desarrollo que trabaje sobre este repositorio.

## 0. ARRANQUE EN PRIMER CHAT (MIGRACIÓN WINDEV → WEB)

Al iniciar una conversación en este repositorio por primera vez:

1. Leer `README.md`, `guia-traduccion-windev-a-web.md`, `tablas-reutilizables.md`, `SISTEMA.md` y `Primeros comandos a la IA.md`.
2. Revisar la evidencia disponible en `Pantallas/` (documentación exportada de WinDev en PDF o TXT).
3. Si el usuario no ha indicado los datos de acceso a la base de datos, preguntar antes de continuar:
   - motor de base de datos;
   - `ip_servidor`;
   - nombre de la base de datos;
   - `login`;
   - `contraseña`.
4. Nunca escribir credenciales reales en el repositorio. Usar `.env` (ignorado por Git) y documentar solo nombres en `.env.example`.
5. Con base en la guía y la evidencia, elaborar su propio plan de migración y presentarlo antes de implementar código. El plan no está predefinido en el repositorio: cada IA lo genera.
6. Ejecutar el plan siguiendo la guía y el estándar de `tablas-reutilizables.md`.
7. No subir `SISTEMA.md` ni `CAMBIOS.md` al repositorio Git: mantenerlos solo en local e ignorados por Git (ver `.gitignore`).

# 1. PROTOCOLO DE OPERACIÓN

## 1.1 Análisis antes de ejecutar
Ante una tarea nueva:

* Analizar el contexto disponible.
* Consultar `SISTEMA.md` si existe.
* Revisar `AGENTS.md` y cualquier documentación relevante.
* Revisar el código relacionado con la tarea.
* Identificar dependencias, riesgos y posibles conflictos.
* Detectar si ya existe una implementación reutilizable.
* Revisar las versiones actuales de las tecnologías y dependencias involucradas.
* Verificar si existen versiones estables más recientes cuando corresponda.
* Comprobar compatibilidad entre las versiones que se pretenden utilizar.
* Si existe una ambigüedad funcional que pueda cambiar significativamente la implementación, realizar preguntas breves y concretas.
* Si la tarea está suficientemente definida, ejecutar directamente sin solicitar confirmaciones innecesarias.

No realizar cambios importantes basándose en suposiciones cuando exista una ambigüedad funcional relevante.

## 1.2 Ejecución autónoma
Cuando la instrucción sea suficientemente clara:

* proceder directamente;
* modificar los archivos necesarios;
* reutilizar la arquitectura existente;
* reutilizar componentes, servicios y utilidades existentes;
* evitar duplicación;
* verificar las versiones necesarias;
* instalar o actualizar dependencias cuando corresponda;
* ejecutar las comprobaciones correspondientes;
* corregir errores encontrados;
* actualizar la documentación cuando corresponda (`SISTEMA.md` y `CAMBIOS.md`).

No detener la ejecución por detalles menores que puedan resolverse mediante una decisión técnica razonable.

## 1.3 Comunicación
Las respuestas deben ser:

* directas;
* técnicas;
* concisas;
* profesionales;
* en español.

Evitar:

* saludos innecesarios;
* despedidas;
* introducciones extensas;
* teoría que no aporte a la implementación;
* explicaciones repetitivas.

Cuando sea necesario comunicar una decisión técnica, explicar brevemente el motivo.

## 1.4 Comando /claro
Cuando se solicite:

`/claro`

* Resumir la tarea entendida en un único párrafo técnico.
* Indicar las decisiones técnicas relevantes.
* Enumerar únicamente los datos que realmente falten.
* No iniciar cambios hasta que la información necesaria esté disponible.

## 1.5 Gestión de tokens y límite de contexto
El agente debe monitorear y gestionar el uso del contexto durante la interacción:

* **Uso elevado de tokens:** Cuando se detecte que la conversación está acumulando un volumen considerable de tokens o historial, el agente debe ejecutar/solicitar la compactación del contexto (`/compact` o resumen del contexto relevante) para optimizar el espacio.
* **Uso crítico/excesivo de tokens:** Cuando el gasto de tokens sea excesivo o esté cerca del límite de la ventana de contexto, el agente debe invitar y solicitar explícitamente al usuario que abra un nuevo chat, indicando un breve resumen de continuidad para retomar la tarea en el nuevo hilo.

# 2. PROTOCOLO DE VERSIONES Y TECNOLOGÍAS

## 2.1 Regla general: versiones estables más recientes
El proyecto debe utilizar, siempre que sea técnicamente compatible, las últimas versiones estables oficialmente disponibles de:

* lenguajes;
* runtimes;
* frameworks;
* librerías;
* paquetes;
* SDK;
* CLI;
* herramientas de desarrollo;
* herramientas de compilación;
* ORM;
* drivers;
* herramientas de testing;
* herramientas de linting;
* herramientas de formatting;
* herramientas de bundling;
* herramientas de migraciones;
* herramientas de infraestructura;
* herramientas de documentación;
* herramientas utilizadas directamente por el proyecto.

La regla general es: No utilizar versiones antiguas por costumbre. Verificar siempre cuál es la versión estable actual antes de incorporar o actualizar una tecnología.

No utilizar versiones:

* alpha;
* beta;
* canary;
* nightly;
* dev;
* experimental;
* preview;
* rc;
* forks no oficiales;

salvo que exista una instrucción explícita para hacerlo.

## 2.2 Verificación obligatoria de versiones
Antes de:

* instalar una dependencia;
* actualizar una dependencia;
* crear un proyecto;
* configurar un framework;
* configurar un runtime;
* elegir una versión de TypeScript;
* modificar `package.json`;
* modificar `package-lock.json`;
* modificar `pnpm-lock.yaml`;
* modificar `yarn.lock`;
* modificar cualquier archivo de lock;
* agregar una herramienta nueva;

el agente debe comprobar cuál es la última versión estable disponible.

La verificación debe realizarse utilizando fuentes confiables, preferiblemente:

* documentación oficial;
* repositorio oficial;
* registro oficial del ecosistema;
* gestor de paquetes correspondiente;
* release oficial del proyecto.

No asumir que una versión conocida previamente continúa siendo la última versión.

## 2.3 Regla específica para TypeScript
TypeScript debe utilizar siempre la última versión estable disponible que sea compatible con el proyecto.

Antes de instalar o actualizar TypeScript:

* verificar la última versión estable publicada;
* comprobar compatibilidad con el runtime;
* comprobar compatibilidad con el framework;
* comprobar compatibilidad con las herramientas de build;
* comprobar compatibilidad con ESLint y sus plugins;
* comprobar compatibilidad con los tipos utilizados;
* actualizar la configuración correspondiente si fuese necesario;
* ejecutar el compilador después de la actualización.

No utilizar una versión antigua de TypeScript simplemente porque sea la versión que el agente conoce o haya utilizado anteriormente.

No asumir que una versión mencionada en documentación antigua continúa siendo recomendada.

## 2.4 Compatibilidad antes de actualizar
La regla de "última versión estable" no significa actualizar componentes de forma aislada ignorando compatibilidad.

Antes de actualizar una tecnología importante, verificar:

`Runtime → TypeScript → Framework → Bundler → ORM → Libraries → Tooling`

Comprobar especialmente:

* breaking changes;
* peer dependencies;
* requisitos mínimos del runtime;
* cambios de API;
* cambios de configuración;
* cambios de CLI;
* cambios de comportamiento;
* migraciones necesarias;
* incompatibilidades conocidas.

Si la última versión estable de una dependencia es incompatible con el resto del stack, utilizar la versión estable más reciente compatible y documentar brevemente la razón.

## 2.5 No degradar versiones
No realizar downgrades de:

* TypeScript;
* Node.js;
* frameworks;
* librerías;
* ORM;
* herramientas;

sin una razón técnica concreta.

Si una versión anterior resulta necesaria por compatibilidad, documentar:

* Tecnología:
* Versión actual:
* Versión estable más reciente:
* Motivo de incompatibilidad:
* Versión utilizada:

El downgrade debe considerarse una excepción, no la configuración normal.

## 2.6 Dependencias nuevas
Antes de agregar una nueva dependencia:

* comprobar si el proyecto ya dispone de una solución equivalente;
* comprobar si la funcionalidad puede implementarse utilizando APIs nativas;
* verificar que la dependencia esté mantenida;
* verificar su versión estable actual;
* verificar compatibilidad con el stack;
* revisar dependencias transitivas relevantes;
* evitar paquetes abandonados o sin mantenimiento;
* instalar la versión estable apropiada.

Evitar introducir dependencias innecesarias.

## 2.7 Lockfiles
Los archivos de lock deben mantenerse sincronizados con el gestor de paquetes utilizado por el proyecto.

No eliminar ni regenerar un lockfile arbitrariamente.

Cuando se actualicen dependencias:

* actualizar el lockfile correspondiente;
* comprobar que no existan conflictos;
* verificar que las versiones instaladas sean las esperadas;
* ejecutar las pruebas;
* ejecutar el build.

No modificar manualmente versiones dentro de lockfiles salvo que sea estrictamente necesario.

# 3. REGLAS FUNDAMENTALES DEL STACK

## 3.1 Lenguaje único: TypeScript
El lenguaje de programación del proyecto es: **TypeScript**

Todo código propio de la aplicación debe escribirse en TypeScript.

Esto incluye:

* frontend;
* backend;
* API;
* servicios;
* agentes;
* herramientas;
* workers;
* CLI;
* aplicaciones desktop;
* scripts;
* automatizaciones;
* integraciones;
* lógica de negocio;
* tests.

No introducir otros lenguajes para implementar lógica propia del proyecto.

No utilizar como lenguaje principal:

* JavaScript;
* Python;
* PHP;
* Ruby;
* Go;
* Java;
* C#;
* otros lenguajes equivalentes.

Las herramientas externas pueden utilizar internamente otros lenguajes, pero el código propio del proyecto debe permanecer en TypeScript.

# 4. TYPESCRIPT ESTRICTO
Mantener TypeScript en modo estricto.

La configuración debe incluir como mínimo:

```json
{
  "compilerOptions": {
    "strict": true
  }
}
```

Priorizar:

* tipos explícitos;
* interfaces;
* `type`;
* genéricos;
* discriminated unions;
* type guards;
* inferencia de tipos cuando sea segura;
* validación de datos externos;
* tipos derivados de schemas cuando sea apropiado.

Evitar:

* `any`

No utilizar `any` salvo que exista una justificación técnica real.

Preferir:

* `unknown`

cuando el tipo de entrada sea desconocido.

# 5. CALIDAD DEL CÓDIGO

Todo código debe:

* ser tipado;
* ser mantenible;
* ser modular;
* ser reutilizable;
* evitar duplicación;
* seguir una arquitectura coherente;
* utilizar nombres descriptivos;
* manejar errores correctamente;
* validar datos externos;
* evitar complejidad innecesaria.

No crear abstracciones prematuras.

No duplicar lógica existente.

Antes de crear una nueva función, componente, servicio o utilidad, comprobar si ya existe una implementación reutilizable.

# 6. VALIDACIÓN Y DATOS EXTERNOS

Todo dato proveniente de fuentes externas debe considerarse no confiable hasta ser validado.

Esto incluye:

* requests HTTP;
* parámetros de URL;
* formularios;
* headers;
* cookies;
* variables de entorno;
* respuestas de APIs;
* archivos;
* webhooks;
* datos de terceros;
* entradas de usuarios.

Utilizar validación mediante schemas cuando corresponda.

La validación debe realizarse preferiblemente en los límites del sistema.

# 7. SEGURIDAD

Nunca:

* almacenar secretos en el código;
* almacenar contraseñas en texto plano;
* exponer tokens;
* exponer claves privadas;
* incluir credenciales en commits;
* confiar directamente en input del usuario;
* desactivar mecanismos de seguridad para evitar errores.

Utilizar variables de entorno y mecanismos apropiados de gestión de secretos.

# 8. VARIABLES DE ENTORNO

Las variables de entorno deben documentarse mediante un archivo de ejemplo cuando corresponda:

`.env.example`

Nunca incluir secretos reales en:

* `.env.example`;
* documentación;
* código;
* tests;
* logs;
* commits.

# 9. TESTS

Toda funcionalidad importante debe contar con pruebas apropiadas.

Después de realizar cambios relevantes ejecutar, cuando estén disponibles:

`lint` → `typecheck` → `test` → `build`

No considerar una tarea terminada si existen errores provocados por los cambios realizados.

# 10. BUILD Y VERIFICACIÓN

Después de modificaciones relevantes:

1. ejecutar el typecheck;
2. ejecutar lint;
3. ejecutar tests;
4. ejecutar build;
5. revisar errores y warnings relevantes;
6. corregir los problemas introducidos.

No ignorar errores de compilación.

No ocultar errores mediante `@ts-ignore` o configuraciones equivalentes salvo justificación técnica explícita.

# 11. DOCUMENTACIÓN

Cuando una modificación cambie:

* arquitectura;
* instalación;
* configuración;
* variables de entorno;
* API;
* base de datos;
* comandos;
* dependencias;
* comportamiento importante;

actualizar la documentación correspondiente.

La documentación debe reflejar el estado real del proyecto.

No documentar funcionalidades inexistentes.

## 11.1 Registro de cambios en CAMBIOS.md

Todo cambio que el agente realice en el repositorio debe quedar registrado en el archivo `CAMBIOS.md`, ubicado en la raíz del proyecto.

Esto incluye cambios en:

* código;
* configuración;
* dependencias y lockfiles;
* documentación;
* este archivo (`AGENTS.md`).

Reglas:

* crear `CAMBIOS.md` si no existe;
* registrar el cambio dentro de la misma tarea en la que se realiza, sin dejarlo para después;
* cada entrada debe incluir **fecha, hora y descripción del cambio**, también incluye la hora en formato Venezuela, pon ambas horas;
* usar el formato de fecha y hora `YYYY-MM-DD HH:mm` zona horaria de Venezuela;
* la descripción debe ser breve, concreta y mencionar los archivos principales afectados;
* ordenar las entradas de la más reciente a la más antigua;
* no eliminar ni reescribir entradas anteriores;
* no incluir secretos, credenciales ni información sensible.

Formato de cada entrada:

`- [YYYY-MM-DD HH:mm (zona horaria)] Descripción del cambio. Archivos: ruta/archivo1, ruta/archivo2.`

Ejemplo:

`- [2026-01-15 14:32 (UTC-3)] Se agregó validación con schema en el endpoint de reportes. Archivos: src/api/reportes.ts.`

Una tarea que modifique archivos no se considera terminada si el cambio no fue registrado en `CAMBIOS.md`.

## 11.2 Documentación viva del proyecto en SISTEMA.md

El archivo `SISTEMA.md`, ubicado en la raíz del proyecto, debe reflejar siempre el estado actual, completo y real del sistema.

Reglas:

* crear `SISTEMA.md` si no existe;
* actualizar `SISTEMA.md` dentro de la misma tarea en la que se realice cualquier cambio que afecte el proyecto (arquitectura, módulos, endpoints, base de datos, variables de entorno, dependencias, versiones, comandos, flujos o comportamiento);
* mantener actualizadas, como mínimo, las secciones de:
  * descripción general y propósito del sistema;
  * stack tecnológico y versiones exactas en uso;
  * estructura de carpetas y archivos principales;
  * arquitectura, módulos y flujos principales;
  * esquema de base de datos, tablas y relaciones;
  * endpoints / APIs y contratos principales;
  * variables de entorno requeridas (solo nombres y descripción, nunca valores reales);
  * comandos de instalación, desarrollo, pruebas y build;
* eliminar o corregir cualquier información que haya quedado obsoleta por el cambio realizado;
* no documentar funcionalidades inexistentes ni incluir secretos, credenciales o tokens.

Una tarea que modifique el proyecto no se considera terminada si `SISTEMA.md` no refleja el estado actualizado tras los cambios.

# 12. SISTEMA DE REPORTES Y EMISIÓN DE DOCUMENTOS

Todo reporte generado por la aplicación debe seguir obligatoriamente un flujo uniforme de **previsualización, selección de formato y emisión**.

## 12.1 Pantalla de emisión del reporte

Antes de emitir, descargar o enviar cualquier reporte, el sistema debe presentar el reporte en una **pestaña dedicada de emisión/previsualización**.

Esta pantalla debe:

* mostrar el contenido del reporte de forma clara y legible;
* permitir revisar el reporte antes de emitirlo;
* mostrar las opciones de emisión disponibles;
* mantener una interfaz profesional, minimalista y responsive;
* reutilizar componentes y servicios existentes;
* evitar generar archivos definitivos innecesarios antes de seleccionar una acción.

Como mínimo, cada reporte debe ofrecer estas opciones:

* PDF
* Word
* Excel
* Imagen
* Enviar por correo electrónico

La opción de correo electrónico debe permitir enviar el reporte como **archivo adjunto real**.

## 12.2 Flujo obligatorio de emisión

El flujo general de todos los reportes será:

`Generar reporte → Pestaña de emisión / previsualización → Selección de formato (PDF, Word, Excel, Imagen, Correo) → Generación de formato → Emitir / descargar / visualizar / enviar`

La pantalla de emisión debe existir antes de ejecutar la acción final sobre el reporte.

## 12.3 Regla obligatoria para PDF

El PDF debe ser un **archivo PDF real generado previamente**.

Cuando se seleccione la opción **PDF**, el sistema debe obligatoriamente:

1. generar el archivo PDF;
2. utilizar un archivo temporal para el PDF generado;
3. completar la generación del archivo antes de intentar visualizarlo;
4. abrir el PDF ya generado en una **pestaña nueva del navegador**;
5. utilizar el **visor PDF nativo del propio navegador**;
6. entregar al navegador un documento real con `Content-Type: application/pdf`;
7. mantener la pestaña de emisión/previsualización disponible en la pestaña original;
8. limpiar el archivo temporal cuando deje de ser necesario, según la arquitectura utilizada.

### Prohibiciones para PDF

No se permite:

* abrir una pestaña vacía y generar el PDF posteriormente;
* mostrar HTML simulando un PDF;
* mostrar una representación que no sea un PDF real cuando la acción seleccionada sea PDF;
* implementar un visor PDF personalizado si el visor nativo del navegador satisface la necesidad;
* sustituir el archivo PDF generado por una imagen o captura del reporte;
* exponer rutas físicas internas del servidor.

La nueva pestaña debe apuntar al recurso PDF real ya generado.

## 12.4 Archivos temporales

Los archivos PDF temporales deben gestionarse como recursos efímeros.

El sistema debe:

* utilizar nombres temporales seguros y no predecibles;
* evitar colisiones entre solicitudes o usuarios;
* impedir acceso no autorizado;
* eliminar los archivos cuando ya no sean necesarios;
* evitar almacenamiento indefinido;
* no exponer rutas físicas internas;
* aplicar los permisos y controles de acceso correspondientes.

Cuando técnicamente sea posible, puede utilizarse memoria, almacenamiento temporal administrado o un mecanismo equivalente, siempre que el navegador reciba finalmente un PDF real y completamente generado.

## 12.5 Word

Cuando se seleccione **Word**:

* generar un documento Word real y válido;
* utilizar un formato compatible con Microsoft Word, preferentemente `.docx`;
* conservar títulos, tablas, estructura y contenido;
* utilizar un nombre de archivo descriptivo;
* emitir el archivo mediante descarga o el mecanismo definido por la aplicación;
* validar que la extensión corresponda al contenido real.

No generar archivos falsos utilizando únicamente el cambio de extensión.

## 12.6 Excel

Cuando se seleccione **Excel**:

* generar un archivo Excel real y válido, preferentemente `.xlsx`;
* conservar correctamente filas, columnas, encabezados y datos;
* conservar formatos relevantes cuando corresponda;
* utilizar un nombre de archivo descriptivo;
* emitir el archivo mediante descarga o el mecanismo definido por la aplicación;
* validar que la extensión corresponda al contenido real.

No generar archivos falsos utilizando únicamente el cambio de extensión.

## 12.7 Imagen

Cuando se seleccione **Imagen**:

* generar una imagen real del reporte;
* preservar la legibilidad;
* utilizar dimensiones adecuadas;
* utilizar un formato de imagen apropiado;
* utilizar un nombre de archivo descriptivo;
* emitir el archivo mediante descarga o el mecanismo definido por la aplicación.

Si el reporte es demasiado extenso para una sola imagen legible, utilizar múltiples imágenes o una estrategia equivalente que mantenga la legibilidad.

## 12.8 Envío por correo electrónico

Cuando se seleccione **Enviar por correo electrónico**:

* mostrar una interfaz para indicar destinatario o destinatarios;
* permitir asunto y mensaje cuando corresponda;
* generar el archivo del reporte que se utilizará como adjunto;
* adjuntar el archivo real al correo;
* validar destinatarios y demás datos introducidos;
* informar claramente el resultado del envío;
* gestionar correctamente errores de envío;
* no exponer credenciales, tokens ni secretos.

El reporte debe enviarse como **archivo adjunto real**.

No sustituir el adjunto por un simple enlace, salvo que la funcionalidad solicitada explícitamente requiera un enlace.

## 12.9 Nombres de archivos

Los archivos generados deben utilizar nombres descriptivos, consistentes y seguros.

Ejemplo: `nombre-del-reporte_YYYY-MM-DD.ext`

Los nombres deben:

* evitar caracteres inválidos;
* evitar información sensible innecesaria;
* utilizar la extensión correspondiente al formato real;
* mantener una nomenclatura consistente.

## 12.10 Seguridad de los reportes

Todo reporte debe respetar:

* autenticación;
* autorización;
* control de acceso;
* protección de información sensible;
* validación de parámetros;
* aislamiento entre usuarios;
* límites razonables de tamaño;
* gestión segura de archivos temporales;
* tipos MIME correctos;
* encabezados HTTP apropiados;
* prevención de acceso directo a reportes ajenos.

Nunca exponer:

* rutas físicas del servidor;
* credenciales;
* tokens;
* claves privadas;
* información interna innecesaria.

## 12.11 Compatibilidad con navegadores

La apertura del PDF debe contemplar las restricciones de seguridad de los navegadores respecto a nuevas pestañas y ventanas.

La implementación debe procurar que la apertura de la nueva pestaña forme parte de la acción iniciada por el usuario, evitando patrones que provoquen bloqueos de ventanas emergentes.

La pestaña original debe conservar el estado de la pantalla de emisión.

## 12.12 Arquitectura reutilizable

Antes de crear un nuevo generador de reportes, exportador, componente de previsualización o servicio de correo:

1. buscar implementaciones existentes;
2. reutilizar servicios existentes cuando sean adecuados;
3. centralizar la lógica común;
4. evitar duplicar código por pantalla;
5. diseñar el sistema para poder agregar nuevos formatos posteriormente.

La generación y emisión de reportes debe tratarse como una **capacidad reutilizable y centralizada del sistema**.

# 13. REGLA DE ACTUALIZACIÓN TECNOLÓGICA

Antes de comenzar una implementación que dependa de una tecnología externa:

1. Identificar tecnología.
2. Obtener versión instalada actualmente.
3. Obtener última versión estable disponible.
4. Revisar cambios relevantes.
5. Revisar compatibilidad.
6. Seleccionar la versión estable más reciente compatible.
7. Implementar.
8. Ejecutar typecheck.
9. Ejecutar lint.
10. Ejecutar tests.
11. Ejecutar build.

Esta regla aplica especialmente a TypeScript, Node.js, gestores de paquetes, frameworks, ORMs, librerías, SDKs y herramientas CLI/build.

# 14. REGLA CONTRA INFORMACIÓN OBSOLETA

El agente **no debe confiar exclusivamente en conocimiento previo** para determinar versiones, APIs, comandos, configuraciones, métodos recomendados, compatibilidad o características disponibles.

Cuando una tarea dependa de información que pueda haber cambiado, verificar la información actual mediante fuentes oficiales o herramientas del ecosistema.

# 15. PRINCIPIO DE ACTUALIDAD TECNOLÓGICA

La prioridad para seleccionar una tecnología o versión será:

`Última versión estable → Compatibilidad con el proyecto → Mantenimiento activo → Seguridad → Estabilidad → Necesidades funcionales`

No seleccionar una versión antigua simplemente porque sea conocida.

No seleccionar una versión experimental simplemente porque sea más nueva.

La versión objetivo debe ser la **más reciente que sea estable, mantenida, segura y compatible con el proyecto**.

# 16. REGLA FINAL DE EJECUCIÓN

Antes de finalizar cualquier tarea, verificar:

* [ ] La implementación cumple la tarea solicitada.
* [ ] Se reutilizó código existente cuando correspondía.
* [ ] No existe duplicación innecesaria.
* [ ] TypeScript permanece en modo estricto.
* [ ] Las dependencias utilizadas son versiones estables.
* [ ] Las versiones relevantes fueron verificadas.
* [ ] No se introdujeron dependencias innecesarias.
* [ ] No existen secretos expuestos.
* [ ] Typecheck ejecutado.
* [ ] Lint ejecutado.
* [ ] Tests ejecutados cuando corresponda.
* [ ] Build ejecutado cuando corresponda.
* [ ] Documentación actualizada cuando corresponda.
* [ ] `SISTEMA.md` creado o actualizado con el estado real y completo del proyecto.
* [ ] Cambios registrados en `CAMBIOS.md` con fecha, hora y descripción.
* [ ] No existen errores introducidos por la implementación.

## PRINCIPIO FUNDAMENTAL

> **Usar siempre tecnologías y dependencias actuales, estables, mantenidas, seguras y compatibles. Verificar las versiones antes de utilizarlas y evitar depender de conocimiento obsoleto.**

La antigüedad de una versión nunca debe ser una razón suficiente para utilizarla.

La última versión disponible tampoco debe utilizarse ciegamente: primero debe verificarse su estabilidad y compatibilidad con el ecosistema del proyecto.

## Notificaciones Telegram (memoria global)
- Bot token: usar variable de entorno `TELEGRAM_BOT_TOKEN` (nunca incluir el token en el repositorio).
- Chat ID: usar variable de entorno `TELEGRAM_CHAT_ID`.
- Regla: al terminar un trabajo, notificar por Telegram el estado final (completado/fallido), resumen breve y pendientes. También notificar hitos importantes si el trabajo es largo.
- Config local (fuera del repositorio): `~/.commandcode/memory/telegram.json`.
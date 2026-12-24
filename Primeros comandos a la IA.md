# Primeros comandos a la IA

Instrucciones para arrancar la migración WinDev → web desde el primer chat de IA en este repositorio. La IA debe saber qué leer y qué preguntar al recibir el prompt inicial; el plan de migración lo elabora cada IA con base en la guía y la evidencia (no hay un plan fijo predefinido en el repositorio).

## Prompt para el primer chat (copiar y pegar)

```text
Quiero que leas el documento guia-traduccion-windev-a-web.md y me ayudes a migrar una app de WinDev a web, y haz un plan de migración.

Antes de empezar, lee también README.md, tablas-reutilizables.md, AGENTS.md y SISTEMA.md.
La documentación exportada de WinDev (PDF o TXT) está en la carpeta Pantallas/.

Si no te he dado los datos de conexión a la base de datos, pregúntamelos antes de continuar:
motor de base de datos, ip_servidor, nombre de la base de datos, login y contraseña.

Con esa información, analiza la documentación exportada, elabora tu plan de migración
y comienza el proceso siguiendo la guía.
```

## Datos de acceso a la base de datos

Si el usuario no los ha indicado, la IA debe preguntar explícitamente:

| Dato | Ejemplo | Nota |
|---|---|---|
| Motor de base de datos | SQL Server, MariaDB, MySQL, PostgreSQL | Indispensable para adaptar el SQL |
| ip_servidor | `192.168.1.10` o `localhost` | Host/IP del servidor |
| Nombre de la base de datos | `mi_base` | Base de datos origen/objetivo |
| Login | usuario de BD (solo lectura preferible) | Nunca escribir en el repo |
| Contraseña | — | Nunca escribir en el repo |

Reglas de seguridad:

- No guardar credenciales reales en el repositorio (ni en código, ni en docs, ni en commits).
- Si se necesitan para ejecutar algo, usar variables de entorno en `.env` (ignorado por Git) y documentar solo los nombres en `.env.example`.
- Para el análisis inicial, preferir un usuario de base de datos de solo lectura o una copia.

## Comportamiento esperado de la IA en el primer chat

1. Leer `README.md`, `guia-traduccion-windev-a-web.md`, `tablas-reutilizables.md`, `AGENTS.md` y `SISTEMA.md`.
2. Revisar la evidencia disponible en `Pantallas/` (PDF/TXT) y detectar qué falta.
3. Si faltan, preguntar los datos de acceso a la base de datos listados arriba.
4. Con base en la guía y la evidencia, elaborar su propio plan de migración y presentarlo antes de implementar código.
5. Ejecutar el plan siguiendo la guía y el estándar de `tablas-reutilizables.md` en cada pantalla.

## Nota

- No hay un plan de migración fijo en el repositorio: cada IA debe generarlo a partir de la guía y la evidencia.
- La evidencia puede ser únicamente la documentación exportada desde WinDev a PDF (o TXT). No es obligatorio tener el proyecto WinDev original (`.wdw`, `.wdg`, `.WDR`).
- Si además existen capturas de pantalla, colocarlas en `Pantallas/` como apoyo visual.

# Migración de WinDev a Web

Repositorio base para migrar una aplicación WinDev a una aplicación web manteniendo paridad funcional 1:1. Contiene la guía operativa, el estándar de tablas y las reglas de trabajo del proyecto.

## Descripción en otros idiomas

- **English:** Base repository for migrating a WinDev application to a web application while preserving 1:1 functional parity. It contains the operating guide, the table standard and the project working rules.
- **Français :** Dépôt de base pour migrer une application WinDev vers une application web en conservant une parité fonctionnelle 1:1. Il contient le guide opérationnel, le standard des tableaux et les règles de travail du projet.

## Contenido del repositorio

- `guia-traduccion-windev-a-web.md`: guía detallada de extracción de PDFs y traducción a web.
- `tablas-reutilizables.md`: estándar obligatorio para tablas/listados.
- `Primeros comandos a la IA.md`: prompt inicial y datos que la IA debe pedir al abrir el primer chat.
- `AGENTS.md`: reglas operativas, de calidad, versiones y documentación.
- `SISTEMA.md` y `CAMBIOS.md`: documentos locales de seguimiento (no se suben al repositorio).
- `Pantallas/`: colocar aquí la documentación exportada desde WinDev en PDF o TXT (fuente principal).

## Inicio rápido (primer chat de IA)

1. Exportar desde WinDev la documentación de las pantallas (PDF o TXT) y colocarla en `Pantallas/`.
2. Abrir el chat de la IA en este repositorio y pegar el prompt de `Primeros comandos a la IA.md`.
3. La IA lee la guía y el estándar, revisa `Pantallas/` y pregunta los datos de acceso a la base de datos:
   motor, `ip_servidor`, nombre de la base de datos, `login` y `contraseña`.
4. Con esa información, la IA analiza la evidencia y elabora su propio plan de migración.
5. Ejecuta el plan siguiendo la guía y el estándar de `tablas-reutilizables.md`.

## Prerrequisitos

- Documentación exportada desde WinDev a PDF (o TXT) — es la fuente principal de evidencia.
- Opcional: capturas de pantalla como apoyo visual y proyecto WinDev original (`.wdw`, `.wdg`, `.WDR`) si está disponible.
- Datos de conexión a la base de datos: motor, `ip_servidor`, nombre de la base de datos, `login` y `contraseña`.
- Credenciales/configuración solo como referencia operativa: nunca subir secretos al repo (usar `.env`, fuera de Git).
- Node.js LTS estable y gestor de paquetes del proyecto (cuando exista el código web).
- Git.

## Nota sobre el plan

No hay un plan de migración predefinido en este repositorio. `guia-traduccion-windev-a-web.md` contiene el enfoque y las recomendaciones; cada IA debe elaborar su propio plan a partir de esa guía y de la evidencia disponible.

# Migración de WinDev a Web · Migrating WinDev to Web · Migration de WinDev vers le Web

[Español](#español) | [English](#english) | [Français](#français)

---

## Español

### Migración de WinDev a Web

Repositorio base para migrar una aplicación WinDev a una aplicación web manteniendo paridad funcional 1:1. Contiene la guía operativa, el estándar de tablas y las reglas de trabajo del proyecto.

#### Contenido del repositorio

- `guia-traduccion-windev-a-web.md`: guía detallada de extracción de PDFs y traducción a web.
- `tablas-reutilizables.md`: estándar obligatorio para tablas/listados.
- `Primeros comandos a la IA.md`: prompt inicial y datos que la IA debe pedir al abrir el primer chat.
- `AGENTS.md`: reglas operativas, de calidad, versiones y documentación.
- `SISTEMA.md` y `CAMBIOS.md`: documentos locales de seguimiento (no se suben al repositorio).
- `Pantallas/`: colocar aquí la documentación exportada desde WinDev en PDF o TXT (fuente principal).

#### Inicio rápido (primer chat de IA)

1. Exportar desde WinDev la documentación de las pantallas (PDF o TXT) y colocarla en `Pantallas/`.
2. Abrir el chat de la IA en este repositorio y pegar el prompt de `Primeros comandos a la IA.md`.
3. La IA lee la guía y el estándar, revisa `Pantallas/` y pregunta los datos de acceso a la base de datos:
   motor, `ip_servidor`, nombre de la base de datos, `login` y `contraseña`.
4. Con esa información, la IA analiza la evidencia y elabora su propio plan de migración.
5. Ejecuta el plan siguiendo la guía y el estándar de `tablas-reutilizables.md`.

#### Prerrequisitos

- Documentación exportada desde WinDev a PDF (o TXT) — es la fuente principal de evidencia.
- Opcional: capturas de pantalla como apoyo visual y proyecto WinDev original (`.wdw`, `.wdg`, `.WDR`) si está disponible.
- Datos de conexión a la base de datos: motor, `ip_servidor`, nombre de la base de datos, `login` y `contraseña`.
- Credenciales/configuración solo como referencia operativa: nunca subir secretos al repo (usar `.env`, fuera de Git).
- Node.js LTS estable y gestor de paquetes del proyecto (cuando exista el código web).
- Git.

#### Nota sobre el plan

No hay un plan de migración predefinido en este repositorio. `guia-traduccion-windev-a-web.md` contiene el enfoque y las recomendaciones; cada IA debe elaborar su propio plan a partir de esa guía y de la evidencia disponible.

---

## English

### Migrating WinDev to Web

Base repository for migrating a WinDev application to a web application while preserving 1:1 functional parity. It contains the operating guide, the table standard and the project working rules.

#### Repository contents

- `guia-traduccion-windev-a-web.md`: detailed guide for extracting PDFs and translating to the web.
- `tablas-reutilizables.md`: mandatory standard for tables/lists.
- `Primeros comandos a la IA.md`: initial prompt and the data the AI must ask for when opening the first chat.
- `AGENTS.md`: operating, quality, versioning and documentation rules.
- `SISTEMA.md` and `CAMBIOS.md`: local tracking documents (not uploaded to the repository).
- `Pantallas/`: place the documentation exported from WinDev in PDF or TXT here (main source).

#### Quick start (first AI chat)

1. Export the screen documentation from WinDev (PDF or TXT) and place it in `Pantallas/`.
2. Open the AI chat in this repository and paste the prompt from `Primeros comandos a la IA.md`.
3. The AI reads the guide and the standard, reviews `Pantallas/` and asks for the database access data:
   engine, `ip_servidor`, database name, `login` and password.
4. With that information, the AI analyzes the evidence and builds its own migration plan.
5. It executes the plan following the guide and the `tablas-reutilizables.md` standard.

#### Prerequisites

- Documentation exported from WinDev to PDF (or TXT) — it is the main evidence source.
- Optional: screenshots as visual support and the original WinDev project (`.wdw`, `.wdg`, `.WDR`) if available.
- Database connection data: engine, `ip_servidor`, database name, `login` and password.
- Credentials/configuration only as operational reference: never upload secrets to the repository (use `.env`, outside Git).
- Stable Node.js LTS and the project's package manager (once the web code exists).
- Git.

#### Note about the plan

There is no predefined migration plan in this repository. `guia-traduccion-windev-a-web.md` contains the approach and recommendations; each AI must build its own plan from that guide and the available evidence.

---

## Français

### Migration de WinDev vers le Web

Dépôt de base pour migrer une application WinDev vers une application web en conservant une parité fonctionnelle 1:1. Il contient le guide opérationnel, le standard des tableaux et les règles de travail du projet.

#### Contenu du dépôt

- `guia-traduccion-windev-a-web.md` : guide détaillé pour l'extraction des PDF et la traduction vers le web.
- `tablas-reutilizables.md` : standard obligatoire pour les tableaux/listes.
- `Primeros comandos a la IA.md` : prompt initial et données que l'IA doit demander à l'ouverture du premier chat.
- `AGENTS.md` : règles opérationnelles, de qualité, de versions et de documentation.
- `SISTEMA.md` et `CAMBIOS.md` : documents locaux de suivi (non envoyés au dépôt).
- `Pantallas/` : placer ici la documentation exportée depuis WinDev en PDF ou TXT (source principale).

#### Démarrage rapide (premier chat IA)

1. Exporter depuis WinDev la documentation des écrans (PDF ou TXT) et la placer dans `Pantallas/`.
2. Ouvrir le chat IA dans ce dépôt et coller le prompt de `Primeros comandos a la IA.md`.
3. L'IA lit le guide et le standard, examine `Pantallas/` et demande les données d'accès à la base de données :
   moteur, `ip_servidor`, nom de la base de données, `login` et mot de passe.
4. Avec ces informations, l'IA analyse les éléments de preuve et élabore son propre plan de migration.
5. Exécuter le plan en suivant le guide et le standard de `tablas-reutilizables.md`.

#### Prérequis

- Documentation exportée depuis WinDev en PDF (ou TXT) — c'est la principale source de preuve.
- Facultatif : captures d'écran comme support visuel et projet WinDev original (`.wdw`, `.wdg`, `.WDR`) s'il est disponible.
- Données de connexion à la base de données : moteur, `ip_servidor`, nom de la base de données, `login` et mot de passe.
- Identifiants/configuration uniquement comme référence opérationnelle : ne jamais envoyer de secrets au dépôt (utiliser `.env`, hors Git).
- Node.js LTS stable et gestionnaire de paquets du projet (lorsque le code web existera).
- Git.

#### Remarque sur le plan

Il n'y a pas de plan de migration prédéfini dans ce dépôt. `guia-traduccion-windev-a-web.md` contient l'approche et les recommandations ; chaque IA doit élaborer son propre plan à partir de ce guide et des éléments de preuve disponibles.

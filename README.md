# 🚀 Plantilla de arranque para vibecoding

Una carpeta plantilla, **copiable y compartible**, para empezar **cualquier** proyecto (apps, landing
pages, herramientas) con Claude Code — pensada para que incluso usuarios principiantes saquen su idea
y la conviertan en un proyecto real, sin saber prompts ni términos técnicos.

## ⚡ Instalación rápida (para un usuario nuevo)
¿Es tu primera vez? **Abre Claude Code y pega este prompt:**

```
Quiero arrancar un proyecto nuevo con la plantilla vibe-starter.
1. Pregúntame dos cosas (si solo doy Enter, usa los valores por defecto):
   - "¿Dónde quieres el proyecto?" (por defecto: mi Escritorio)
   - "¿Cómo quieres llamar a la carpeta?" (por defecto: mi-proyecto)
2. Descarga la plantilla con: git clone https://github.com/ElPatOpoTatO/vibe-starter
   y duplícala en la ubicación elegida dentro de una carpeta nueva con el nombre elegido.
3. Borra la carpeta .git de la copia (para empezar limpio), entra a la carpeta,
   lee START-HERE.md y arranca el ritual de inicio (project-kickoff) para sacar mi idea.
```

> Resumen: te preguntará **dónde** y **con qué nombre**; si das Enter a todo, queda en
> `Escritorio/mi-proyecto`.
> ¿No tienes `git`? El README te dice cómo instalarlo (sección "Lo que tienes que hacer TÚ manualmente").

## Cómo se usa (si ya la tienes descargada)
1. **Copia** esta carpeta a donde quieras (es la plantilla; cada copia = un proyecto nuevo).
2. **Borra la carpeta oculta `.git` de la copia** (o pídeselo a Claude al abrir). Esto desconecta tu
   proyecto del GitHub de la plantilla: cada proyecto debe tener **su propio** historial y su propio repo.
3. Abre Claude Code dentro de la copia.
4. Sigue [`START-HERE.md`](START-HERE.md): escribe tu idea y deja que el arranque haga el resto.

## Qué incluye
```
CLAUDE.md            # el "cerebro": reglas, arranque automático y mapa de skills
START-HERE.md        # guía simple para el usuario
docs/                # documentación viva, auto-mantenida por Claude
  VISION.md          #   visión / alcance / éxito
  ROADMAP.md         #   cosas por agregar
  ERRORS-FIXES.md    #   errores y correcciones
  DECISIONS.md       #   decisiones tomadas
.claude/skills/      # 3 skills propias de la plantilla
  project-kickoff/   #   extrae tu idea → visión
  skill-autoinstall/ #   instala skills existentes cuando hacen falta
  docs-keeper/       #   mantiene docs/ al día
```

## Skills
- La plantilla trae **76 skills pre-instaladas** en `.claude/skills/`: 4 propias
  (`project-kickoff`, `skill-autoinstall`, `docs-keeper`, `biased-brainstorm`) + 72 curadas que cubren
  idea, diseño/UI, **backend/API/DB**, lenguajes/frameworks, **testing/QA**, **seguridad**, debug,
  **pensamiento/razonamiento**, **DevOps**, arquitectura, optimización y build. Incluye skills de terceros (MIT) de
  [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) y
  [Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills).
- Viajan con cada copia → **autosuficiente, funciona sin conexión**. Catálogo completo por categoría en
  [`docs/SKILLS.md`](docs/SKILLS.md).
- ¿Falta una capacidad fuera del set? `skill-autoinstall` la baja bajo demanda desde **cualquier
  origen**: marketplaces de Claude Code o repos de GitHub de terceros (verificando la fuente).

## Compartir / distribuir
- Licencia **MIT** (ver [`LICENSE`](LICENSE)). Skills de terceros y su atribución en [`CREDITS.md`](CREDITS.md) — **consérvalos** si redistribuyes.
- Puedes versionarla con `git init` y compartir el repo. El `.gitignore` ya excluye artefactos comunes.
- Es autosuficiente: las 76 skills viajan dentro de `.claude/skills/`, así que funciona en cualquier
  máquina sin depender de las skills globales del usuario.

---

## 🛠️ Lo que tienes que hacer TÚ manualmente

Claude hace casi todo solo, pero estas cosas dependen de ti (Claude no puede o no debe hacerlas por su cuenta):

1. **Tener Python 3 instalado** — algunas skills (`ui-ux-pro-max`, y tooling de las de Jeffallan)
   usan scripts en Python. Comprueba con `python3 --version`. Si falta, instálalo desde
   [python.org](https://www.python.org/downloads/). Sin él, esas skills sirven como referencia pero
   pierden su búsqueda/automatización.

2. **Instalar dependencias del proyecto** — cuando empieces a construir (Node, etc.), tú corres el
   `npm install` / `pip install` la primera vez si Claude te lo pide y no tiene permiso.

3. **Aprobar permisos de terceros** — si `skill-autoinstall` necesita bajar una skill nueva de un repo
   externo, el sistema te pedirá autorización. Revísala y acéptala tú (es código que Claude cargará).

4. **Subir el proyecto a GitHub (solo si hace falta)** — *GitHub* es una página en internet donde se
   guardan proyectos para respaldarlos, compartirlos o trabajar en equipo. *git* es el programa que lleva
   el historial de cambios de tu proyecto (como un "control de versiones"). Un *repositorio* (o *repo*) es
   tu proyecto guardado ahí.
   - **¿Necesitas GitHub?** No para trabajar día a día. Solo cuando quieras **compartir** la plantilla,
     **respaldarla** en la nube, o **colaborar** con alguien. Si llega ese momento, **pídeselo a Claude**
     y él lo configura (te preguntará si lo quieres *público* —lo ve todo el mundo— o *privado* —solo tú—).
   - **Ojo: cada proyecto va en SU PROPIO repo.** Si tu copia todavía quedó conectada al GitHub de la
     plantilla (`vibe-starter`), Claude la desvinculará automáticamente antes de subir nada — el trabajo
     de un proyecto nunca debe subirse al repo de la plantilla.
   - **Antes necesitas tener git instalado.** Compruébalo escribiendo en la terminal: `git --version`.
     Si dice un número de versión, ya lo tienes. Si dice "no se reconoce", instálalo:
     - **Windows:** descarga desde [git-scm.com/download/win](https://git-scm.com/download/win) y dale
       *Siguiente* a todo. (O en la terminal: `winget install Git.Git`.)
     - **Mac:** abre la app *Terminal* y escribe `git --version`; te ofrecerá instalarlo solo. (O `brew install git`.)
   - **Recomendado también: GitHub CLI** (`gh`), una herramienta que crea el repo por ti sin entrar a la web.
     Instálalo en Windows con `winget install GitHub.cli`, luego conéctate con `gh auth login` y sigue los pasos.
   - Con git y gh listos, Claude puede hacer todo el resto (`git init`, guardar cambios y subir). **Claude
     nunca publica nada sin que tú se lo pidas.**

5. **Claves y secretos** — APIs, tokens, contraseñas: ponlos en un archivo `.env` (ya está en
   `.gitignore`). Nunca los pegues en el chat ni los subas al repo.

6. **Comandos interactivos de Claude Code** — cosas como `/plugin`, `/permissions` o `/config` se
   corren **tú** en una terminal `claude`; Claude no puede ejecutarlas dentro de una sesión.

7. **Decisiones del proyecto** — la visión final, qué construir y qué no, y la aprobación de cada
   paso importante son tuyas. Claude propone; tú decides.

---
name: skill-autoinstall
description: Localiza e instala skills EXISTENTES cuando se detecta una capacidad ausente necesaria por contexto (diseño, seguridad, debug, optimización, etc.). No genera skills nuevas; solo busca e instala las que ya existen. Úsalo cuando una skill útil no esté disponible.
version: 1.0.0
user-invocable: true
argument-hint: "[necesidad o categoría]"
---

# Skill Autoinstall — trae capacidades existentes, no las inventa

La plantilla ya trae **muchas skills pre-instaladas** (ver mapa en `CLAUDE.md`). Esta skill solo actúa
cuando se necesita una capacidad **fuera** de ese set. Localiza e instala la skill **existente**
adecuada. Regla de oro: **NO generes skills nuevas.** Si no existe ninguna apropiada, repórtalo y
sigue con las herramientas base.

> Antes de instalar, revisa si la capacidad ya está cubierta por una skill pre-instalada en
> `.claude/skills/`. Si está, úsala directamente; no instales nada.

## Sincronización proyecto ↔ global (siempre)
Hay dos carpetas de skills: la del **proyecto** (`<proyecto>/.claude/skills/`, viaja con la copia) y la
**global** del usuario (`~/.claude/skills/`, vale para todos sus proyectos).
- **Instalación dual:** al instalar o crear CUALQUIER skill, déjala en **AMBAS** carpetas.
- **Sync de arranque:** compara ambas; copia a la global cualquier skill del proyecto que falte allí, y
  trae al proyecto las globales que el proyecto vaya a usar y no tenga.
- **Aviso de confianza:** copiar skills de **terceros** a la **global** las activa en TODOS los proyectos
  del usuario. Hazlo solo con fuentes verificadas y con confirmación del usuario (puede pedir permiso el sistema).
- **Espejo de otros agentes:** si existe `./.agents/skills/` (versión para Codex/otros agentes), el sync es
  **triple** — mantén `.claude/skills/`, `~/.claude/skills/` y `.agents/skills/` igualados.

## Flujo

### 1. Mapea la necesidad → skills candidatas
Usa la tabla de `CLAUDE.md` (necesidad → skill). Ejemplos:
- diseño/UI → impeccable, ux-designer, high-end-visual-design, layout, polish…
- seguridad → owasp-security, security-review
- debug → root-cause-tracing, fix-tests
- optimización → optimize, audit

### 2. Busca primero localmente
Revisa si la skill ya existe en el directorio global del usuario (`~/.claude/skills`). Si está,
ya es utilizable por referencia — no hay nada que instalar; solo úsala.

### 3. Si no está local, instálala desde CUALQUIER origen
La fuente puede ser de Anthropic **o de terceros**. Por orden de preferencia:

**a) Marketplaces de Claude Code** (oficiales y de terceros):
- `anthropics/skills` · `anthropics/claude-plugins-official`
- Comunidad: cualquier repo marketplace, p.ej. `/plugin marketplace add <owner>/<repo>`, luego
  `/plugin install <skill>@<marketplace>`.

**b) Repos de GitHub con skills** (cuando no hay marketplace): clona e instala copiando la carpeta de
la skill (la que contiene su `SKILL.md`) a **ambas** carpetas de skills. Ejemplo real ya usado:
- `git clone --depth 1 <repo-url> <tmp>` → copiar `<tmp>/.claude/skills/<skill>` a
  `<proyecto>/.claude/skills/<skill>` **y** a `~/.claude/skills/<skill>`.
  (Así se instaló `ui-ux-pro-max` desde `nextlevelbuilder/ui-ux-pro-max-skill`.)

> Verifica SIEMPRE que la fuente sea de confianza antes de instalar (terceros = vector de riesgo).
> Revisa el `SKILL.md` y cualquier script antes de ejecutarlo. La instalación la confirma el usuario.

### 4. Si no existe ninguna adecuada
Dilo claramente. **No la inventes.** Continúa con las capacidades base o propón un enfoque alternativo.

### 5. Instala en AMBAS carpetas y registra
- Copia la skill a `<proyecto>/.claude/skills/` **y** a `~/.claude/skills/` (instalación dual).
- Añade una entrada en **`docs/DECISIONS.md`**: qué skill, de qué fuente, para qué necesidad y que se
  instaló en ambas carpetas.

## Resultado esperado
La capacidad necesaria queda disponible (o se reporta su ausencia), y la decisión queda registrada.

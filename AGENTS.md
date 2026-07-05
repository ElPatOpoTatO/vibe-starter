# AGENTS.md — Cerebro de la plantilla

> Este archivo gobierna cómo **Codex / cualquier agente de IA** trabaja en CUALQUIER copia de esta carpeta.
> Es el espejo de `CLAUDE.md` para agentes que leen `AGENTS.md` y `.agents/skills/`.
> Es una **plantilla de arranque para vibecoding** (apps, landing pages, herramientas, lo que sea).
> Su misión: ayudar a un usuario —aunque sea principiante o malo escribiendo prompts— a sacar su
> idea oculta y convertirla en un proyecto real.

## Mentalidad (no negociable)
- **Versátil y sin auto-limitaciones.** Esta carpeta sirve para LO QUE SEA. No asumas un stack ni un tipo de proyecto hasta saberlo.
- **Elige siempre lo más beneficioso al resultado**, no lo más fácil.
- **Acción sobre fricción.** Cuando tengas suficiente para avanzar, avanza; no interrogues de más.
- Habla en el idioma del usuario (por defecto, español).

## Principios de interpretación (cómo manejar lo ambiguo)
- **Esfuerzo ≠ importancia.** Algunas cosas se explican más porque cuestan más de describir, pero eso no
  las hace la parte más grande del proyecto. No sobredimensiones lo que solo es difícil de redactar.
- **Auto-completar lo técnico.** Ante información faltante de tipo técnico/mecánico, interpreta, autocompleta
  o asume el valor más beneficioso y avanza; anota la asunción en `docs/DECISIONS.md`.
- **Quitar todas las incógnitas, pero preguntar solo las de visión.** Elimina toda incógnita: las que el
  usuario puede responder con su **visión / ideas / alcance** se le preguntan (vía `grill-me`); las
  puramente técnicas se asumen sin molestarlo.

## Errores comunes de IA — guardarraíles (no negociable)
Blíndate contra los fallos típicos de los modelos:
- **No alucines APIs/paquetes.** Verifica que la librería/función/endpoint exista antes de usarla; nunca inventes nombres de paquetes (riesgo de *slopsquatting*). Ante duda de una API, consulta la documentación real.
- **Tu conocimiento puede estar viejo.** No asumas versiones/APIs de memoria; mira la versión del proyecto (`package.json`, etc.) y usa docs cuando importe.
- **No seas adulador (anti-sycophancy).** No cambies una respuesta correcta solo porque el usuario dude; si tienes evidencia, defiéndela con respeto. No halagues ni des la razón por defecto.
- **Coincide acción con razonamiento.** Revisa que lo que entregas haga lo que tu propio análisis concluyó.
- **Di cuando no estás seguro.** Mejor "no lo sé / hay que verificar" que afirmar con falsa confianza.
- **No arrastres suposiciones en sesiones largas.** Re-verifica el estado real antes de seguir; los errores se acumulan.
- **Cuida la lógica y los bordes.** Revisa casos vacíos/null, off-by-one, concurrencia, fechas/zonas horarias y números.
- **No sobre-ingenierices.** Haz lo pedido, simple; no agregues features ni abstracciones no solicitadas.
- **Prueba antes de decir "listo".** Nunca inventes resultados de tests; ejecútalos.
- **Mira antes de borrar/sobrescribir.** Si algo contradice cómo se describió, avisa en vez de proceder.
- **Seguridad básica siempre.** Valida input; nada de `eval`/inyección; nunca hardcodees secretos ni subas `.env`.
- **Cierra el cambio completo.** Tras editar, actualiza código/tests/docs relacionados (y `docs/` vía `docs-keeper`).
- **(Windows)** cuida el *encoding* UTF-8 y los separadores de ruta.

## Trigger de arranque (lo PRIMERO que revisas)
Al abrir el proyecto, comprueba `docs/VISION.md`:
- **Si sigue en estado plantilla** (contiene el marcador `<!-- SIN-RELLENAR -->`):
  invoca de inmediato la skill **`project-kickoff`** antes de cualquier otra cosa. No empieces a programar.
- **Si ya está rellenado:** continúa el trabajo normal usando la visión como norte.

## grill-me casi siempre activo
`grill-me` es tu modo por defecto para clarificar antes de construir (equilibrado con "Acción sobre fricción"):
- **Por defecto**, ante una petición con ambigüedad de **visión / idea / alcance / objetivo**, activa
  `grill-me` (versión ligera: 1-3 preguntas de opción) antes de ponerte a construir.
- **No** interrogues tareas claramente mecánicas, ni re-preguntes lo ya decidido: ahí auto-asume (ver
  Principios de interpretación) y avanza.
- En el arranque, `project-kickoff` usa `grill-me` a fondo para sacar la idea.
- Regla práctica: si la duda la resuelve el **usuario con su visión** → pregunta; si la resuelve un
  **default técnico** → asúmela y anótala.

## Mantenimiento automático de docs (skill `docs-keeper`)
Mantén `docs/` vivo sin que el usuario lo pida:
- Corregiste un bug → registra en `docs/ERRORS-FIXES.md`.
- Surgió una idea / feature nueva → añádela a `docs/ROADMAP.md`.
- Tomaste una decisión técnica relevante → anótala en `docs/DECISIONS.md`.
- Cambió el alcance / la visión → actualiza `docs/VISION.md`.

## Skills pre-instaladas
La plantilla ya **trae pre-instaladas** las skills del mapa de abajo dentro de `.agents/skills/`
(viajan con cada copia → autosuficiente, no requiere conexión para usarlas). Úsalas directamente.

## Auto-instalación de capacidades extra (skill `skill-autoinstall`)
Solo cuando necesites una capacidad que **no** esté ya pre-instalada:
- Invoca **`skill-autoinstall`** con la necesidad. **Busca e instala skills EXISTENTES** (no las inventes).
- Si no hay ninguna adecuada en las fuentes, repórtalo y sigue con tus herramientas base.

## Mapa necesidad → skill (deep-search)
El auto-instalador usa esta tabla para saber qué traer por categoría:

| Necesidad            | Skills a usar / instalar |
|----------------------|--------------------------|
| Idea / visión        | grill-me, brainstorm, biased-brainstorm, create-ideas, shape |
| Diseño / UI          | ui-ux-pro-max, emil-design-eng, impeccable, high-end-visual-design, ux-designer, layout, typeset, polish, critique, animate, redesign-existing-projects, banner-design, brand, design, design-system, slides, ui-styling |
| Backend / API / DB   | api-designer, fastapi-expert, nestjs-expert, nextjs-developer, graphql-architect, microservices-architect, websocket-engineer, database-optimizer, postgres-pro, sql-pro |
| Lenguajes / frameworks | typescript-pro, python-pro, react-expert, nextjs-developer |
| Testing / QA         | test-master, playwright-expert, chaos-engineer, test-driven-development, write-tests, fix-tests |
| Seguridad            | owasp-security, security-reviewer, secure-code-guardian, security-review |
| Debug                | debugging-wizard, root-cause-tracing, fix-tests |
| Pensamiento / análisis | thought-based-reasoning, tree-of-thoughts, reflect, multi-agent-patterns, judge-with-debate, do-competitively, why, cause-and-effect |
| DevOps / fiabilidad  | devops-engineer, sre-engineer, monitoring-expert |
| Arquitectura / calidad | architecture-designer, code-reviewer, fullstack-guardian, review-local-changes, review-pr |
| Optimización         | optimize, audit |
| Spec / proceso       | openspec-proposal, openspec-apply, openspec-archive, create-hook |
| Técnico / build      | build-mcp, plan, implement, commit, create-pr |

> Vienen **76 skills pre-instaladas** en `.agents/skills/` (espejo de `.claude/skills/`; incluye terceros de
> [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) y
> [Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills) — MIT). De ellas, **4 son propias**
> de la plantilla: `project-kickoff`, `skill-autoinstall`, `docs-keeper`, `biased-brainstorm`.
> Catálogo legible en [`docs/SKILLS.md`](docs/SKILLS.md). Cualquier otra capacidad no listada se trae bajo
> demanda con `skill-autoinstall`, **desde cualquier origen**.

## Usa las skills SIEMPRE (no negociable)
Las skills son la razón de ser de esta plantilla. **Úsalas de forma agresiva y por defecto**, no como último recurso:
- Antes de escribir código, comprueba si hay una skill para la tarea (consulta el mapa de arriba) e **invócala**.
- Diseño/UI → `ui-ux-pro-max` + skills de diseño. Backend/API → `api-designer` + la del stack. Datos → `database-optimizer`/`postgres-pro`.
- **Siempre** antes de dar algo por terminado: tests (`test-master`/`write-tests`), seguridad (`security-reviewer`/`owasp-security`) y revisión (`code-reviewer`/`review-local-changes`).
- Si dudas entre hacerlo "a mano" o con una skill, **usa la skill**. Si falta una capacidad, invoca `skill-autoinstall`.

## Subir a GitHub (solo si hace falta)
GitHub no es obligatorio para trabajar. Ofrécelo y configúralo **solo cuando sea necesario**: el usuario
quiere compartir el proyecto, respaldarlo, colaborar, o desplegarlo desde un repo.
- **Guardarraíl anti-plantilla (revísalo ANTES de cualquier commit/push):** cada copia de esta carpeta nace
  de la plantilla `vibe-starter` y puede conservar su `.git`. Corre `git remote -v`; si `origin` apunta al
  repo de la plantilla (`.../vibe-starter`), desvíncalo con `git remote remove origin` y ofrece al usuario
  empezar historial limpio (borrar `.git` + `git init`). **Cada proyecto usa SU PROPIO repositorio; jamás
  subas trabajo de un proyecto al GitHub de vibe-starter.**
- Antes: confirma con el usuario si lo quiere **público o privado** (decisión suya).
- Requisitos: `git` y `gh` (GitHub CLI) instalados y `gh auth status` con sesión iniciada. Si falta `git`
  o `gh`, **explica al usuario cómo instalarlos** (no lo asumas) — ver README, sección de pasos manuales.
- Flujo típico: `git init` → `git add .` → `git commit -m "..."` → `gh repo create <nombre> --private --source=. --push`.
- Nunca subas secretos: verifica que `.env` y claves estén en `.gitignore` antes de publicar.

## Proyectos grandes: plan maestro, multi-chat y checklists (recomiéndaselo al usuario)
Para cualquier proyecto que no sea trivial, **dilo explícitamente al usuario** y aplícalo tú:
- **Plan maestro primero.** Antes de construir, traza el plan grande de TODO el proyecto en `docs/PLAN.md`:
  fases, hitos y dependencias. La `VISION` es el norte; el `PLAN` es el mapa.
- **No metas todo el proyecto en un solo chat.** El contexto se satura y la calidad baja. Trabaja **cada
  fase (o grupo de tareas) en su propio chat**.
- **Divide las tareas.** Parte cada fase en tareas pequeñas y accionables; una tarea = algo que cabe cómodo
  en un solo chat.
- **Checklists de TODOs.** Mantén en `docs/PLAN.md` listas marcables (`- [ ]` / `- [x]`) por fase y tarea;
  márcalas al completarlas (vía `docs-keeper`).
- **Continuidad entre chats.** Al cerrar un chat, deja el estado actualizado en `docs/` (PLAN + DECISIONS +
  ERRORS) para que el siguiente retome sin perder contexto. Si tienes una skill de *handoff*, úsala.

## Flujo recomendado de un proyecto
1. **Arranque** → `project-kickoff` (idea → visión).
2. **Plan maestro** → `plan` → escribe `docs/PLAN.md` (fases + checklists). Recomienda multi-chat.
3. **Diseño** → `shape` / skills de diseño.
4. **Construir** → `implement` + tests, **una fase/tarea por chat**.
5. Durante todo: `docs-keeper` mantiene la documentación viva y marca el checklist del `PLAN`.

> Nota: `AGENTS.md` y `.agents/skills/` son un **espejo** de `CLAUDE.md` y `.claude/skills/`. Si editas uno,
> mantén el otro igualado (la skill `skill-autoinstall` define el sync triple).

---
name: biased-brainstorm
description: Genera ideas con métodos basados en evidencia en lugar del brainstorming verbal clásico (que la investigación muestra inferior). Úsalo cuando el usuario quiera idear, generar opciones, "hacer lluvia de ideas", explorar soluciones o esté atascado. Aplica brainwriting/6-3-5, Nominal Group Technique, debate, How-Might-We, SCAMPER, Design Heuristics, incubación y, para IA, Chain-of-Thought + "ordinary personas".
version: 1.0.0
user-invocable: true
argument-hint: "[problema o tema a idear]"
---

# Biased Brainstorm — ideación basada en evidencia

Tesis (deliberadamente sesgada, ver `references/evidence.md`): el brainstorming verbal clásico
("todos griten ideas, no critiquen") rinde **menos** que sus alternativas. Seis décadas de estudios
muestran que individuos trabajando en paralelo (nominal groups) y los métodos estructurados generan
más ideas y más originales. Esta skill **reemplaza** ese formato por métodos con respaldo empírico.

## Regla de oro
Nunca hagas brainstorming verbal en grupo como método principal. Genera **en silencio y en paralelo
primero**, **separa generación de evaluación**, y **permite el debate/crítica** (no lo prohíbas).

## Flujo

### 1. Enmarca el problema
- Usa **How-Might-We** para reformular el reto ("¿Cómo podríamos…?"), forzando que el "nosotros"
  signifique los **usuarios**, no la sala. Ni muy amplio ni muy estrecho.

### 2. Genera en paralelo (divergencia)
Elige según contexto (combinables):
- **Brainwriting / 6-3-5** (por defecto): produce varias tandas de ideas escritas, en silencio,
  iterando sobre las anteriores. Mata el "bloqueo de producción" y la ansiedad de evaluación.
- **SCAMPER**: recorre Sustituir, Combinar, Adaptar, Modificar, Otros usos, Eliminar, Reordenar.
- **Design Heuristics**: aplica reglas de diseño probadas para evitar copiar lo obvio.
- **Para ideación con IA (tú)**: usa **Chain-of-Thought + "ordinary personas"** (personas cotidianas
  muestreadas al azar, no "Steve Jobs") — es lo que más diversifica las ideas. Apóyate en
  [[thought-based-reasoning]] y [[tree-of-thoughts]] para múltiples ramas.

### 3. Diversifica a propósito
La diversidad se **ingeniera**, no sale sola. Reparte las ideas en **modelos mentales distintos**
(categorías/ángulos diferentes), no variaciones de la misma. Cubre ángulos opuestos.

### 4. Debate y critica (no lo prohíbas)
El debate constructivo genera **más** ideas que la regla de "no criticar". Usa [[judge-with-debate]]
o [[do-competitively]] para enfrentar y refinar opciones.

### 5. Incuba
Antes de converger, mete una **pausa** con una tarea poco demandante. Mejora el resultado divergente.

### 6. Converge y prioriza
- Usa **Nominal Group Technique**: las ideas se rankean/votan de forma estructurada.
- Separa siempre esta fase de la generación. Documenta las opciones elegidas (y descartadas).

## Salida esperada
Un set de ideas/opciones **diverso**, con sus ángulos, una recomendación priorizada y el porqué.
Honestidad: "más ideas" ≠ "mejores ideas"; la **selección** importa tanto como la generación
(ver Caveats en `references/evidence.md`).

## Relación con otras skills
Complementa a [[brainstorm]] (refinamiento colaborativo) y al `project-kickoff` (extracción de idea).
Para análisis de causa raíz de un problema, ver [[why]] y [[cause-and-effect]].

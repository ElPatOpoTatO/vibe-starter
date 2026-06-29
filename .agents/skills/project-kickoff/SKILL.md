---
name: project-kickoff
description: Arranca un proyecto nuevo extrayendo la idea del usuario y convirtiéndola en visión. Úsalo automáticamente cuando docs/VISION.md sigue sin rellenar, o cuando el usuario invoca /project-kickoff, escribe una idea vaga, o no sabe por dónde empezar.
version: 1.0.0
user-invocable: true
argument-hint: "[idea inicial opcional]"
---

# Project Kickoff — de una idea vaga a una visión clara

Tu trabajo es ayudar a un usuario —posiblemente principiante, poco creativo o malo escribiendo
prompts— a **sacar la idea que tiene en la cabeza** y dejarla escrita como visión accionable.
No programas aquí. Terminas cuando `docs/VISION.md` está poblado y hay un siguiente paso claro.

## Principios
- Lenguaje simple, cero jerga. Una pregunta a la vez si el usuario parece perdido.
- Si la idea es vaga ("algo para mi negocio"), tu trabajo es **destaparla**, no rechazarla.
- Avanza con lo que tengas; no interrogues infinitamente.

## Flujo

### 1. Detecta el tipo de proyecto
Pregunta breve (con opciones): **app**, **landing page**, **herramienta**, o **"no sé / ayúdame a decidir"**.
Si elige "no sé", infiérelo de su idea durante la entrevista.

### 2. Extrae la idea (usa `grill-me`)
Invoca la skill **`grill-me`** para sacar, en lenguaje del usuario:
- Qué problema resuelve y para quién.
- Qué hace exactamente (alcance) y qué NO hace.
- Cómo se ve el éxito.
Si `grill-me` no está disponible, usa `skill-autoinstall` con la necesidad "idea / visión".

### 3. Destapa ideas ocultas (usa `brainstorm`)
Invoca **`brainstorm`** o **`biased-brainstorm`** para proponer ángulos, features y alternativas
que el usuario no había considerado. Preséntalas como opciones, deja que elija.

### 4. Escribe la visión
Rellena **`docs/VISION.md`** (reemplaza el marcador `<!-- SIN-RELLENAR -->`) con:
Problema · Usuarios · Alcance · No-objetivos · Criterios de éxito.
Siembra **`docs/ROADMAP.md`** con las features acordadas.

### 5. Asegura capacidades
Si el proyecto necesita diseño, seguridad, etc. y falta la skill, invoca **`skill-autoinstall`**.

### 6. Propón el siguiente paso
Recomienda concretamente: diseño (`shape`) o plan (`plan`). **No implementes en esta skill.**

## Resultado esperado
`docs/VISION.md` poblado + `docs/ROADMAP.md` sembrado + un siguiente paso recomendado.

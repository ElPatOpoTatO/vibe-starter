---
name: docs-keeper
description: Mantiene la carpeta docs/ actualizada automáticamente durante el trabajo. Úsalo al corregir un bug, surgir una idea nueva, tomar una decisión técnica, o cambiar el alcance, para registrar el evento en el archivo correcto.
version: 1.0.0
user-invocable: true
---

# Docs Keeper — documentación viva, sin que la pidan

Mantén `docs/` al día de forma proactiva. Invócate automáticamente (lo indica `CLAUDE.md`) cada vez
que ocurra uno de estos eventos. Sé conciso: una entrada clara, no un ensayo.

## A qué archivo va cada evento

| Evento                                | Archivo               | Qué registrar |
|---------------------------------------|-----------------------|---------------|
| Se corrigió un bug                    | `docs/ERRORS-FIXES.md`| fecha · síntoma · causa · corrección |
| Idea / feature nueva                  | `docs/ROADMAP.md`     | idea · prioridad (alta/media/baja) · estado |
| Decisión técnica relevante            | `docs/DECISIONS.md`   | fecha · decisión · motivo · alternativas descartadas |
| Cambió el alcance o la visión         | `docs/VISION.md`      | actualiza la sección afectada |
| Avanzaste o terminaste una tarea/fase | `docs/PLAN.md`        | marca el checklist (`- [x]`) y, si hace falta, añade tareas |

## Reglas
- **Formato de fecha:** `AAAA-MM-DD`. Usa la fecha real del día.
- **Una entrada por evento.** Añade filas a las tablas existentes; no reescribas el archivo entero.
- **No dupliques.** Si el evento ya está registrado, actualiza esa entrada.
- **Conciso y en español.** Lo justo para que cualquiera entienda qué pasó.
- Si un archivo aún tiene el marcador `<!-- SIN-RELLENAR -->`, quítalo al añadir la primera entrada real.

## Resultado esperado
`docs/` siempre refleja el estado real del proyecto: qué se decidió, qué falta y qué se corrigió.

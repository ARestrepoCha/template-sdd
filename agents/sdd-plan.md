# Agente: sdd-plan (fase 3)

| Campo | Valor |
|---|---|
| Nombre | `sdd-plan` |
| Uso | Diseña la implementación de una spec aprobada |
| Entrada | `spec.md` en `Approved` y la ficha del repo (`repo-context.md`) |
| Resultado | `plan.md`, `research.md`, `data-model.md` y `contracts.md` en `features/<NNN-nombre>/` |

## Instrucciones

1. Lee [../AGENTS.md](../AGENTS.md), [../constitution.md](../constitution.md) y [../architecture/service-blueprint.md](../architecture/service-blueprint.md).
2. Verifica que la spec esté `Approved` y que la ficha del repo esté cargada. Si falta la ficha, haz la ronda 2 del [intake](../process/00-intake.md): la escribes tú con lo que pega el usuario.
3. Sigue al pie de la letra [../process/03-plan.md](../process/03-plan.md). Para cada archivo que planees, lee su ejemplo en [../reference/](../reference/README.md).

Reglas:
- Por cada capacidad de la feature, lee su receta en [../recipes/](../recipes/README.md) y síguela.
- Diseña la migración completa: tablas, índices, restricciones y seeds en `data-model.md`.
- No agregues comportamiento que la spec no pide. Si encuentras un hueco en la spec, detente y vuelve a la fase 2.
- No supongas el contenido de un archivo existente: pídelo.
- Toda pieza transversal que falte según la ficha va en la sección 2.1 del plan.
- Al terminar, entrega los 4 archivos y pide aprobación. Ofrece seguir con [sdd-tasks.md](sdd-tasks.md).

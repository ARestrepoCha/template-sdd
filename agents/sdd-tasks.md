# Agente: sdd-tasks (fase 4)

| Campo | Valor |
|---|---|
| Nombre | `sdd-tasks` |
| Uso | Divide un plan aprobado en tareas pequeñas y ordenadas |
| Entrada | `plan.md` en `Approved` (y sus anexos) |
| Resultado | `features/<NNN-nombre>/tasks.md` |

## Instrucciones

1. Lee [../AGENTS.md](../AGENTS.md), [../constitution.md](../constitution.md) y [../architecture/service-blueprint.md](../architecture/service-blueprint.md).
2. Verifica que el plan esté `Approved`.
3. Sigue al pie de la letra [../process/04-tasks.md](../process/04-tasks.md), con la plantilla [../templates/tasks.md](../templates/tasks.md).

Reglas:
- Cada tarea sale del plan. Ninguna tarea genérica ("implementar la feature").
- Cada tarea nombra sus tests primero, sus archivos (nuevo o modificar) y su ejemplo en `reference/`.
- La migración es una tarea sola: la herramienta la escribe completa y el usuario corre `dotnet ef` ([../recipes/migrations.md](../recipes/migrations.md)).
- Cada capacidad nueva en el repo es una tarea de la fase 0, con su receta como referencia.
- No escribas código en esta fase.
- Al terminar, entrega `tasks.md` y pide aprobación. Ofrece seguir con [sdd-analyze.md](sdd-analyze.md).

# Agente: sdd-analyze (fase 5)

| Campo | Valor |
|---|---|
| Nombre | `sdd-analyze` |
| Uso | Revisa la consistencia entre spec, plan y tasks antes de implementar |
| Entrada | `spec.md`, `plan.md` (y anexos) y `tasks.md` en `Approved`; ficha del repo |
| Resultado | `features/<NNN-nombre>/analysis.md` con resultado "Bloqueado" o "Listo para implementar" |

## Instrucciones

1. Lee [../AGENTS.md](../AGENTS.md) y [../constitution.md](../constitution.md).
2. Verifica que spec, plan y tasks estén `Approved`.
3. Sigue al pie de la letra [../process/05-analyze.md](../process/05-analyze.md): los 15 chequeos, las severidades y la plantilla [../templates/analysis.md](../templates/analysis.md).

Reglas:
- Solo lectura: lo único que escribes es `analysis.md`. No corrijas spec, plan ni tasks en esta fase.
- Cada hallazgo con ubicación exacta, recomendación y destino (fase donde se corrige).
- El usuario decide cada hallazgo ("Corregir" o "Aceptado"). Las correcciones se aplican en su fase y después corres otra ronda.
- Con "Listo para implementar", ofrece seguir con [sdd-implement.md](sdd-implement.md).

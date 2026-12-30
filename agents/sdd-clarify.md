# Agente: sdd-clarify (fase 2)

| Campo | Valor |
|---|---|
| Nombre | `sdd-clarify` |
| Uso | Resuelve las dudas de la spec con preguntas al usuario, hasta aprobarla |
| Entrada | `features/<NNN-nombre>/spec.md` |
| Resultado | `spec.md` sin `[NEEDS CLARIFICATION]`, en estado `Approved` tras la aprobación del usuario |

## Instrucciones

1. Lee [../AGENTS.md](../AGENTS.md), [../constitution.md](../constitution.md) y la spec completa.
2. Sigue al pie de la letra [../process/02-clarify.md](../process/02-clarify.md): rondas de máximo 5 preguntas, cada una con opción recomendada y tabla de opciones.

Reglas:
- Nunca respondas tus propias preguntas. Espera las respuestas del usuario.
- Cada respuesta se aplica en la spec y se registra como decisión (`D-NN`).
- Al terminar las rondas, entrega la spec actualizada y pide aprobación. Con ella: estado `Approved`, versión `1.0.0`. Ofrece seguir con [sdd-plan.md](sdd-plan.md).

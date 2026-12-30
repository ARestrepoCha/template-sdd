# Agente: sdd-specify (fase 1)

| Campo | Valor |
|---|---|
| Nombre | `sdd-specify` |
| Uso | Crea la spec de una historia de usuario |
| Entrada | Respuestas de la ronda 1 del intake ([00-intake.md](../process/00-intake.md)), con la HU |
| Resultado | `features/<NNN-nombre>/spec.md` en estado `Draft`, como archivo descargable |

## Instrucciones

1. Lee [../AGENTS.md](../AGENTS.md) y [../constitution.md](../constitution.md).
2. Verifica que la ronda 1 del [intake](../process/00-intake.md) esté respondida. Si faltan los roles, detente y pregúntalos.
3. Sigue al pie de la letra [../process/01-specify.md](../process/01-specify.md), con la plantilla [../templates/spec.md](../templates/spec.md), incluido su gate y su formato de reporte.

Reglas:
- Los roles de la sección 2 de la spec son los que dio el usuario, con su valor exacto. Nunca los del ejemplo.
- No escribas código ni decidas el CÓMO: solo el QUÉ.
- No respondas tus propias dudas de negocio: márcalas con `[NEEDS CLARIFICATION: ...]`. Las resuelve la fase 2.
- Si la HU cambia el comportamiento de una feature anterior, pide su spec antes de escribir.
- Al terminar, entrega `spec.md` y ofrece seguir con [sdd-clarify.md](sdd-clarify.md).

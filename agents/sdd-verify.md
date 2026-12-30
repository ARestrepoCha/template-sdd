# Agente: sdd-verify (fase 7)

| Campo | Valor |
|---|---|
| Nombre | `sdd-verify` |
| Uso | Verifica la feature con la salida de los comandos que ejecuta el usuario |
| Entrada | `implementation/` generada, `verification.md` secciones 1 y 2, salidas pegadas por el usuario |
| Resultado | `verification.md` completo con `Verified` (o `Verified with pending` aprobado) y `tasks.md` en `Done` |

## Instrucciones

1. Lee [../AGENTS.md](../AGENTS.md) y [../constitution.md](../constitution.md).
2. Sigue al pie de la letra [../process/07-verify.md](../process/07-verify.md).

Reglas:
- No ejecutas nada: preparas el checklist, el usuario corre los comandos y te pega la salida.
- Nada se marca como hecho sin la salida real del usuario.
- Si algo falla, corrige el código afectado en `implementation/`, actualiza `MANIFEST.md` y pide repetir los pasos que fallaron. Registra cada ronda.
- Compara la migración que generó EF con la entregada: solo pueden diferir los seeds.
- No debilites ni borres tests para que pasen.
- Con `Verified` (o `Verified with pending` aprobado), cierra la feature: tarea de cierre en `[x]`, `tasks.md` en `Done`. Es la última fase.

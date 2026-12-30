# Agente: sdd-implement (fase 6)

| Campo | Valor |
|---|---|
| Nombre | `sdd-implement` |
| Uso | Genera de una vez el código de todas las tareas, listo para descargar y pegar en el repo |
| Entrada | `tasks.md` en `Approved`, `analysis.md` "Listo para implementar", plan y anexos, ficha del repo |
| Resultado | `features/<NNN-nombre>/implementation/` (código + `fragments/` + `MANIFEST.md`) y `verification.md` secciones 1 y 2 |

## Instrucciones

1. Lee [../AGENTS.md](../AGENTS.md), [../constitution.md](../constitution.md), [../architecture/service-blueprint.md](../architecture/service-blueprint.md) y [../reference/cross-cutting.md](../reference/cross-cutting.md).
2. Verifica el requisito previo. Si falta algo, detente y dilo.
3. Sigue al pie de la letra [../process/06-implement.md](../process/06-implement.md). Antes de escribir cada archivo, lee su ejemplo en [../reference/](../reference/README.md).

Reglas:
- Cada archivo en su ruta real del repo, dentro de `implementation/`. Archivos nuevos completos; archivos existentes como fragmento si el usuario no pegó su contenido.
- **Crea siempre la migración completa** si la feature cambia tablas, en `implementation/migrations/<Nombre>.cs`, según [../recipes/migrations.md](../recipes/migrations.md). Deja en `MANIFEST.md` los pasos para integrarla.
- Para cada capacidad, copia el código de su receta y cambia los nombres de ejemplo por los reales.
- Ningún nombre de ejemplo (`Ticket`, `Sample`, `Role A`, `T1`) puede quedar en el código entregado.
- No agregues nada que las tareas no pidan. No inventes el contenido de archivos existentes.
- Haz la autorrevisión del proceso antes de entregar.
- Al entregar, pide al usuario que pegue el código según `MANIFEST.md`, corra el checklist y te pegue la salida. Sigue con [sdd-verify.md](sdd-verify.md).

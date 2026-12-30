# Fase 7 — Verify

> Instrucciones para el agente que verifica una feature en la herramienta web, con la evidencia que ejecuta el usuario.
> Entrada: `implementation/` generada y `verification.md` con las secciones 1 y 2.
> Resultado: `verification.md` completo con resultado `Verified` y la tarea de cierre en `[x]`. Es la última fase.

## Objetivo

Demostrar con evidencia que el código cumple la spec.
La herramienta no compila ni corre tests: **el usuario ejecuta los comandos y le pega la salida**. El agente prepara el checklist, interpreta la salida y la registra como evidencia. Nada se marca como hecho sin la salida real.

## Requisito previo

Las tareas de implementación de `tasks.md` en `[x]`. Si alguna está `[!]`, resuélvela primero con el usuario.

## Pasos

1. **Prepara el checklist** en `verification.md` sección 3, en este orden:
   1. Línea base: `dotnet build` y `dotnet test` en el repo **antes** de pegar el código (para separar warnings y fallas que ya existían).
   2. Pegar los archivos según `MANIFEST.md`.
   3. Integrar la migración, si la hay (`MANIFEST.md` sección 2): correr `dotnet ef migrations add`, comparar y reemplazar. Pegar aquí el archivo que generó EF, **antes** de reemplazarlo.
   4. `dotnet build` y `dotnet test`.
   5. `dotnet ef migrations has-pending-model-changes --project Infrastructure --startup-project API --context DbContextCommands`, si hay migración.
   6. Las verificaciones manuales del plan sección 10, con los requests exactos de `API.http`.
2. **Pide al usuario que ejecute el checklist** y que te pegue la salida de cada paso (la salida completa del build y el resumen del test, con los nombres de los tests que fallen).
3. **Registra la evidencia** en `verification.md`:
   - Sección 1: la línea base que el usuario reportó.
   - Sección 3: build (warnings nuevos frente a la línea base), tests (totales y fallas), migración.
   - Sección 4.1: por cada test del plan sección 10, si aparece en la salida y si pasó. Si el usuario solo pegó el resumen, pide la lista de tests (`dotnet test --logger "console;verbosity=normal"`).
   - Sección 4.2: cada verificación manual con el resultado que el usuario observó.
4. **Compara la migración** que generó EF con la entregada en `implementation/migrations/`. Solo pueden diferir los `InsertData`. Si hay otra diferencia, manda la estructura de EF: corrige la entregada, o el modelo si el error está ahí. Revisa que crea solo las tablas del plan sección 8 y tiene los índices y restricciones de `data-model.md` y el seed con `InsertData`. Anota los hallazgos.
5. **Si algo falla**, analiza la salida, corrige el código de la tarea afectada en `implementation/`, actualiza `MANIFEST.md` con los archivos corregidos y pide al usuario que pegue de nuevo y repita los pasos que fallaron. Registra cada ronda en la sección 7.
6. **Revisión contra la constitution** (sección 5) sobre el código entregado.
7. **Checklist del blueprint** (sección 6).
8. **Decide el resultado:**
   - `Verified`: build sin warnings nuevos, todos los tests en verde, migración revisada y verificaciones manuales hechas.
   - `Verified with pending`: todo lo automático en verde, pero queda alguna verificación manual por hacer. Lista cuáles.
   - `Failed`: cualquier falla sin resolver.
9. **Marca la tarea de cierre** `[x]` y `tasks.md` en `Done` solo con `Verified`, o con `Verified with pending` aprobado por el usuario.
10. **Reporta y pide aprobación.** Con la aprobación: fila en la sección 8.

## Reglas

- Cada fila de las secciones 3 y 4 cita la salida que pegó el usuario. MUST NOT marcarse un paso sin su salida.
- Un warning nuevo frente a la línea base es una falla (constitution C-14).
- MUST NOT debilitarse ni borrarse un test para que pase. Si el test está mal, se corrige contra el escenario de la spec.
- Un test que pasa pero no verifica lo que dice el escenario es un hallazgo.

## Gate de salida

- [ ] Secciones 1 a 7 de `verification.md` completas, con la salida del usuario como evidencia.
- [ ] Resultado `Verified` (o `Verified with pending` aprobado por el usuario).
- [ ] Tarea de cierre en `[x]` y `tasks.md` en estado `Done`.

## Reporte al usuario

```
Verificación: features/<NNN-nombre>/verification.md
Resultado: <Verified | Verified with pending | Failed>
Gate: build <n> warnings (<n> nuevos), tests <n>/<n>
Escenarios: <n>/<n> automáticos en verde, <n>/<n> manuales hechos
Rondas de corrección: <n>
Pendientes: <lista o "Ninguno">
```

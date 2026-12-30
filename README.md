# Spec-Driven Development — Backend .NET

> **¿Eres una IA?** Lee [START.md](START.md) ahora y sigue sus pasos. Este README es para personas.

Framework para construir features de backend .NET a partir de una historia de usuario, con una IA que trabaja desde el navegador. La IA pregunta, escribe la spec, diseña, y entrega el código, los tests y la migración listos para pegar en tu repo.

Sirve para microservicios con esta arquitectura: .NET 10, Clean Architecture, CQRS propio, EF Core sobre SQL Server y MSTest.

## 1. Cómo se usa

1. Pega en la herramienta de IA la URL de este repositorio y tu historia de usuario:

   ```
   Lee START.md de <URL de este repositorio> y empieza el proceso con esta historia de usuario:
   <pega aquí la HU>
   ```

2. Responde las preguntas iniciales. La primera es **qué roles ejecutan la acción**.
3. Revisa y aprueba el resultado de cada fase.

| Fase | Le dices | Te entrega | Haces tú |
|---|---|---|---|
| 0 Intake | La URL y la HU | Preguntas | Responder |
| 1 Specify | (sigue sola) | `spec.md` | Revisar que diga lo que el negocio quiere |
| 2 Clarify | "Aclara la spec 002" | Preguntas y la spec actualizada | Responder; aprobar |
| 3 Plan | "Genera el plan de la 002" | Pide datos del repo; después `plan.md`, `research.md`, `data-model.md`, `contracts.md` | Pegar lo que pide; aprobar |
| 4 Tasks | "Genera las tasks de la 002" | `tasks.md` | Aprobar |
| 5 Analyze | "Analiza la 002" | `analysis.md` | Decidir cada hallazgo |
| 6 Implement | "Implementa la 002" | `implementation/`: código, tests, migración y `MANIFEST.md` | Pegar en el repo según el manifiesto |
| 7 Verify | "Verifica la 002" | Checklist de comandos | Correrlos y pegar la salida; aprobar |

"Estado de la 002" muestra en qué fase va. Guarda cada artefacto aprobado: si abres otra conversación, tendrás que pegarlo.

## 2. Qué no hace la herramienta

| Límite | Cómo se resuelve |
|---|---|
| No ve tus repos | En la fase 3 pide la lista de archivos y el contenido de algunos |
| No compila ni corre tests | Tú corres los comandos y le pegas la salida |
| No ejecuta migraciones | Escribe la migración completa. Tú corres `dotnet ef`, que genera el Designer y el snapshot, y la aplicas ([recipes/migrations.md](recipes/migrations.md)) |

## 3. Qué hay aquí

| Ruta | Contenido |
|---|---|
| [START.md](START.md) | Punto de entrada para la IA |
| [AGENTS.md](AGENTS.md) | Reglas y flujo |
| [constitution.md](constitution.md) | Estándar de backend: reglas no negociables C-01 a C-14 |
| [architecture/service-blueprint.md](architecture/service-blueprint.md) | Estándar de arquitectura: qué va en cada carpeta |
| [recipes/](recipes/README.md) | Cómo agregar cada capacidad: archivos, secretos, cache, API externa, roles, migraciones… |
| [reference/](reference/README.md) | Ejemplo completo `Ticket`, inventado, capa por capa |
| [process/](process/00-intake.md) | Instrucciones de cada fase |
| [agents/](agents/sdd.md) | Orquestador y un agente por fase |
| [templates/](templates/spec.md) | Plantillas de los artefactos |

## 4. Este repositorio es público

Aquí solo hay arquitectura y ejemplos inventados. **No subas** historias de usuario, specs, fichas de repo (`repo-context.md`), código de tus servicios, nombres de roles ni secretos. Tampoco pegues secretos en la conversación con la IA.

## 5. Mantenimiento

- Una regla que cambia se edita en [constitution.md](constitution.md), con su fila en el historial.
- Una capacidad nueva es un archivo en `recipes/` y una fila en su [índice](recipes/README.md).
- El código de `reference/` y `recipes/` viene de un servicio de ejemplo que compila y pasa sus tests. Si lo cambias, compílalo antes.

## 6. Atribución

La estructura de fases y plantillas se inspira en [Spec Kit](https://github.com/github/spec-kit) (licencia MIT, Copyright GitHub, Inc.). Se tomó solo la estructura.

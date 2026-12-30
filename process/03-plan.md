# Fase 3 — Plan

> Instrucciones para el agente (cualquier IA) que diseña la implementación de una spec aprobada.
> Entrada: `features/<NNN-nombre>/spec.md` en estado `Approved`.
> Resultado: `plan.md`, `research.md`, `data-model.md` y `contracts.md` en la misma carpeta, con el plan en estado `Approved`.

## Objetivo

Decidir CÓMO se implementa la spec en el repo destino, aplicando la constitution y el blueprint.
El plan no agrega comportamiento: todo lo que hace el sistema ya está en la spec.

## Requisito previo

La spec MUST estar en estado `Approved`. Si está en `Draft` o `Clarified`, detente y vuelve a [02-clarify.md](02-clarify.md).

## Entrada

| Entrada | Dónde |
|---|---|
| Spec aprobada | `features/<NNN-nombre>/spec.md` |
| Constitution | [../constitution.md](../constitution.md) |
| Blueprint | [../architecture/service-blueprint.md](../architecture/service-blueprint.md) |
| Ficha del repo destino | `repo-context.md`, escrita en la ronda 2 del [intake](00-intake.md). **Obligatoria** |
| Recetas | [../recipes/](../recipes/README.md): una por capacidad de la feature |
| Código de referencia | [../reference/](../reference/README.md) (ejemplo `Ticket`) |
| Archivos existentes que la feature modifica | Contenido pegado por el usuario cuando lo pidas |
| Specs de features anteriores | Cargadas por el usuario, si la feature cambia algo que ya existe |

## Pasos

1. **Lee la entrada completa.** Lee la spec entera, la constitution y el blueprint. Lee en [../reference/](../reference/README.md) el ejemplo de cada archivo que vas a planear.
2. **Revisa el repo destino:**
   - Confirma el repo propuesto en la spec. Si no es el correcto, corrígelo en el plan y explica por qué.
   - Lee la ficha del repo. Si no existe, haz la ronda 2 del [intake](00-intake.md) y pide al usuario que la confirme. Lista las piezas transversales que faltan y que la feature necesita: se portan con el código de [../reference/cross-cutting.md](../reference/cross-cutting.md) o de su receta.
   - Por cada capacidad de la feature, busca su receta. Si el repo no la tiene, va en la sección 2.1 del plan, con sus archivos en la sección 4 y sus tareas en la fase 0.
   - Comprueba si el repo exige `X-Device-Timestamp`. Si no, adoptarlo es obligatorio (constitution C-07) y afecta a todas sus escrituras: ponlo en la sección 11 (Riesgos) y pide la aprobación explícita del usuario.
   - Si la feature modifica un archivo existente que la ficha no describe, pide al usuario su contenido. MUST NOT suponerse lo que contiene.
3. **Copia las plantillas** a la carpeta de la feature: [plan.md](../templates/plan.md), [research.md](../templates/research.md), [data-model.md](../templates/data-model.md) y [contracts.md](../templates/contracts.md).
4. **Investiga lo que no resuelven la constitution ni el blueprint.** Escribe `research.md`:
   - Una decisión técnica por pregunta abierta (`TD-01`, `TD-02`…), con alternativas descartadas.
   - Cada paquete nuevo con su licencia verificada en la fuente (constitution C-12).
   - Documentación oficial consultada, con URL.
   - Si nada es nuevo, una línea: "Sin decisiones técnicas nuevas".
5. **Diseña los datos.** Escribe `data-model.md` a partir de la sección 7 de la spec:
   - Tipos C# y SQL, nulos y longitudes con las constantes del dominio.
   - Índices: uno único filtrado por cada regla de unicidad. Uno por cada consulta frecuente de la spec.
   - Restricciones `CHECK` para reglas que la base puede proteger.
   - Navegaciones prohibidas: las que arrastrarían tablas de otra HU.
   - Seeds con Ids fijos.
   - Todo lo que la migración necesita: la fase 6 la escribe completa solo con este documento ([../recipes/migrations.md](../recipes/migrations.md) sección 4).
6. **Diseña el contrato HTTP.** Escribe `contracts.md`:
   - Un bloque por endpoint, con ruta según constitution C-09.
   - Ejemplos JSON con los datos de los escenarios de la spec.
   - Cada campo con su regla y requisito.
   - Cada código de error de la spec con su HTTP, según el mapa de constitution C-05.
7. **Escribe el plan:**
   - Sección 3: evalúa cada principio. Una desviación MUST justificarse en la sección 12.
   - Sección 4: un archivo por fila, con el número del blueprint.
   - Sección 5: diseño por capa. Pasos del handler en orden.
   - Secciones 6 a 9: errores, configuración, migración y pendientes en el código.
   - Sección 10: una fila por escenario de la spec. Ningún escenario sin fila. Cada verificación manual apunta a algo que existe o que una tarea crea.
   - Sección 10.1: una fila por NFR, con mecanismo y verificación.
   - Sección 11: riesgos con mitigación.
8. **Ejecuta el gate del plan** (sección 13). Corrige hasta que todos los ítems pasen.
9. **Reporta y pide aprobación.** Con la aprobación: estado `Approved`, versión `1.0.0`, fila en la sección 14.

## Dónde vive cada regla

Usa esta tabla para decidir la capa de cada regla de la spec. Es la base de la sección 10 del plan.

| Tipo de regla | Capa | Ejemplo |
|---|---|---|
| Forma de la entrada: obligatorio, longitud, rango, formato | Validador | Título de máximo 150 caracteres |
| Regla que depende de la hora actual o de un parámetro | Validador (con `TimeProvider` y options) | Fecha límite de máximo 30 días adelante |
| Regla que necesita consultar la base | Handler | La categoría existe y está activa |
| Invariante del agregado: lo que nunca puede ser falso | Dominio (y también el validador si da un código al front) | Máximo 5 notas |
| Permiso por rol | Política de autorización (y segunda barrera en el handler) | Solo `Role A` y `Role B` |
| Pertenencia del recurso al usuario | Read service o repositorio (filtro por usuario) | Detalle de un ticket propio |
| Unicidad bajo concurrencia | Índice único + manejo de `ConflictException` en el handler | Reintento simultáneo |
| Regla que compara varias filas bajo concurrencia | Bloqueo por recurso ([receta](../recipes/resource-lock.md)) + handler | Dos registros que se cruzan en el tiempo |
| Consistencia que la base puede proteger | Restricción `CHECK` | Un valor dentro de su rango |

## Reglas

- MUST NOT agregarse comportamiento que la spec no pide. Si falta algo en la spec, vuelve a Clarify.
- MUST NOT cambiarse un código de error, un mensaje o un nombre de catálogo de la spec.
- Cada decisión técnica que no sale de la constitution ni del blueprint va a `research.md`.
- Nombres en inglés para código, tablas y columnas (constitution C-10).
- Si el plan revela un hueco en la spec, detente y aplica "Cambios después de aprobar" de [02-clarify.md](02-clarify.md).

## Gate de salida

- [ ] Gate del plan (sección 13 de `plan.md`) completo.
- [ ] `research.md`, `data-model.md` y `contracts.md` creados.
- [ ] Aprobación del usuario registrada: estado `Approved`, versión `1.0.0`.

Sin aprobación no se pasa a la fase 4 (Tasks).

## Reporte al usuario

```
Plan creado: features/<NNN-nombre>/plan.md (<estado>, <versión>)
Repo destino: <Repo>
Recetas usadas: <lista o "Ninguna">
Piezas transversales a portar: <lista o "Ninguna">
Archivos: <n> nuevos, <n> modificados
Constitution check: <n> Cumple, <n> No aplica, <n> Desviaciones
Escenarios trazados: <n>/<n> (<n> con test, <n> manuales)
Decisiones técnicas nuevas: <n> | Dependencias nuevas: <n>
Riesgos: <n>
Siguiente paso: aprobación del usuario, luego process/04-tasks.md
```

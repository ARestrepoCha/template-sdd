# Fase 6 — Implement

> Instrucciones para el agente que genera el código de una feature en la herramienta web.
> Entrada: `features/<NNN-nombre>/tasks.md` en estado `Approved` y `analysis.md` con resultado "Listo para implementar".
> Resultado: carpeta `features/<NNN-nombre>/implementation/` con el código de **todas** las tareas, `MANIFEST.md` y `verification.md` (secciones 1 y 2).

## Objetivo

Generar de una vez el código de todas las tareas, listo para que el usuario lo descargue y lo pegue en su repo.
La herramienta no ve el repo, no compila y no corre tests: el código se escribe siguiendo al pie de la letra la referencia y la ficha del repo, y lo verifica el usuario en la fase 7.

## Requisito previo

- `tasks.md` en estado `Approved`.
- `analysis.md` con resultado "Listo para implementar" para las versiones actuales de spec, plan y tasks.
- Ficha del repo (`repo-context.md`) cargada.

Si falta alguno, detente y di qué falta.

## Entrada

| Entrada | Dónde |
|---|---|
| Tareas | `features/<NNN-nombre>/tasks.md` |
| Plan y anexos | `plan.md`, `data-model.md`, `contracts.md`, `research.md` |
| Spec | `spec.md` (textos exactos de mensajes, datos de los escenarios para los tests) |
| Constitution y blueprint | [../constitution.md](../constitution.md), [../architecture/service-blueprint.md](../architecture/service-blueprint.md) |
| Código de referencia | [../reference/](../reference/README.md): el ejemplo de cada archivo que vas a escribir |
| Piezas transversales | [../reference/cross-cutting.md](../reference/cross-cutting.md) y la ficha del repo |
| Recetas | [../recipes/](../recipes/README.md): la de cada capacidad y siempre [migrations.md](../recipes/migrations.md) si hay tablas |
| Archivos existentes a modificar | Contenido pegado por el usuario, si lo dio. Si no, se entrega un fragmento |

## Pasos

1. **Lee todo antes de escribir.** Las tareas completas, el plan, la ficha del repo y, por cada archivo, su ejemplo en `reference/`.
2. **Copia la plantilla** [verification.md](../templates/verification.md) a la carpeta de la feature.
3. **Genera el código de cada tarea, en el orden de `tasks.md`:**
   1. Escribe primero los tests de "Tests primero", con los datos de los escenarios de la spec.
   2. Declara en `verification.md` sección 2 la falla esperada: qué tests fallarían sin la implementación y por qué.
   3. Escribe la implementación mínima que hace pasar esos tests, siguiendo los pasos de la tarea.
   4. Revisa "Hecho cuando" ítem por ítem contra el código generado.
   5. Marca la tarea `[x]` en `tasks.md` sección 2 y agrega su fila al registro de `verification.md`.
4. **Ubica cada archivo en su ruta real del repo** dentro de `implementation/`, con la misma estructura de carpetas (ver "Estructura de la entrega").
5. **Archivos nuevos: completos.** Con sus `using`, namespace, comentarios y estilo de la referencia.
6. **Archivos existentes: fragmento.** Si el usuario no pegó el contenido actual, entrega solo lo que se agrega, en un archivo `.fragment.md` con la ruta destino y el punto exacto de inserción (método, clase o después de qué línea).
7. **Crea la migración completa** si la feature cambia tablas: `Up`, `Down`, índices, FK, restricciones y `InsertData`, escrita desde `data-model.md` con [../recipes/migrations.md](../recipes/migrations.md) sección 4. Va en `implementation/migrations/<Nombre>.cs`, fuera de `Infrastructure/`. MUST NOT escribirse el `.Designer.cs` ni el snapshot: los genera `dotnet ef`.
8. **Escribe `MANIFEST.md`** (formato abajo).
9. **Autorrevisión** antes de entregar, por cada archivo: compila contra las firmas de `reference/cross-cutting.md`, cumple C-01 a C-14, sin textos en español en el código, constantes nuevas en mayúsculas, sin nombres de ejemplo (`Ticket`, `Sample`, `Role A`), sin secretos, `ConfigureAwait( false )`, `CancellationToken`, nombres de tests `Metodo_Escenario_ResultadoEsperado`. Corrige lo que encuentres.
10. **Entrega** la carpeta y sigue con [07-verify.md](07-verify.md): el usuario pega el código, compila, corre los tests y te pega la salida.

## Estructura de la entrega

```
features/<NNN-nombre>/
  implementation/
    MANIFEST.md
    Domain/<Feature>/...                        archivos nuevos, completos
    Application/Features/<Feature>/...
    Infrastructure/Persistence/...
    API/Controllers/v1/...
    UnitTests/...
    migrations/
      <Nombre>.cs                               migración completa; se integra con MANIFEST.md sección 2
    fragments/
      Infrastructure/DependencyInjection.cs.fragment.md     cambios a archivos existentes
      Infrastructure/Persistence/Contexts/AppDbContext.cs.fragment.md
      Application/Resources/ApplicationMessages.resx.fragment.md
      ...
  verification.md
```

## Formato de `MANIFEST.md`

```markdown
# Manifest: <NNN> <Nombre>

Repo destino: `<Repo>`. Copia los archivos en este orden; después corre el checklist de verification.md.

## 1. Archivos

| # | Tarea | Ruta en el repo | Acción | Archivo en la entrega |
|---|---|---|---|---|
| 1 | T001 | `Domain/Tickets/Ticket.cs` | Nuevo | `implementation/Domain/Tickets/Ticket.cs` |
| 2 | T005 | `Infrastructure/DependencyInjection.cs` | Modificar | `implementation/fragments/Infrastructure/DependencyInjection.cs.fragment.md` |

## 2. Migración

1. Copia todo el código menos `implementation/migrations/` y corre `dotnet build`.
2. `dotnet ef migrations add <Nombre> --project Infrastructure --startup-project API --context DbContextCommands --output-dir Persistence/Migrations`
3. Compara el `<fecha>_<Nombre>.cs` generado con `implementation/migrations/<Nombre>.cs`. Solo deben diferir los `InsertData`.
4. Si es así, reemplaza el contenido del generado por el entregado. No toques el `.Designer.cs` ni el snapshot. Si hay otra diferencia, no reemplaces: pégame los dos archivos.
5. Tablas que crea: <lista>. Tablas que MUST NOT aparecer: <lista>.
6. Aplica con `dotnet ef database update --project Infrastructure --startup-project API --context DbContextCommands`.

## 3. Configuración y secretos

| Llave | Secreto | Quién la define |
|---|---|---|
| `<Seccion:Llave>` | <Sí/No> | <usuario, por ambiente> |

## 4. Pendientes en el código

| Tag | Archivo |
|---|---|
| `TODO(<tema>)` | `<ruta>` |
```

## Reglas

- MUST generarse solo los archivos que nombran las tareas. Un archivo extra necesario es un hueco del plan: detente y repórtalo.
- MUST NOT agregarse comportamiento, refactors ni "mejoras" que las tareas no piden.
- MUST NOT inventarse el contenido de un archivo existente. Sin contenido pegado, se entrega un fragmento.
- MUST NOT agregarse paquetes NuGet (constitution C-12) salvo que el plan los liste con licencia verificada.
- MUST NOT cambiarse la spec ni el plan para que coincidan con el código.
- Los textos para el usuario se copian exactos de la spec al `.resx`.
- Código, comentarios y nombres de tests en inglés (constitution C-10, C-11).
- Si una tarea no puede cumplirse, márcala `[!]`, escribe el motivo en `verification.md` sección 7 y sigue con las que no dependen de ella. Repórtalo al entregar.

## Gate de salida

- [ ] Todas las tareas de implementación en `[x]` (o `[!]` con motivo).
- [ ] Cada archivo de las tareas está en `implementation/` o en `fragments/`, y en `MANIFEST.md`.
- [ ] Si hay tablas nuevas o cambiadas, la migración completa está en `implementation/migrations/`.
- [ ] Autorrevisión hecha.
- [ ] `verification.md` secciones 1 y 2 completas.

## Reporte al usuario

```
Implementación generada: features/<NNN-nombre>/implementation/
Tareas: <n> hechas, <n> bloqueadas (<Ids>)
Archivos: <n> nuevos, <n> fragmentos para archivos existentes
Migración: <Nombre> creada completa (cómo integrarla: MANIFEST.md sección 2) | No aplica
Llaves de configuración que debes definir: <lista o "Ninguna">
Siguiente paso: copia los archivos según MANIFEST.md y corre el checklist de verification.md sección 3; pégame la salida (process/07-verify.md)
```

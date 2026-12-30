# Fase 0 — Intake

> Las primeras preguntas de toda feature. Van antes de escribir la spec.
> Resultado: respuestas de la ronda 1 (alimentan `spec.md`) y ficha del repo (`repo-context.md`), escrita por el agente.

## Objetivo

Obtener del usuario lo que este framework no puede saber: quién usa la feature, qué necesita y cómo está el repo destino.

## Reglas

- La ronda 1 va siempre primero. **La primera pregunta es la de los roles.**
- No se repite lo que el usuario ya dijo. Si la HU responde una pregunta, se muestra la respuesta entendida y se pide confirmar.
- "No sé" es una respuesta válida: se anota como `[NEEDS CLARIFICATION]` y se resuelve en la fase 2.
- MUST NOT suponerse un rol. MUST NOT usarse `Role A` ni `Role B`, que son marcadores del ejemplo.
- MUST NOT pedirse secretos. Si hace falta uno, se pide el **nombre** de la llave de configuración.

## Ronda 1 — La feature (antes de la spec)

Haz estas preguntas en un solo mensaje, con estas palabras o más simples:

1. **¿Qué roles ejecutan esta acción?** Dame el valor exacto con que llega cada rol en el claim `role` del token (mayúsculas, tildes y espacios). Si son varios, qué puede hacer cada uno.
2. **¿Qué pasa con los demás roles y sobre qué datos actúa cada rol permitido?** Solo sus registros, los de su equipo o todos.
3. **¿Cuál es la historia de usuario?** Pégala completa, con sus criterios de aceptación.
4. **¿Es algo nuevo o cambia algo que ya existe?** Si cambia algo, qué, y pega su spec si la tienes.
5. **¿Necesita algo de esta lista?** Marca lo que aplique:
   - Subir, ver o borrar archivos
   - Llamar una API externa u otro microservicio
   - Listas con paginación o búsqueda
   - Cache
   - Ubicación en un mapa
   - Evitar choques entre solicitudes simultáneas
   - Catálogos o tablas nuevas
   - Otra cosa: mensajería, notificaciones, tareas programadas…

Con las respuestas, sigue la fase 1 ([01-specify.md](01-specify.md)).

### Qué se hace con cada respuesta

| Respuesta | Va a |
|---|---|
| Roles y alcance de datos | Spec sección 2. En el plan: `AppRoles` y una política ([receta](../recipes/auth-and-roles.md)) |
| HU y criterios | Spec sección 1, sin reescribir |
| Cambia algo existente | Spec sección 3.3. En el plan se piden los archivos actuales |
| Capacidades | Spec sección 10.1. En el plan, la receta de cada una ([índice](../recipes/README.md)). Cada receta puede traer preguntas para Clarify |

## Ronda 2 — El repo destino (antes del plan)

Se hace al aprobar la spec, o antes si el usuario quiere adelantarla. Si ya existe un `repo-context.md` de ese repo, se pide y se pregunta solo qué cambió.

Pide **tres cosas**:

1. **La lista de archivos del repo**, con este comando en su raíz:

   ```bash
   git ls-files "*.cs" "*.csproj" "*.resx" "*.props" "*.targets" "*.sln" "*.slnx"
   ```

2. **El contenido de estos archivos**, los que existan:
   - `Infrastructure/DependencyInjection.cs`
   - `Infrastructure/Persistence/SqlServerSetup.cs`
   - La clase base del modelo, en `Infrastructure/Persistence/Contexts/`
   - `Domain/Common/AuditableBaseEntity.cs`
   - `Application/Abstractions/Authentication/AppRoles.cs` y `API/Authorization/AuthorizationPolicies.cs`

   Antes de pegar, el usuario revisa que no tengan secretos. **No se pide `appsettings.json`**: puede tenerlos. Si hace falta, se piden solo los nombres de las secciones.
3. **Las tablas que ya existen** en ese servicio, si no se ven en la lista de archivos.

Con eso, el agente llena la ficha ([../templates/repo-context.md](../templates/repo-context.md)) y la entrega para que el usuario la confirme. El usuario la guarda y la reutiliza en la siguiente HU del mismo repo.

El agente deduce de los archivos:

| Dato | De dónde |
|---|---|
| Solución, proyectos | Lista de archivos |
| Qué piezas comunes existen y cuáles faltan | Lista de archivos, contra la tabla 1 de la ficha |
| Nombre del `DbContext`, `namespace` | Contenido de la clase base |
| Esquema y tabla de historial | `SqlServerSetup.cs` |
| Auditoría con las tres fechas | `AuditableBaseEntity.cs` |
| Nombres reales de roles, políticas y constantes | `AppRoles.cs`, `AuthorizationPolicies.cs` |

## Avisos obligatorios

El agente avisa **antes del plan** si encuentra algo de esto, porque cambia más que la feature:

- El repo no exige `X-Device-Timestamp`: adoptarlo cambia el contrato de **todas** sus escrituras y agrega columnas a sus tablas auditables ([receta](../recipes/audit-and-device.md) sección 1).
- El repo no usa esquema propio o usa la tabla de historial por defecto ([receta](../recipes/database.md)).
- Faltan piezas comunes: cuántas tareas de preparación agrega.

## Gate de salida

- [ ] Los roles y su valor exacto los dio el usuario, o quedaron como `[NEEDS CLARIFICATION]`.
- [ ] La HU está completa.
- [ ] Las capacidades necesarias están identificadas con su receta.
- [ ] Antes del plan: la ficha del repo está confirmada por el usuario.

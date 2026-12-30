# Spec: [NNN] [Nombre de la feature]

<!--
  Plantilla de spec. Instrucciones completas en process/01-specify.md.
  - Describe QUÉ hace el sistema y POR QUÉ. Nunca CÓMO.
  - Prohibido aquí: endpoints, códigos HTTP, tablas, columnas, clases, librerías. Eso va en plan.md.
  - Permitido: reglas de negocio, valores concretos, códigos de error acordados con el front, mensajes al usuario.
  - Borra cada comentario HTML al completar su sección. Una sección que no aplica se elimina; no se deja "N/A".
-->

| Campo | Valor |
|---|---|
| ID | `[NNN-nombre-kebab]` |
| Estado | `Draft` <!-- Draft | Clarified | Approved --> |
| Versión | 0.1.0 |
| Creada | [AAAA-MM-DD] |
| Última actualización | [AAAA-MM-DD] |
| Repos destino (propuesto) | `[Repo]` <!-- Se confirma en plan.md con la ficha del repo --> |
| Fuentes | [HU, documentos funcionales, specs de features anteriores, conversaciones] |
| Depende de | [Otras features o HU, o "Ninguna"] |

## 1. Historia de usuario

**Como** [actor], **quiero** [acción], **para** [beneficio].

<!-- Copia la HU original sin reescribirla. Si la HU trae criterios de aceptación, cópialos en 1.1. -->

### 1.1 Criterios de aceptación originales

1. [Criterio tal como lo escribió negocio]

## 2. Actores y permisos

<!-- Los roles los da el usuario en el intake, con el valor exacto del claim. MUST NOT suponerse. -->

| Actor | Rol en el token | Qué puede hacer en esta feature |
|---|---|---|
| [Actor de la HU] | `[valor exacto del claim]` | [Registrar su propio ticket] |

- Otro rol o sin rol: [resultado esperado].
- Alcance de datos: [solo sus propios registros | los de su equipo | …].

## 3. Alcance

### 3.1 Dentro

- [Capacidad observable 1]

### 3.2 Fuera

<!-- Cada ítem que afecta al código lleva un tag TODO(<tema>) que el código usará (constitution C-13). -->

| ID | Tema | Motivo | Tag en el código |
|---|---|---|---|
| OOS-01 | [Notificación al responsable] | [Las tablas de notificaciones no son de esta HU] | `TODO([notifications])` |

### 3.3 Cambios sobre features anteriores

<!--
  Solo si esta feature cambia el comportamiento de una feature anterior (el usuario carga su spec). Si no: "Ninguno".
  Un renglón por requisito anterior que esta feature modifica o elimina.
  MODIFIED: cambia un requisito anterior. REMOVED: lo elimina.
-->

| Cambio | Feature y requisito anterior | Requisito de esta spec | Resumen |
|---|---|---|---|
| MODIFIED | [004 REQ-003] | REQ-002 | [Qué cambia frente a lo anterior] |
| REMOVED | [004 REQ-007] | — | [Qué deja de existir y por qué] |

## 4. Glosario

<!-- Términos de negocio con un solo significado. Usa siempre el mismo término en toda la spec. -->

| Término | Significado | Nombre en el código |
|---|---|---|
| [Ticket] | [Solicitud de soporte que registra el usuario] | `[Ticket]` |

## 5. Requisitos

<!--
  Un requisito = una regla EARS + uno o más escenarios Given/When/Then con datos concretos.
  Patrones EARS:
    Ubicuo:     THE SYSTEM SHALL <respuesta>
    Evento:     WHEN <disparador>, THE SYSTEM SHALL <respuesta>
    Estado:     WHILE <estado>, THE SYSTEM SHALL <respuesta>
    No deseado: IF <condición>, THEN THE SYSTEM SHALL <respuesta>
    Opcional:   WHERE <condición de configuración>, THE SYSTEM SHALL <respuesta>
  Cada escenario se convierte en al menos un test o en una verificación manual.
  Los resultados de error citan el código de la sección 6, no un código HTTP.
-->

### REQ-001: [Título corto]

WHEN [disparador], THE SYSTEM SHALL [respuesta].

#### Escenario REQ-001-S1: [caso]

- GIVEN [estado inicial con datos concretos]
- WHEN [acción con datos concretos]
- THEN [resultado observable]
- AND [efecto adicional, por ejemplo "no se guarda ningún registro"]

#### Escenario REQ-001-S2: [caso límite]

- GIVEN …
- WHEN …
- THEN …

### REQ-002: [Título corto]

IF [condición no deseada], THEN THE SYSTEM SHALL rechazar la operación con `[FEATURE_ERROR_CODE]`.

#### Escenario REQ-002-S1: [caso]

- GIVEN …
- WHEN …
- THEN la operación se rechaza con `[FEATURE_ERROR_CODE]`
- AND no se guarda ningún registro

## 6. Errores y mensajes

<!--
  Códigos acordados con el front (contrato estable, constitution C-05).
  UPPER_SNAKE_CASE con el prefijo del agregado. El mensaje es el texto exacto en español para el usuario.
  Los códigos genéricos (VALIDATION_ERROR, NOT_FOUND, FORBIDDEN…) se listan solo si la feature los usa.
-->

| Código | Cuándo ocurre | Mensaje para el usuario | Requisito |
|---|---|---|---|
| `[FEATURE_ERROR_CODE]` | [Condición de negocio] | [Texto exacto] | REQ-002 |

### 6.1 Precedencia

<!-- Solo si varios errores pueden ocurrir a la vez. Orden en que se evalúan; gana el primero. -->

1. `VALIDATION_ERROR`
2. `[FEATURE_ERROR_CODE]`

## 7. Datos de negocio

<!-- Qué información maneja la feature, en términos de negocio. Sin tipos de columna ni nombres de tabla. -->

### 7.1 Entidades

| Entidad | Qué representa | Atributos de negocio | Reglas |
|---|---|---|---|
| [Ticket] | [Solicitud de soporte del usuario] | [categoría, prioridad, título, descripción, notas] | [Nace en estado Abierto] |

### 7.2 Catálogos

<!-- Valores fijos que la feature siembra. El Code es contrato con el front. -->

| Catálogo | Code | Nombre para mostrar | Activo |
|---|---|---|---|
| [Categoría de ticket] | `[HARDWARE]` | [Equipo] | Sí |

### 7.3 Estados

<!-- Solo si la entidad tiene ciclo de vida. -->

| Estado | Code | Transiciones permitidas | Disparador |
|---|---|---|---|
| [Reportada] | `[REPORTED]` | [Ninguna en esta HU] | [Registro] |

## 8. Parámetros

<!-- Valores que negocio puede cambiar sin desplegar código. Los valores fijos van en la regla del requisito. -->

| ID | Parámetro | Valor por defecto | Rango permitido | Usado en |
|---|---|---|---|---|
| PRM-01 | [Tolerancia hacia atrás para el inicio] | [5 minutos] | [0 a 60] | REQ-00X |

## 9. Requisitos no funcionales

<!-- Solo los que cambian el diseño. Valores medibles, nunca "rápido" o "robusto". -->

| ID | Tema | Requisito |
|---|---|---|
| NFR-01 | Idempotencia | [Un reintento del mismo envío no crea un registro nuevo y devuelve el existente] |
| NFR-02 | Concurrencia | [Dos envíos simultáneos idénticos crean un solo registro] |
| NFR-03 | Volumen | [Un usuario registra como máximo ~N por día; las listas se paginan de a 10] |
| NFR-04 | Zona horaria | [Las fechas se muestran en hora local del tenant] |

## 10. Dependencias y supuestos

### 10.1 Dependencias

- [Servicio, feature o dato externo del que depende, y qué pasa si no está disponible]
- Capacidades que usa: [archivos | API externa | cache | ubicación | ninguna] <!-- Cada una tiene su receta en recipes/ -->

### 10.2 Supuestos

<!-- Valores por defecto que el agente eligió sin preguntar. Cada uno es revisable en Clarify. -->

- [Supuesto 1]

## 11. Notas para el front

<!-- Comportamiento que el front debe conocer para integrarse. No es parte del contrato del back. -->

- [Nota 1]

## 12. Decisiones

<!--
  Registro de Clarify (process/02-clarify.md). Una fila por pregunta respondida.
  La decisión ya está aplicada en las secciones afectadas; esta tabla es el historial.
-->

| ID | Fecha | Pregunta | Decisión | Secciones afectadas |
|---|---|---|---|---|
| D-01 | [AAAA-MM-DD] | [Pregunta] | [Respuesta] | [5, 6] |

## 13. Gate de calidad

<!-- El agente marca cada ítem al terminar Specify y lo revisa de nuevo al terminar Clarify. -->

- [ ] No hay detalles de implementación (endpoints, HTTP, tablas, clases, librerías).
- [ ] Cada requisito tiene regla EARS y al menos un escenario con datos concretos.
- [ ] Cada escenario de error cita un código de la sección 6.
- [ ] Cada código de la sección 6 tiene mensaje exacto en español y requisito asociado.
- [ ] Los permisos por rol y el alcance de datos están definidos (sección 2).
- [ ] Todo lo fuera de alcance que afecta al código tiene tag `TODO(<tema>)`.
- [ ] No quedan adjetivos sin medir ("rápido", "varios", "pocos").
- [ ] Ningún tema de las decisiones pendientes de la constitution (P-01 a P-07) se resolvió sin preguntar.
- [ ] No quedan marcas `[NEEDS CLARIFICATION]`.
- [ ] El glosario cubre cada término de negocio usado.

## 14. Aprobación

| Fecha | Aprobado por | Versión | Comentario |
|---|---|---|---|
| | | | |

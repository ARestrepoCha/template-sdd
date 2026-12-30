# Analysis: [NNN] [Nombre de la feature]

<!--
  Plantilla de la fase 5. Instrucciones: process/05-analyze.md.
  El análisis es de solo lectura: este documento es lo único que se escribe.
  Borra los comentarios al terminar.
-->

| Campo | Valor |
|---|---|
| Spec | [spec.md](spec.md) versión [x.y.z] |
| Plan | [plan.md](plan.md) versión [x.y.z] |
| Tasks | [tasks.md](tasks.md) versión [x.y.z] |
| Constitution | versión [x.y.z] |
| Ronda | [1, 2…] |
| Fecha | [AAAA-MM-DD] |
| Resultado | [Listo para implementar | Bloqueado] |

## 1. Resumen

| Severidad | Cantidad | Abiertos |
|---|---|---|
| CRITICAL | 0 | 0 |
| HIGH | 0 | 0 |
| MEDIUM | 0 | 0 |
| LOW | 0 | 0 |

| Métrica | Valor |
|---|---|
| Requisitos con escenario | [n]/[n] |
| Escenarios con tarea y test o verificación | [n]/[n] |
| NFR con mecanismo y verificación | [n]/[n] |
| Códigos de error trazados (spec → plan → contrato → `.resx`) | [n]/[n] |
| Archivos del plan con tarea | [n]/[n] |
| Tareas sin requisito | [n] |
| Principios de la constitution con desviación no justificada | [n] |

## 2. Hallazgos

<!--
  Un hallazgo por fila. Ids A-01, A-02… (se conservan entre rondas).
  Categoría: Cobertura | Inconsistencia | Ambigüedad | Subespecificación | Duplicación | Constitution | Referencia | Terminología.
  Severidad: ver process/05-analyze.md.
  Destino: fase y documento donde se corrige (Clarify/spec, Plan/plan, Tasks/tasks, Framework/<archivo>).
  Decisión: Pendiente | Corregir | Aceptado (con motivo) — la toma el usuario.
-->

| Id | Categoría | Severidad | Ubicación | Hallazgo | Recomendación | Destino | Decisión |
|---|---|---|---|---|---|---|---|
| A-01 | | | `spec.md` REQ-… | | | | Pendiente |

## 3. Cobertura

### 3.1 Requisitos y escenarios

<!-- Solo las filas con problema. Si todo está cubierto: "Sin huecos". -->

| Requisito o escenario | Problema | Hallazgo |
|---|---|---|
| | | |

### 3.2 NFR

| NFR | Mecanismo (plan) | Verificación | Estado |
|---|---|---|---|
| NFR-01 | | | |

### 3.3 Códigos de error

| Código | Spec | Plan sección 6 | Contrato | Llave `.resx` | Estado |
|---|---|---|---|---|---|
| | | | | | |

## 4. Constitution

<!-- Solo los principios con hallazgo. Si no hay: "Sin desviaciones". -->

| Principio | Hallazgo |
|---|---|
| | |

## 5. Siguiente paso

<!-- Una de las dos: -->

- **Listo para implementar**: sin CRITICAL ni HIGH abiertos; cada MEDIUM tiene decisión. Siguiente: `process/06-implement.md`.
- **Bloqueado**: corregir los hallazgos con decisión "Corregir" en su fase de destino y repetir el análisis (ronda siguiente).

## Historial de rondas

| Ronda | Fecha | Resultado | Hallazgos nuevos |
|---|---|---|---|
| 1 | [AAAA-MM-DD] | [Bloqueado | Listo para implementar] | [Ids] |

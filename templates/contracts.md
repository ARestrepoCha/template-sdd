# Contracts: [NNN] [Nombre de la feature]

<!--
  Contrato HTTP de la feature. Fuente: spec (requisitos, errores) + constitution C-05 y C-09.
  Un bloque por endpoint. Todo endpoint usa el contrato de errores de la constitution (ProblemDetails con code).
  El OpenAPI real lo genera el código; este archivo es el acuerdo previo con el front.
-->

| Campo | Valor |
|---|---|
| Plan | [plan.md](plan.md) |
| Base | `api/v1` |
| Autenticación | JWT del servicio de autenticación |
| Tenant | Header `X-Tenant` |
| Hora del dispositivo | Header `X-Device-Timestamp`, obligatorio en `POST`, `PUT`, `PATCH` y `DELETE`. ISO 8601 con offset: `2026-03-10T08:00:00-05:00` |
| Última actualización | [AAAA-MM-DD] |

## Resumen

| Método | Ruta | Política | Uso | Requisitos |
|---|---|---|---|---|
| `[POST]` | `/[recurso]` | `[Politica]` | [Uso] | REQ-00X |

---

## `[MÉTODO] /[ruta]`

[Descripción en una frase.]

### Request

```json
{
  "[campo]": "[valor de ejemplo]"
}
```

| Campo | Tipo JSON | Obligatorio | Regla | Requisito |
|---|---|---|---|---|
| `[campo]` | `[string]` | [Sí] | [Regla] | REQ-00X |

### Respuestas

| HTTP | Cuándo | Cuerpo |
|---|---|---|
| 200 | [Cuándo] | `[Dto]` |
| 201 | [Cuándo] | `[Dto]` |

```json
{
  "[campo]": "[valor de ejemplo]"
}
```

### Errores

| HTTP | `code` | Requisito |
|---|---|---|
| 400 | `VALIDATION_ERROR` | REQ-00X |
| 400 | `DEVICE_TIMESTAMP_INVALID` (solo escrituras) | C-07 |
| 401 | `UNAUTHORIZED` | C-06 |
| 403 | `FORBIDDEN` | REQ-00X |

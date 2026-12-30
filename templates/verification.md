# Verification: [NNN] [Nombre de la feature]

<!--
  Plantilla de las fases 6 (Implement, secciones 1 y 2) y 7 (Verify, secciones 3 a 8) en la herramienta web.
  Instrucciones: process/06-implement.md y process/07-verify.md.
  La herramienta no ejecuta comandos: toda evidencia es la salida que pega el usuario.
-->

| Campo | Valor |
|---|---|
| Spec | [spec.md](spec.md) versión [x.y.z] |
| Plan | [plan.md](plan.md) versión [x.y.z] |
| Tasks | [tasks.md](tasks.md) versión [x.y.z] |
| Repo destino | `[Repo]` |
| Resultado | [Pendiente | Verified | Verified with pending | Failed] |
| Última actualización | [AAAA-MM-DD] |

## 1. Línea base

<!-- Salida que el usuario pega ANTES de copiar el código. -->

| Comando | Resultado reportado por el usuario |
|---|---|
| `dotnet build` | [n] errores, [n] warnings: [código y causa de cada warning] |
| `dotnet test` | [n] pasan, [n] fallan, [n] omitidos |

## 2. Registro de implementación

| Tarea | Archivos nuevos | Fragmentos | Tests | Falla esperada declarada | Notas |
|---|---|---|---|---|---|
| T0NN | `[ruta]` | `[ruta]` | `[Clase.Metodo]` | [Qué fallaría sin la implementación y por qué] | |

## 3. Checklist del usuario y gate final

| # | Paso | Comando o acción | Resultado reportado |
|---|---|---|---|
| 1 | Línea base | `dotnet build`, `dotnet test` (antes de pegar) | Ver sección 1 |
| 2 | Pegar archivos | Según `implementation/MANIFEST.md` | [Hecho / problemas] |
| 3 | Migración | `dotnet ef migrations add [Nombre] ...`, comparar con `implementation/migrations/[Nombre].cs` y reemplazar (`MANIFEST.md` sección 2) | [Solo difieren los seeds / diferencias / No aplica] |
| 4 | Build | `dotnet build` | [n] errores, [n] warnings ([n] nuevos) |
| 5 | Tests | `dotnet test` | [n] pasan, [n] fallan (línea base: [n]) |
| 6 | Modelo y migración | `dotnet ef migrations has-pending-model-changes --project Infrastructure --startup-project API --context DbContextCommands` | [Sin cambios / No aplica] |
| 7 | Verificación manual | Requests de `API.http` (sección 4.2) | Ver sección 4.2 |

## 4. Escenarios

### 4.1 Automáticos

| Escenario | Test | Aparece en la salida | Pasa |
|---|---|---|---|
| REQ-001-S1 | `[Clase.Metodo]` | [Sí/No] | [Sí/No] |

### 4.2 Manuales

| Escenario | Verificación | Fecha | Resultado observado por el usuario |
|---|---|---|---|
| | | | |

## 5. Revisión contra la constitution

<!-- Solo hallazgos. Si no hay: "Sin hallazgos en C-01 a C-14". -->

| Principio | Archivo | Hallazgo |
|---|---|---|
| | | |

## 6. Checklist del blueprint

- [ ] `dotnet build` sin warnings nuevos y `dotnet test` en verde, incluidos los tests de arquitectura (según la salida del usuario).
- [ ] Cada escenario de la spec tiene su test o su verificación manual documentada.
- [ ] Mensajes para el usuario en `.resx`. Ningún texto en español en el código.
- [ ] Códigos de error nuevos en `<Agregado>ErrorCodes.cs` y en el README del repo.
- [ ] La migración crea solo las tablas de la historia de usuario y fue revisada.
- [ ] Cada escritura exige `X-Device-Timestamp` y guarda las tres fechas de auditoría.
- [ ] Cada receta usada tiene su checklist completo.
- [ ] No quedan nombres de ejemplo (`Ticket`, `Sample`, `Role A`) en el código.
- [ ] `DbSet`, repositorio, read service y options registrados.
- [ ] Nada fuera de alcance implementado. Cada pendiente tiene su `TODO(<tema>)`.
- [ ] `API/API.http` y la tabla "Cómo validar que funciona" del README actualizados.
- [ ] Sin secretos en `appsettings*.json`.

## 7. Rondas de corrección y pendientes

| Ronda | Qué falló (salida del usuario) | Qué se corrigió | Archivos |
|---|---|---|---|
| | | | |

| Tipo | Detalle | Responsable |
|---|---|---|
| | | |

## 8. Aprobación

| Fecha | Aprobado por | Resultado | Comentario |
|---|---|---|---|
| | | | |

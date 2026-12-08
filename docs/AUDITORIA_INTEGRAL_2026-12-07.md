# Auditoría integral Backend ↔ Android — Rutitas

**Fecha:** 2026-12-07
**Tipo:** Auditoría técnica, documental y de integración (solo lectura)
**Método:** Inspección directa de código, configuración y documentación. **No** se ejecutaron pruebas, builds, migraciones ni despliegues; los conteos de pruebas son estáticos. No se exponen secretos.
**Alcance:** Backend Rutitas (migrado a este repo) y su integración con la app Android.

> Este informe se generó auditando el clon `Rutitas_Back_End` (rama `feature/backend-push001-simulated`) y el repo Android `Rutitas_App` (rama `feature/android-push001-simulated`). El **código del Backend** fue migrado a este repositorio en la rama `feature/auditoria-integral-2026-12-07`; la sección *Anexo de migración* detalla qué se trasladó y qué se preservó.

---

## A. Identificación de versiones

| Repo | Rama auditada | HEAD (SHA) | Fecha | Relación con `main` |
|---|---|---|---|---|
| Backend (origen auditado) | `feature/backend-push001-simulated` | `ff9cf50ce2b79a2acf462e4329417536da744c4e` | 2026-12-06 14:28 | 0 detrás / 1 delante de `main` (`dde1c0ad…`, 2026-12-04) |
| Android | `feature/android-push001-simulated` | `4a4134cabfbb71f28d6306acdc0fa1b57a33231c` | 2026-12-07 00:57 | 0 detrás / 5 delante de `main` (`472f075`, 2026-12-05) |
| Backend (este repo, destino) | `main` | `bc0ace0` ("Entrega inicial Backend Rutitas — SDD y arquitectura base") | — | Base de la rama de trabajo |

- Ninguna de las ramas auditadas está detrás de su `main` (son superconjunto).
- El commit citado por la documentación (`e9967a75`, "497/497") es **ancestro** del HEAD del Backend.
- Sin tags en ninguno de los repos.

## B. Estado del Backend

**Stack observado:** ASP.NET Core `net10.0`, MongoDB.Driver 3.13.0, JWT Bearer 10.0.14, SkiaSharp. `global.json` fija SDK 10.0.400. Proyectos: `Rutitas.Api`, `Rutitas.Application`, `Rutitas.Domain`, `Rutitas.Infrastructure`, `Rutitas.RouteRecommender` (referenciado por `ProjectReference`) y 5 suites de prueba.

**Endpoints implementados** (atributos en `Rutitas.Api/Rutitas.Api/Controllers/*Controller.cs` → **18 rutas** + 1 ruta experimental en `Recommendations/LabRecommendations.cs`):

| # | Endpoint | Archivo | Notas |
|---|---|---|---|
| 1 | `POST /api/v1/auth/register` | `AuthController.cs` | — |
| 2 | `POST /api/v1/auth/login` | `AuthController.cs` | Emite `accessToken/tokenType/expiresIn/user` |
| 3 | `POST /api/v1/auth/logout` | `AuthController.cs` | Revocación de token |
| 4 | `GET /api/v1/users/me` | `UsersController.cs` | — |
| 5 | `PATCH /api/v1/users/me` | `UsersController.cs` | Manejo de `phone` nulo |
| 6 | `GET /api/v1/routes` | `RoutesController.cs` | Paginación/filtro |
| 7 | `GET /api/v1/routes/{id}` | `RoutesController.cs` | — |
| 8 | `DELETE /api/v1/users/me` | `AccountDeletionController.cs` | Eliminación de cuenta |
| 9 | `GET /api/v1/users/me/deletion` | `DeletionStatusController.cs` | `AllowAnonymous` + rate limit |
| 10 | `POST /api/v1/users/me/deletion/cancel` | `DeletionCancellationController.cs` | — |
| 11 | `POST /api/v1/auth/deletion/recovery` | `DeletionRecoveryController.cs` | Token 300 s, usuario ficticio anti-timing |
| 12–15 | `GET /api/v1/maps/{search,geocode,reverse-geocode}` + `POST /api/v1/maps/directions` | `MapsController.cs` | Proveedor Mock |
| 16–17 | `POST /api/v1/moderation/{text,image}` | `Moderation*Controller.cs` | 503 si no habilitado |
| +1 | `recommendations/routes` (lab) | `Recommendations/LabRecommendations.cs` | Solo con `MongoDb:ConnectionString` configurada |

- **Núcleo Unidad II = 7 operaciones** (filas 1–7).
- **Configuración:** `appsettings.json`/`appsettings.Development.json` solo contienen `Logging` y `AllowedHosts`; **no hay secretos en texto plano**. `Jwt:SigningKey` y `MongoDb:ConnectionString` se leen de configuración/entorno (`Program.cs`).
- **Estado declarado vs verificable:** la documentación cita 497/497 pruebas en `e9967a75` (CI #122), pero **no hay artefactos `.trx` ni cobertura versionados**; a HEAD no es reproducible sin ejecutar.

## C. Estado de Android

**Stack observado:** Kotlin, Retrofit/Gson, Hilt, Room, OkHttp; variantes `labInt04`/`labInt05`/`release`.

- **`BackendApiService.kt` declara 11 operaciones** (7 núcleo + 4 Maps): register, login, logout, users/me GET+PATCH, routes GET + `{id}`, maps search/geocode/reverse-geocode/directions.
- **Sin llamadas Android** a eliminación de cuenta, moderación ni recomendador.
- **`DEMO_MODE=true` por defecto**; `labInt04`→`http://10.0.2.2:8082/api/v1/`, `labInt05`→`http://10.0.2.2:8085/api/v1/` con `DEMO_MODE=false`. Release exige `RUTITAS_BACKEND_URL` **HTTPS** terminada en `/api/v1/`; fallback seguro `https://example.invalid/api/v1/`.
- `ENABLE_MAPS_MOCK=false` por defecto; `true` solo en `labInt05`. Cleartext limitado a `10.0.2.2` (solo laboratorio) vía `testing_network_security_config.xml`.
- **Repos/ViewModels presentes:** `BackendAuthRepository`, `BackendProfileRepository`, `BackendRoutesRepository`, `MapsMockRepository` (+`MapsMockValidator`), y ViewModels de startup/home/profile/routes/maps.
- **Pruebas (estáticas):** `src/test` → 13 archivos / **84 `@Test`**; `src/androidTest` → 36 archivos / **123 `@Test`**. **Sin `build/` ni reportes** → no ejecutadas a HEAD.

## D. Matriz de integración

Clasificación por inspección de contrato/DTO (no por ejecución E2E).

| Endpoint | Backend | Android (Retrofit/DTO) | Clasificación | Evidencia a HEAD |
|---|---|---|---|---|
| `POST /auth/register` | Implementado | Declarado | **COMPATIBLE** (estructural) | Sin E2E; doc dice pendiente |
| `POST /auth/login` | Implementado | Declarado | **COMPATIBLE** | PASS "reportado" histórico |
| `POST /auth/logout` | Implementado | Declarado | **COMPATIBLE** | PASS "reportado" histórico |
| `GET /users/me` | Implementado | Declarado | **COMPATIBLE** | HTTP 200 reportado por Backend |
| `PATCH /users/me` | Implementado | Declarado (2 variantes) | **COMPATIBLE** (estructural) | Prueba de contrato unitaria; E2E pendiente |
| `GET /routes` | Implementado | Declarado | **COMPATIBLE** | PASS "reportado"; UI Anterior/Siguiente pendiente |
| `GET /routes/{id}` | Implementado | Declarado | **COMPATIBLE** | PASS "reportado" |
| `GET /maps/search` | Implementado (mock) | Declarado | **COMPATIBLE** (solo laboratorio) | Pendiente |
| `GET /maps/geocode` | Implementado (mock) | Declarado | **COMPATIBLE** (solo laboratorio) | Pendiente |
| `GET /maps/reverse-geocode` | Implementado (mock) | Declarado | **COMPATIBLE** (solo laboratorio) | Pendiente |
| `POST /maps/directions` | Implementado (mock) | Declarado | **COMPATIBLE** (solo laboratorio) | Pendiente |
| `DELETE /users/me` | Implementado | No declarado | **NO IMPLEMENTADA** (Android) | — |
| `GET /users/me/deletion` | Implementado | No declarado | **NO IMPLEMENTADA** | — |
| `POST /users/me/deletion/cancel` | Implementado | No declarado | **NO IMPLEMENTADA** | — |
| `POST /auth/deletion/recovery` | Implementado | No declarado | **NO IMPLEMENTADA** | — |
| `POST /moderation/text` | Implementado | No declarado | **NO IMPLEMENTADA** | — |
| `POST /moderation/image` | Implementado | No declarado | **NO IMPLEMENTADA** | — |
| `recommendations/routes` (lab) | Implementado (condicional) | No declarado | **NO IMPLEMENTADA / NO VERIFICABLE** | — |
| Despliegue Azure / HTTPS real | Bloqueado | N/A | **NO VERIFICABLE** | `NOT_AUTHORIZED_YET` |

**Resumen:** 11/11 operaciones declaradas en Android son estructuralmente compatibles; **0 con E2E acreditada a HEAD**; 8 rutas Backend no implementadas en Android.

## E. Trazabilidad funcional

- **Base histórica preservada:** **22 HU**, **91 story points**, **72 fichas** (52 E + 20 N). `N14` no es endpoint REST.
- El inventario aclara que **72 fichas ≠ endpoints únicos** y que el Backend solo tiene 7 operaciones REST de núcleo.
- **Vínculo ficha ↔ HU no demostrable** desde el repo: `specs/011-cierre-trazabilidad-funcional/task.md` tiene todas las tareas sin marcar → **pendiente de conciliación** (no asumir correspondencia 1:1).

## F. Pruebas

> Ninguna ejecutada por el auditor. Clasificación por evidencia documental/estática.

| Ámbito | Conteo estático a HEAD | Resultado a HEAD | Clasificación |
|---|---|---|---|
| Backend suites (5) | 324 `[Fact]/[Theory]` (Arch 2, Contract 6, Integration 163, Unit 119, Security 13, +Endpoints 18, +Push 3) | Sin `.trx` versionado | **NOT_VERIFIABLE** a HEAD |
| Backend histórico `e9967a75` | 497 casos | CI #122 SUCCESS (citado) | **PASS** (histórico, no reproducible) |
| Android unit `src/test` | 84 `@Test` | Sin `build/`, sin reportes | **NOT_RUN / NOT_VERIFIABLE** |
| Android instrumented `src/androidTest` | 123 `@Test` | Sin `build/`, sin reportes | **NOT_RUN / NOT_VERIFIABLE** |
| Evidencia Maps (specs/015) | CSVs/coverage `mock-2026-11-27` | Artefactos históricos | **PASS histórico** (no HEAD) |
| Evidencia Content-Safety (specs/016) | Inventarios/vulns `mock-2026-11-27` | Artefactos históricos | **PASS histórico** (no HEAD) |
| E2E Release remoto | — | `0 % / NOT_RUN` | **NOT_RUN** |
| Azure 2 réplicas | — | `NOT_RUN` | **BLOCKED** |
| Login/logout/rutas Android | — | "PASS reportado" (INT04) | **PASS reportado**, no reproducible a HEAD |

**Distinción explícita:** hay pruebas **existentes** (código) pero **no ejecutadas** a HEAD; hay PASS **históricos** de commits anteriores, no del estado actual.

## G. Hallazgos (P0–P3)

**P0 (crítico):** Ninguno detectado. Sin secretos en claro; endpoints de eliminación/recuperación usan `AllowAnonymous` con rate-limit y token (diseño intencional); `main` no alterado.

**P1 (alto):**
1. **Contradicción de gobernanza:** `AGENTS.md` y la constitución declaran "FASE EXCLUSIVAMENTE DOCUMENTAL / prohibido programar", pero ambos repos contienen código funcional sustancial (18 rutas Backend; 11 en Android; PUSH). Riesgo de incumplimiento normativo y de auditoría.
2. **Evidencia de pruebas no reproducible a HEAD:** "497/497 PASS" corresponde a `e9967a75`, no al HEAD; no hay `.trx`/cobertura versionados.
3. **Integración real no acreditada:** no existe entorno HTTPS/Mongo autorizado; E2E Release 0 % (`NOT_RUN`); Azure bloqueado.

**P2 (medio):**
4. **README Android contradictorio:** dice "no constituye una app Android implementada", mientras el repo sí tiene implementación.
5. **Deriva doc↔código en Maps:** `INT04_ANDROID_ESTADO.md` marca Maps "pendiente", pero existen repositorio/validador/ViewModel y variante `labInt05`.
6. **Trazabilidad ficha↔HU sin conciliar:** `specs/011/task.md` sin ejecutar; 72 fichas ↔ 22 HU no demostrable.
7. **Pendientes funcionales Android:** paginación Anterior/Siguiente y manejo de HTTP 429/`Retry-After` en rutas.

**P3 (bajo):**
8. **Cleartext de laboratorio:** `10.0.2.2` permitido en `labInt05` (controlado, solo debug).
9. **Referencias de PR desactualizadas** en la matriz de integración (PR #9/#6 vs evolución #17/#18/#23/#24).
10. **Secretos por entorno:** asegurar inyección de `Jwt:SigningKey`/`MongoDb:ConnectionString` por variable/KeyVault en despliegue.

## H. Estado de entrega

| Componente | Estado |
|---|---|
| Backend núcleo UNIT2 (7 ops) | **Implementado**; validado históricamente; **no re-verificado a HEAD** |
| Backend extendido (deletion, maps mock, moderation, recomendador) | Implementado en laboratorio; parcial |
| Android integración (11 ops) | **Declarada/estructuralmente compatible**; E2E **no acreditada** |
| Integración real HTTPS/Mongo | **No disponible / NO VERIFICABLE** |
| Azure / 2 réplicas | **BLOQUEADO** |
| AAB firmado / Google Play | **FUERA DE ALCANCE** (`NOT_RUN`) |

**Dictamen global:** **PARCIAL — NO-GO para "entrega integrada end-to-end".** Es **GO limitado** para demostración en laboratorio del catálogo (login/logout/rutas, `labInt05`) con datos sintéticos, declarando que las pruebas no se re-ejecutaron a HEAD, que la integración E2E real no está acreditada y que Azure/Play quedan fuera.

## I. Pendientes mínimos

1. **Reconciliar gobernanza:** resolver la contradicción "fase documental" vs código existente (decisión humana).
2. **Re-ejecutar y adjuntar evidencia a HEAD:** generar `.trx`/cobertura de Backend y reportes de Android (unit + instrumented) en los SHAs auditados, o rotularlos como históricos.
3. **Conciliar trazabilidad** 72 fichas ↔ 22 HU ↔ 91 SP (`specs/011/task.md`), sin inventar equivalencias.
4. **Actualizar docs contradictorios:** README Android, `INT04_ANDROID_ESTADO.md`, referencias de PR.
5. **Cerrar pendientes Android:** paginación Anterior/Siguiente y manejo 429/`Retry-After`.
6. **Definir alcance de la entrega:** demo de laboratorio (GO limitado) vs entrega integrada (requiere HTTPS + E2E, hoy NO-GO).
7. **Seguridad de despliegue:** garantizar inyección de `Jwt:SigningKey`/`MongoDb:ConnectionString` por entorno.

---

## Anexo de migración a este repositorio

**Rama:** `feature/auditoria-integral-2026-12-07` (base `main` @ `bc0ace0`).

**Migrado desde el clon auditado (`Rutitas_BackEnd`, rama `feature/backend-push001-simulated`):**
- `Rutitas.Api/` completo (12 archivos de controllers: 10 controllers + 2 helpers; nuevo proyecto `Rutitas.RouteRecommender`; suites ampliadas; `Rutitas.Api.slnx`; `.config/dotnet-tools.json`).
- `global.json` (pin SDK 10.0.400).
- Este informe (`docs/AUDITORIA_INTEGRAL_2026-12-07.md`).

**Preservado del destino (no se sobrescribió):**
- `specs/` (7 archivos de la entrega inicial), `docs/` (20 archivos, incluidos 13 exclusivos), `.github/` (5 archivos de CI/CD), `.specify/`, `.opencode/`, `skills/`, `subagentes/`, `constitution.md`, `AGENTS.md`, `memoria.md`, `opencode.json`, `README.md`, `scripts/`.
- `Rutitas.Api/Rutitas.Api/Rutitas.Api.http` (exclusivo del destino).

**No migrado (fuera del alcance solicitado "código + informe"):** `specs/` y `docs/` evolucionados del auditado (165 specs y 17 docs adicionales). El destino es subconjunto estricto en specs; si se desea coherencia documental total, migrar en un paso posterior.

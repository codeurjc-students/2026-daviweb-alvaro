# Estado vs rúbrica (gap analysis vivo)

> **Memoria de trabajo del proyecto.** Léelo al empezar cada sesión para orientarte barato; **actualízalo al terminar**.
> Estados: ❌ no hecho · 🟡 parcial / en curso · ✅ hecho. Última actualización: **2026-12-16** (cierre de la Fase 2 e
> inicio de la Fase 3).
> Fase 2 — repositorio, pruebas, CI y subida de Angular: **cerrada el 2026-12-16** (objetivo original 30 sep,
> replanificado al 18 oct; +77 días sobre el original, ver `seguimiento.md`). En `main`: monorepo (#2), subida a
> Angular 21 (#3), backend NestJS base (#4), entidad `services` sobre MongoDB con sus pruebas (#5, #7), OpenAPI (#6),
> pruebas del front (#8), linter (#9), CI (#10), Docker (#11), README con índice de `docs/` (#12) y post del blog (#13).
> **Fase 3 en curso desde el 2026-12-16** (v0.1 sobre el backend propio): backlog de 23 issues (#26-#48) cargado en el
> Project y decisiones de arquitectura tomadas (ADR 19-25 en `seguimiento.md`). Se empieza por #26 (auth), #27 (seed),
> #44 (imagen Docker) y #45 (entrega continua). Pendiente: replanificar el calendario con la tutoría (la fecha
> objetivo, 31 oct, está superada).

## Resumen rápido
El SaaS funcional está muy avanzado (Angular + Firebase), pero **el TFG exige lo que aún no hay**: backend propio
(NestJS/Mongo), API REST + OpenAPI, pruebas, CI/CD y Docker. La fortaleza es la Clean Architecture (migración barata) y
que ya se cumplen requisitos "difíciles" (algoritmo avanzado, tecnología complementaria, entidades de sobra).

## Requisitos obligatorios
| Requisito | Fase | Estado | Notas / gap |
|---|---|---|---|
| Backend propio con API REST (NestJS) | 2-3 | 🟡 | **Base hecha (#4):** Nest 12 en `backend/`, prefijo `/api/v1`, config por entorno validada, `GET /api/v1/health`. **Primera entidad (#5):** `services` sobre MongoDB con capas `controller → service → repository`, aislamiento por tenant (cabecera `X-Tenant-Id`), `GET` paginado, `GET /:id` y `POST` (201 + `Location`) con validación por DTO. Faltan el resto de entidades (Fase 3). |
| ≥4 entidades relacionadas (una = Usuario) | 1 | ✅ | Sobran entidades; documentar modelo. |
| 3 roles (anónimo/registrado/admin) | 3 | 🟡 | **Definidos y documentados** en README (matriz de permisos). Implementado solo `owner`; falta construir el rol "registrado". |
| Permisos/propiedad (ownership) | 3 | 🟡 | Reforzar en backend (service). |
| Subida de imágenes | 3 | 🟡 | Galería existe (Firebase Storage). **Decidido (ADR 22):** binario en una colección de MongoDB, servido por `GET /api/v1/images/{id}`; primero las fotos de los profesionales (Fase 3), la galería en la Fase 4. |
| Gráficos (charts) | 4 | ❌ | Implementar dashboard de analítica (KPIs día/hora). |
| Tecnología complementaria | 3-5 | ✅ | SMS (Mocean) ya cuenta. |
| Algoritmo / consulta avanzada | 3 | ✅ | Disponibilidad multi-barbero (Strategy). Documentar. |
| **Estado del arte** (estudio de apps similares) | 1 | ✅ | **Hecho 2026-08-14.** `docs/tfg/estado-del-arte.md`: 9 productos en 5 familias, comparativa por 11 criterios, 6 carencias → decisiones de diseño trazadas a las funcionalidades del README, ideas incorporadas y descartadas, fuentes con fecha. Resumen en el README. Materia prima directa del capítulo homónimo de la memoria. |
| Wireframes (Figma) | 1 | ✅ | **Hecho 2026-08-11.** 14 capturas de la app actual + 4 wireframes de las pantallas nuevas (login/registro, área de cliente, repetir/cancelar, cuadro de mando) en `docs/tfg/images/`, integrados en el README y enlazados desde la tabla de pantallas. **Validados por la tutoría el 2026-09-01.** |
| OpenAPI en `docs/api/` | 2 | ✅ | `docs/api/openapi.json` generado con `npm run openapi` (modo *preview*, sin Mongo) y Swagger UI en `/api/v1/docs` fuera de producción. Endpoints, DTOs y errores 400/404/503 anotados; hay que regenerarlo al añadir endpoints. |
| Datos de ejemplo (seed) | 3 | ❌ | Seed de Mongo con peluquería demo. |
| Paginación (10 + más) | 3 | 🟡 | **API hecha** (`?page`/`?size`, 10 por defecto, máx. 50, `hasMore`) y reutilizable (`common/pagination`). Falta la UI ("más") en Fase 3. |
| README + docs/ (estructura rúbrica) | 1-5 | 🟡 | **README de Fase 1 publicado** (11 apartados del enunciado, Gantt Mermaid, ER, matriz de permisos, estado por funcionalidad, autoría). Wireframes y estado del arte ya integrados. **Checklist del enunciado §3.2 verificado el 2026-09-01**: contenido completo (objetivos funcionales 9 y técnicos 10, ambos dentro del rango 3-10). **Hecho el 2026-12-16 (#12):** enlaces reales de blog y GitHub Project, CI y `docs/api/` en el apartado *Seguimiento*, e índice de `docs/`. Pendiente: vídeo por release. |
| Gráficos (charts) — *definición* | 1 | ✅ | 5 gráficos especificados en README con su tipo. Implementación en Fase 4. |
| Blog (Medium, EN) | 1-5 | 🟡 | **Primer post publicado el 2026-09-08** ([Phase 1](https://medium.com/@alvarofuenteg/phase-1-defining-the-product-and-studying-the-competition-641178c6dedd)), enlazado desde el README. **Segundo post publicado el 2026-12-16** ([Phase 2](https://medium.com/@alvarofuenteg/phase-2-a-monorepo-a-first-backend-slice-and-a-ci-pipeline-e8305bd82add)), también enlazado. Falta una entrada por cada fase/release restante; fuente y flujo de publicación en [`blog/README.md`](blog/README.md). |
| Gantt + horas reales | 1-6 | 🟡 | Registro de horas y tabla de fases (inicio/cierre real + desviaciones) vivos en `seguimiento.md`. Falta el Gantt final de la memoria. |
| GitHub Flow + Issues + Projects (Kanban) | 2 | 🟡 | **Repo del TFG operativo** (`codeurjc-students/2026-daviweb-alvaro`). Regla de ramas `add-x`/`fix-x` + PR ya en `CLAUDE.md`. **Project creado por la tutoría** ([#53](https://github.com/orgs/codeurjc-students/projects/53)); milestones de las fases 2-5 y etiquetas creados; **backlog de la Fase 2 cargado el 2026-09-30** (issues #2-#13, en *Todo*). URL pegada en el README (#12). Desde la Fase 2 se trabaja con una rama + PR por issue (`Closes #n`). **Comprobado el 2026-12-16:** el Project añade solo las issues nuevas y las de la Fase 2 están en *Done*. **Backlog de la Fase 3 cargado el 2026-12-16** (#26-#48, milestone *Phase 3*). |

## Optativas elegidas
| Parte | Pts | Fase | Estado | Notas |
|---|---|---|---|---|
| **Modernización de Angular** (última estable + signals, nuevo control de flujo, `inject()`) | — | 2-3 | 🟡 | **Compensación acordada** por partir de app preexistente. No puntúa como optativa de rúbrica, pero es trabajo nuevo evaluable y argumento de memoria. **Subida hecha y fusionada (#3, PR #22): Angular 19 → 21** (19→20→21, un major cada vez; la 22 se sube al retirar `@angular/fire`, ADR 18). La migración de Angular 21 ya convirtió las plantillas al nuevo control de flujo. Faltan en Fase 3 (ADR 16): `inject()` (51 inyecciones por constructor en 39 ficheros, rastreadas por la regla `prefer-inject` en la línea base de ESLint) y signals. Al adoptar signals, retirar `provideZoneChangeDetection()`, que la migración añadió en `main.ts` y `main.server.ts` porque Angular 21 funciona sin zone.js por defecto. |
| Pruebas unit + integración | 2 | 2→ | 🟡 | **Backend:** 20 unitarias (service con repositorio simulado, validaciones) + 24 de integración/e2e contra `mongodb-memory-server` (paginación, 400, 404, aislamiento entre tenants, `Location`); informe de cobertura con `npm run test:cov`. **Front (#8):** Karma + Jasmine en Chrome headless (`npm run test:ci`), 15 tests: caso de uso `CreateServiceUseCase`, componente `CustomAlertComponent`, `TimeUtils` y el *value object* `Email`. Falta cubrir `application/` y `domain/` más a fondo en Fase 3. |
| Responsive móvil | 1 | 3 | 🟡 | App ya mobile-first; validar y documentar. |
| **Despliegue con Kubernetes en la nube** | 2 | 4 | ❌ | **Plataforma pactada con la tutoría desde el planteamiento del TFG**, no elegida sobre la marcha. Pendiente: elegir proveedor de clúster (y confirmar si la URJC da créditos cloud), dominio + DNS wildcard, manifiestos en `k8s/` (Kustomize), Ingress NGINX + cert-manager, Mongo `StatefulSet`+PVC o gestionado. Clúster en pie **antes del 30 nov** (la release 0.2 debe estar desplegada). |
| Despliegue continuo | 1 | 5 | ❌ | Pipeline build→push→`rollout`→smoke test contra el clúster, con `kubeconfig` en secret de GitHub. |
| *(bonus) Análisis estático Sonar* | 1 | 2 | ❌ | Opcional, barato en CI. |

## Calidad de código [EVAL]
| Aspecto | Estado | Notas |
|---|---|---|
| Código/comentarios en inglés | 🟡 | Revisar; hay algo de español en logs/console. |
| Linter + Prettier | ✅ | Backend: oxlint (`no-explicit-any` y `no-console` en error) + Prettier. Front: angular-eslint 19 con `any`/`console` prohibidos; las 260 infracciones heredadas (96 `console`, 48 `any`…) se rastrean en `frontend/eslint-suppressions.json` y solo pueden bajar. Única subida justificada: angular-eslint 21 (#3) estrena `prefer-inject`, que añade 51 supresiones de código ya existente (253 → 304) y marca exactamente lo que hay que migrar a `inject()` en Fase 3. Prettier compartido; el front aún no está reformateado. |
| Sin `console.log` (logging lib) | 🟡 | Funciones usan emojis en logs; cambiar a logger. |
| Capas desacopladas | ✅ | Clean Architecture ya aplicada. |
| Docker / Compose | 🟡 | `backend/Dockerfile` multi-etapa (Node 24 alpine, usuario `node`, solo dependencias de producción) y `docker-compose.yml` en la raíz con backend + `mongo:8.2` (volumen con nombre, *healthcheck*). Configuración solo por variables de entorno (`.env.example`). `/api/v1/health` responde en el contenedor (requisito de las *probes* de K8s). Falta en la Fase 3 (enunciado §5.4): una sola imagen con la SPA servida por Nest, sin SSR (ADR 21), HTTPS en el 443 (ADR 23), Mongo como *replica set* de un nodo (ADR 20) y los ficheros en `docker/`. |
| Manifiestos Kubernetes | ❌ | Crear `k8s/` (base + overlays dev/prod). |
| CI/CD (Actions) | 🟡 | `.github/workflows/ci.yml`: en cada PR a `main`, jobs separados de back (lint, unitarias, e2e, build) y front (lint, build) con caché de npm, y badge en el README. Los tests del front también corren en CI; falta el CD (Fase 5). |

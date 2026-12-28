# Seguimiento del TFG (fases, horas, riesgos, decisiones)

> **Memoria de trabajo** + fuente para el capítulo de metodología de la memoria y el Gantt. Actualízalo al cerrar cada
> sesión relevante. Última actualización: **2026-12-16** (cierre de la Fase 2 e inicio de la Fase 3: planificación y
> ADR 19-25).

> **Repositorio del TFG:** [`codeurjc-students/2026-daviweb-alvaro`](https://github.com/codeurjc-students/2026-daviweb-alvaro)
> — commit inicial `a2109d5`. Historial previo (206 commits) en el repo público
> [`DaviDevs-org/ProyectoWebPeluqueros`](https://github.com/DaviDevs-org/ProyectoWebPeluqueros), enlazado desde el README
> para preservar la trazabilidad. Copia de seguridad íntegra del `.git` original en
> `~/Escritorio/Programación/Angular/backup-daviweb-git-20260806.bundle` (contiene `dd82d1e` de la rama `multitenant` y
> el stash del revert de SSR, que **no** estaban en ningún remoto).

## Estado de fases
**Calendario comprimido** (2026-08-06): desarrollo cerrado en **diciembre de 2026**. Fases 3-5 reenfocadas a
**paridad funcional sobre el backend propio**, no a crear funcionalidad desde cero.

> **Las fechas objetivo son orientativas** (acordado con la tutoría, 2026-09-01). Lo que se evalúa y lo que alimenta el
> Gantt de la memoria es el **registro real**: cuándo empezó y cuándo se cerró de verdad cada fase, y por qué se
> desvió. Rellenar **`Cierre real` el mismo día** en que la fase se da por terminada — reconstruirlo en enero, de
> memoria, es inventarse el dato. Una fase se considera cerrada cuando sus entregables están **en `main`** (y publicada
> la *release* correspondiente, en las fases 3-5), no cuando "ya casi está".

| Fase | Descripción | Fecha objetivo | Inicio real | Cierre real | Estado |
|---|---|---|---|---|---|
| 1 | Definición de funcionalidades y pantallas | 31 ago 2026 | 15 jul 2026 | **8 sep 2026** | ✅ **Cerrada.** README verificado contra el checklist del enunciado §3.2; wireframes y planteamiento validados por la tutoría; primer post del blog publicado; GitHub Project creado por la tutoría (el alumno no tiene permisos en la organización) |
| 2 | Repositorio, pruebas, CI **y modernización de Angular** | 30 sep 2026 → **18 oct 2026** | 8 sep 2026 | **16 dic 2026** | ✅ **Cerrada.** Entregables en `main` (issues #2-#13) y post publicado en Medium. La adopción de APIs modernas de Angular (`inject()`, signals) pasa a la Fase 3 |
| 3 | v0.1 — Básica sobre backend propio + Docker | 31 oct 2026 | 16 dic 2026 | — | 🟡 **En curso.** Planificada el 16 dic (issues #26-#48 y ADR 19-25); fecha objetivo pendiente de replanificar con la tutoría |
| 4 | v0.2 — Intermedia + **despliegue en Kubernetes** | 30 nov 2026 | — | — | ❌ Sin iniciar; fecha objetivo superada |
| 5 | v1.0 — Avanzada + **despliegue continuo al clúster** | 22 dic 2026 | — | — | ❌ |
| 6 | Memoria | 31 ene 2027 | — | — | ❌ |
| 7 | Defensa | *convocatoria oficial* | — | — | ❌ |

### Desviaciones (planificado vs real)
Una línea por fase cerrada, escrita **al cerrarla**. Es la materia prima del apartado de metodología de la memoria: un
Gantt sin explicación de las desviaciones no dice nada.

| Fase | Objetivo | Real | Desviación | Causa |
|---|---|---|---|---|
| 1 | 31 ago 2026 | 8 sep 2026 | +8 días | El estudio del estado del arte (nueve productos) y la producción de capturas y wireframes se ampliaron sobre lo previsto, y el cierre esperaba además la validación de la tutoría. Sin impacto en la Fase 2, que arranca el mismo día del cierre. |
| 2 | 30 sep 2026 (replanificado: 18 oct 2026) | 16 dic 2026 | +77 días sobre el objetivo original, +59 sobre el replanificado | Entre el 8 y el 30 de septiembre solo hubo documentación y el backlog se creó el 30 sep. Después el trabajo llegó en sesiones cortas con huecos largos (sin avance del 10 al 24 oct), y la subida de Angular, terminada el 23 nov, no se commiteó hasta el 15 dic. Total registrado: 24,5 h. Impacto: las fechas objetivo de las fases 3 (31 oct) y 4 (30 nov) se superaron sin iniciarlas. |

> **Fase 2 (abierta, nota del 2026-09-30):** llega a su fecha objetivo sin avance técnico; entre el 8 y el 30 de
> septiembre solo se produjo documentación (post del blog de la Fase 1). Se replanifica el cierre al **18 oct** y la
> adopción de signals, nuevo control de flujo e `inject()` se traslada a la Fase 3, en paralelo, para no bloquear la
> cadena crítica (monorepo → backend → pruebas → CI). La fila definitiva se escribe al cerrar la fase.
>
> **Actualización 2026-10-24:** el objetivo replanificado (18 oct) también se ha superado. Entre el 10 y el 24 de
> octubre no hubo avance en la rama de la #5. Quedan #5/#7 (en curso), #6, #9, #10, #11, #3, #12 y #13.
>
> **Actualización 2026-12-15:** entre el 31 oct y el 23 nov se cerraron y llegaron a `main` #5, #6, #7, #8, #9, #10 y
> #11. La #3 (subida de Angular) se hizo el 23 nov, pero se quedó sin commitear en la rama `upgrade-angular` hasta el
> 15 dic: entre esas dos fechas no hubo avance. La #3 se fusionó el 15 dic (PR #22). Las fechas objetivo de la Fase 3
> (31 oct) y de la Fase 4 (30 nov) se han superado sin iniciarlas.
>
> **Cierre 2026-12-16:** la #12 (PR #23) y la #13 (PR #24) llegaron a `main` y el post de la Fase 2 está publicado en
> Medium. La Fase 2 se da por cerrada hoy; su fila de desviaciones está en la tabla de arriba.

> **Fase 3 (abierta, nota del 2026-12-16):** arranca el mismo día del cierre de la Fase 2, con su fecha objetivo
> (31 oct) superada y la de la Fase 4 (30 nov) también. La planificación estima la Fase 3 en 70-90 h, frente a las
> 24,5 h de toda la Fase 2: el tope de desarrollo del calendario comprimido (22 dic, ADR 9) no es alcanzable con las
> fases 3, 4 y 5 pendientes. **Propuesta para la tutoría:** volver al calendario oficial del enunciado (Fase 4 el
> 1 mar, Fase 5 el 15 abr, memoria el 15 may) y cerrar la Fase 3 el **31 ene 2027**, o a mediados de febrero si la
> dedicación semanal no llega a unas 15 h. Hasta que la tutoría lo confirme, las fechas de la tabla no se cambian.
>
> La planificación incorpora requisitos del enunciado §5 que `tfg-spec.md` no recogía: entrega continua a DockerHub
> (imagen `dev` en cada merge, versión en cada release y build manual), una sola imagen con Angular servido por Nest
> en HTTPS/443, carpeta `docker/` con dos compose (`0.1` y `dev`) publicados como artefacto OCI, páginas de error,
> «Más resultados» y versionado `0.1.0` → `0.2.0` alrededor de la release.

> Curso 2026/2027. Alumno: **Álvaro Fuente González** · Grado en **Ingeniería del Software** · tutores **Óscar Soto
> Sánchez** y **Natalia Madrueño Sierro**.

## Roadmap inmediato (siguientes pasos)
1. ~~**Formalizar Fase 1** en el README: objetivos, funcionalidades, entidades, mapa de pantallas.~~ ✅ **2026-08-06**.
2. ~~**Confirmar con la tutoría** titulación, tutores y el planteamiento de partir de una aplicación previa.~~ ✅
   **2026-08-06**.
3. ~~**Preparar el repo del TFG**~~ ✅ **2026-08-06** (queda reestructurar a `frontend/` + `backend/`, en Fase 2).
4. ~~**Wireframes y capturas**~~ ✅ **2026-08-11**; ~~validación por la tutoría~~ ✅ **2026-09-01**.
5. ~~**Publicar el primer post del blog**~~ ✅ **2026-09-08**.
6. ~~**GitHub Project (Kanban)**~~ ✅  Lo crea la tutoría; el alumno no tiene permisos en la
   organización. URL directa: <https://github.com/orgs/codeurjc-students/projects/53>. **Pendiente: pegarla en el
   README** (issue #12).
7. ~~**Decisión de despliegue (K8s) aprobada por la tutoría**~~ ✅ → **Sigue abierto:** si la URJC
   facilita **créditos cloud**. De la respuesta dependen el proveedor de clúster y el gasto (ver riesgos).
8. ~~**Fase 2**~~ ✅ **cerrada el 2026-12-16** (desde 2026-09-08, objetivo **18 oct**): ~~monorepo `frontend/` + `backend/` (#2)~~ ✅ → ~~NestJS
   mínimo (#4)~~ ✅ → ~~Mongo + 1 entidad end-to-end (#5)~~ ✅ → ~~OpenAPI (#6)~~ ✅ → ~~pruebas (#7, #8)~~ ✅ →
   ~~linter/Prettier (#9)~~ ✅ → ~~CI (#10)~~ ✅ → ~~Docker mínimo (#11)~~ ✅. ~~`ng update` (#3)~~ ✅ → ~~README (#12)~~ ✅ →
   ~~post del blog (#13)~~ ✅.
9. ~~**Issues de la Fase 2** en el Project~~ ✅ **2026-09-30**: 12 issues (#2-#13) en el milestone *Phase 2*, con
   criterios de aceptación y requisito de rúbrica. Las fases 3-5 se detallan al abrir cada una. Una rama y un PR por
   issue, con `Closes #n`.
10. **Fase 3** (desde 2026-12-16): decisiones de arquitectura tomadas (ADR 19-25) y ~~backlog cargado en el
    Project~~ ✅ **2026-12-16**: 23 issues (#26-#48) en el milestone *Phase 3*, en *Todo*, con criterios de aceptación,
    requisito de rúbrica y dependencias enlazadas. Bloques: backend #26-#34, frontend #35-#42, pruebas E2E #43,
    empaquetado y entrega continua #44-#45, cierre #46-#48. Ruta crítica: #26 → #32 → #33 → #34 → #37/#38 → #43 →
    #47. **Pendiente: replanificar el calendario con la tutoría** (revisar ADR 9 y las fechas de los milestones, que
    siguen en oct-dic).

## Registro de horas (para el Gantt)
| Fecha | Fase | Tarea | Horas |
|---|---|---|---|
| 2026-07-23 | 0 | Setup asistente multi-modo + docs TFG | 3 |
| 2026-08-06 | 1 | Creación del repo del TFG + README de Fase 1 (objetivos, Gantt, entidades, permisos, análisis) | 2 |
| 2026-08-06 | 1 | Reenfoque de fases, calendario comprimido y GitHub Flow como regla del agente | 2 |
| 2026-08-11 | 1 | Capturas y wireframes (Figma) + redacción de bocetos de pantalla en el README | 3 |
| 2026-08-14 | 1 | Estado del arte: estudio de 9 productos del sector, comparativa, carencias e ideas incorporadas | 4 |
| 2026-09-01 | 1 | Registro documental de la optativa de despliegue ya decidida (Kubernetes en la nube) en README y `docs/tfg/` | 1 |
| 2026-09-08 | 1 | Reescritura y publicación del primer post del blog + auditoría del README contra el checklist del enunciado y cierre de la fase | 2 |
| 2026-09-30 | 2 | Backlog de la Fase 2 en el GitHub Project (12 issues con criterios de aceptación), replanificación del milestone y registro de la desviación | 1 |
| 2026-09-30 | 2 | #2: build de referencia, traslado de la app Angular a `frontend/` con `git mv` (historia preservada) y npm como único gestor de paquetes | 1 |
| 2026-10-02 | 2 | #2: `.gitignore`, `firebase.json` y tareas de VSCode adaptados al monorepo, `backend/` reservado y docs actualizadas; prueba manual de la app | 1 |
| 2026-10-02 | 2 | #4: scaffold de NestJS 12 en `backend/` (Node 24) y configuración por entorno validada con Joi, con sus pruebas | 1,5 |
| 2026-10-04 | 2 | #4: estudio de la estructura de un proyecto Nest (módulos, inyección de dependencias, baterías de pruebas) | 0,5 |
| 2026-10-10 | 2 | #4: `GET /api/v1/health` (terminus) con pruebas e2e, prefijo global, logging de arranque y documentación (ADR 17) | 1,5 |
| 2026-10-24 | 2 | #5/#7: conexión a MongoDB con health check, persistencia aislada por tenant, `GET /api/v1/services/:id` y listado paginado, con pruebas unitarias, de integración y e2e; estudio del arranque y la inyección de dependencias de Nest | 3,5 |
| 2026-10-31 | 2 | #5: `POST /api/v1/services` (201 + `Location`) con DTO de validación anidada y sus pruebas; cierre de la issue | 1 |
| 2026-11-11 | 2 | #9: angular-eslint en el front, `no-console` en el back, Prettier compartido y línea base de infracciones heredadas | 1,5 |
| 2026-11-11 | 2 | #10: workflow de CI en GitHub Actions (jobs de back y front, caché de npm, badge en el README) | 1 |
| 2026-11-11 | 2 | #6: OpenAPI con `@nestjs/swagger` (plugin de CLI), script de exportación a `docs/api/`, Swagger UI en desarrollo y test e2e | 2 |
| 2026-11-16 | 2 | #8: Karma en Chrome headless para CI, `skipTests` retirado y 15 primeros tests del front (caso de uso, componente, utilidades y *value object*) | 2 |
| 2026-11-16 | 2 | #11: Dockerfile multi-etapa no-root del backend, Compose con MongoDB y volumen, verificación de health, persistencia y usuario | 1,5 |
| 2026-11-23 | 2 | #3: `ng update` de Angular 19 → 20 → 21 (un major cada vez), migraciones automáticas revisadas, compatibilidad de `@angular/fire`, `firebase`, `ngx-cookie-service` y `angular-eslint`, y verificación de build, lint y tests | 3 |
| 2026-12-16 | 2 | #12: enlace directo al Project, filas de CI y OpenAPI e índice de la documentación en el README | 0,5 |
| 2026-12-16 | 2 | #13: redacción y publicación del post de la Fase 2 en Medium | 2 |
| 2026-12-16 | 3 | Planificación de la Fase 3: requisitos del enunciado §5, ADR 19-25 y backlog de 23 issues con dependencias cargado en el Project (#26-#48) | **¿?** |

## Riesgos
| Riesgo | Impacto | Mitigación |
|---|---|---|
| **Calendario comprimido**: 9 meses de desarrollo reducidos a 4,5, sin recortar entregables y **añadiendo** la modernización de Angular | Alto | Priorizar sin piedad por fase; cerrar Fase 1 ya. La **Fase 2 es la más cargada** (monorepo + backend mínimo + CI + Docker + `ng update`) y solo tiene septiembre: si algo descarrila, es ahí. **Confirmar las fechas nuevas con Óscar y Natalia** — las del enunciado son las oficiales. |
| **La defensa depende de convocatorias oficiales de la URJC**, no es una fecha elegible | Medio | Consultar el calendario de convocatorias antes de comprometer la fecha de la Fase 7; el README ya la marca como orientativa. |
| **Soporte técnico limitado del tutor en Node/NestJS/Mongo** (stack alternativo) | Alto | Tests sólidos + docs + este asistente + comunidad. Preparar dudas concretas para tutorías. |
| Concurrencia de reservas (doble booking) | Alto | **Decidido (ADR 20):** transacción + punto de choque en el documento del profesional (o del negocio en agenda global). La transacción sola no basta: con aislamiento por *snapshot*, dos reservas que insertan documentos distintos no entran en conflicto. Prueba de concurrencia obligatoria en el endpoint de reserva. |
| **Reserva online rota en la versión Firebase** (detectado el 2026-12-15). Las reglas de Firestore rechazan que un usuario sin sesión cree huecos reservados (`reservedSlots`), incluso con el `appointmentId` de una cita real, y la reserva siempre necesita crear al menos uno: ninguna se completa. El último hueco guardado en `development` es del 30 sep. No lo causa el código (falla igual en `main` y en `upgrade-angular`, y el flujo de reserva no ha cambiado desde entonces). Las reglas viven solo en la consola de Firebase, sin versionar. No se ha comprobado si se rechaza también la cita: probarlo dispara el SMS (`enableSms` activo en `development`). Si se acepta, cada intento deja una cita huérfana y envía el SMS | Alto | No se arregla en las reglas mientras ninguna peluquería real use Firebase: la capa se sustituye en la Fase 3. El backend crea la cita y sus huecos **en una sola transacción, validando en el servidor** (hoy son escrituras sueltas desde el navegador, el origen de las citas huérfanas y del riesgo de doble reserva). Mientras tanto: revisar el historial de reglas en la consola y borrar las citas huérfanas desde el panel. |
| Alcance grande del SaaS vs tiempo del TFG | Medio | Priorizar por fases (básica→intermedia→avanzada); no reimplementar todo a la vez. |
| SSR complica la imagen Docker única | Medio | **Decidido (ADR 21):** sin SSR; Nest sirve la SPA compilada. |
| **Kubernetes es la optativa más cara en tiempo** (2 pts) y cae en el mes más corto (Fase 4, nov) junto con el panel de administración y los gráficos | Alto | Preparar el terreno en Fase 3 (imagen no-root, `/api/v1/health`, config 100 % por env) para que Fase 4 sea solo escribir manifiestos. Si aprieta: desplegar a mano en Fase 4 y dejar el **CD automatizado** (1 pt, prescindible) para Fase 5. |
| **Coste del clúster y del dominio**: un K8s gestionado y un dominio propio son gasto real y recurrente | Medio | **Preguntar a Óscar/Natalia si la URJC facilita créditos cloud** (AWS Academy o similar) antes de contratar nada. Alternativas baratas: plano de control gratuito (AKS/GKE) o k3s sobre una VM pequeña. |
| **Certificado wildcard para el multi-tenant por subdominio**: el `Ingress` necesita `*.dominio` y eso obliga a reto DNS-01 con acceso por API al proveedor de DNS | Medio | Elegir proveedor de DNS soportado por cert-manager antes de comprar el dominio; probar la emisión en el entorno `dev` del clúster, no directamente en producción. |
| **Persistencia de Mongo en el clúster**: un `rollout` mal hecho o un PVC mal configurado se lleva los datos por delante | Alto | Decidir pronto `StatefulSet`+PVC vs BD gestionada; en cualquier caso, backup de Mongo antes de cada release y probar el restore una vez. |
| **Imagen de MongoDB incompatible con kernels Linux 6.19+** ([SERVER-121912](https://jira.mongodb.org/browse/SERVER-121912)): `mongo:8` (8.0) y `mongo:latest` no arrancan en la máquina de desarrollo (kernel 7.0) | Medio | Usar `mongo:8.2`, que sí arranca (comprobado el 2026-10-10). Fijar esa versión en Compose (#11) y comprobar el kernel de los nodos del clúster antes de elegir la imagen en Fase 4. |
| Compartir frontend con Dario (backends distintos) | Medio | **Contrato OpenAPI** como verdad compartida; sincronizar cambios de front. |

## Decisiones (ADR-lite)
| # | Fecha | Decisión | Motivo |
|---|---|---|---|
| 1 | *planteamiento inicial* | Backend **NestJS + MongoDB** | **Acordado con la tutoría al plantear el TFG**, junto con el despliegue en Kubernetes (ADR 14); registrado en el repositorio el 2026-07-23. Alineado con las capas que pide la rúbrica (equivalente a Spring); Swagger/Jest/guards integrados. |
| 2 | 2026-07-23 | **Un repo propio** por alumno (monorepo `frontend/`+`backend/`) | Cada uno su versión del front + su backend. |
| 3 | 2026-07-23 | **Contract-first OpenAPI** | Front compartido / backends distintos; impresiona al tribunal. |
| 4 | 2026-07-23 | Config del asistente **versionada** en el repo | Portable al fork; misma experiencia en app nativa y VSCode. |
| 5 | 2026-07-23 | **SRS traído al repo** (`docs/SRS.md`) como fuente única | Estaba fuera del repo del TFG (`business/…`); es materia prima clave de la memoria y debe versionarse/viajar. |
| 6 | 2026-08-06 | Repo del TFG con **un único commit inicial**, sin arrastrar los 206 previos | El README documenta el punto de partida y el repo original sigue público: la trazabilidad se preserva por enlace. El historial de este repo queda así limpio y equivale al trabajo del TFG. |
| 7 | 2026-08-06 | **Declarar el trabajo previo** en el README en lugar de omitirlo | El historial es público y verificable: adelantarse convierte un problema de credibilidad en un argumento de arquitectura (Clean Architecture ⇒ migración acotada a `infrastructure/`). |
| 8 | 2026-08-06 | **Abandonar el remote `DaviDevs-org`** en esta carpeta | El repo compartido con Dario no se seguirá actualizando; esta copia de trabajo pasa a ser exclusivamente del TFG. |
| 9 | 2026-08-06 | **Calendario comprimido: desarrollo cerrado en dic-2026** (v1.0 el 22 dic) en lugar de abr-2027 | Decisión del alumno. Memoria en enero y defensa en convocatoria oficial. |
| 10 | 2026-08-06 | **Modernizar Angular en Fase 2** (última versión estable + signals, nuevo control de flujo, `inject()`) | Compensación en trabajo nuevo por partir de una app preexistente: al terminar, ninguna de las dos mitades queda en su estado original. |
| 11 | 2026-08-06 | **GitHub Flow estricto**, con la regla elevada a `CLAUDE.md` | Vivía solo en `tfg-spec.md` (carga bajo demanda) y por eso se commiteó directo a `main` el 6-ago. Ramas `add-x`/`fix-x` **sin prefijo `feature/`**, según el ejemplo del enunciado §2.4.1. |
| 12 | 2026-08-14 | **No construir marketplace ni pagos online**; el producto se posiciona como canal propio del negocio | Conclusión del estado del arte: un marketplace contradice la tesis del producto (el negocio deja de ser dueño de su cliente) y los pagos añaden pasarela, conciliación y responsabilidad económica que el calendario de dic-2026 no soporta. |
| 13 | 2026-08-14 | **Recordatorio SMS previo a la cita** como mejora candidata de la Fase 5 (hoy solo se notifica confirmación y cancelación) | El estado del arte sitúa la secuencia confirmación + recordatorio en reducciones del 25-40 % de ausencias. Sujeta al coste por SMS: se evaluará antes de comprometerla. |
| 14 | *planteamiento inicial* | **Despliegue en la nube con Kubernetes** (optativa de 2 pts), descartadas VM IaaS (0.5), BD gestionada (1) y PaaS (1). Compose queda como entorno de desarrollo local | **No es una decisión tomada durante el desarrollo: forma parte del alcance pactado con la tutoría al plantear el TFG**, junto con el backend propio (ADR 1) y el resto del stack. Se registra aquí el 2026-09-01 porque hasta entonces no estaba escrita en ningún documento del repositorio. Razones del acuerdo: es la opción de despliegue con más peso en la rúbrica abordable en solitario y encaja con el producto multi-tenant (Ingress con host wildcard, escalado horizontal del mismo binario). El total de optativas queda en **6 pts** sobre el mínimo de 3. |
| 15 | 2026-09-08 | **El clúster debe estar operativo en Fase 4**, aunque el enunciado sitúe K8s en Fase 5 | La release 0.2 tiene que quedar desplegada en un entorno distinto del de desarrollo (enunciado §6.1): si la plataforma elegida es Kubernetes, ese entorno **es** el clúster. En Fase 5 queda solo automatizar el despliegue y endurecerlo. |
| 16 | 2026-09-30 | **Adopción de APIs modernas de Angular (signals, nuevo control de flujo, `inject()`) movida a la Fase 3**; en la Fase 2 queda solo la subida de versión | La cadena crítica es el backend: sin él no arranca la v0.1. La modernización no bloquea a nadie y se puede hacer en paralelo con la paridad funcional. |
| 17 | 2026-10-02 | **Backend con las herramientas por defecto de NestJS 12**: Node 24, ESM, **Vitest + Supertest** en lugar de Jest y **oxlint** en lugar de ESLint | Es lo que genera la versión actual del framework y funciona sin configuración extra; Jest con ESM exige soporte experimental o volver a CommonJS. Vitest mantiene la API de Jest y el enunciado admite herramientas similares. El frontend sigue en Node 20 hasta su subida de versión (#3). |
| 18 | 2026-11-23 | **Angular sube a la 21 y no a la 22 (última estable)** hasta retirar Firebase en la Fase 3 | `@angular/fire` (toda la capa `infrastructure/firebase/`) solo soporta hasta Angular 21 (peer `@angular/core ^21.2`). Forzar la 22 con `--legacy-peer-deps` arriesgaba roturas en auth/Firestore/Storage que no se pueden probar sin Firebase real. La 22 es un bump casi gratis una vez sustituido por `infrastructure/http/`. Para ser compatible con `@angular/fire` 21 también se subió `firebase` a la 12. El frontend pasa a Node 24 (misma versión que el backend). |
| 19 | 2026-12-16 | **La disponibilidad y la reserva pasan al servidor**: `GET /api/v1/availability` implementa las estrategias global y por profesional, y `POST /api/v1/appointments` revalida la disponibilidad antes de guardar. En el front, las estrategias de reserva se sustituyen por un puerto `AvailabilityRepository` con su adaptador HTTP | Que el algoritmo y las escrituras vivieran en el navegador era una consecuencia de no tener servidor con Firebase, y es el origen de las citas huérfanas y del riesgo de doble reserva. Mantenerlo en los dos lados duplicaría el algoritmo. El argumento de que `domain/` y `application/` no se tocan sigue valiendo para los CRUD; en la reserva, el cambio de `application/` es deliberado. |
| 20 | 2026-12-16 | **Reserva en una transacción de MongoDB con un punto de choque**: la transacción crea la cita y sus huecos, y escribe un contador en el documento del profesional (o del negocio, con agenda global). Mongo funciona como *replica set* de un nodo en Compose y con `MongoMemoryReplSet` en las pruebas. Descartado: partir los huecos en bloques fijos con índice único | La transacción da atomicidad (no quedan citas a medias), pero con aislamiento por *snapshot* dos reservas que insertan documentos distintos no chocan. Al escribir las dos el mismo documento, Mongo aborta una, el driver la reintenta y en el reintento ve la primera reserva (409). Los bloques fijos cambiarían el modelo de datos y obligarían a duraciones múltiplo del bloque. El coste, serializar las reservas de un mismo profesional, es despreciable con el volumen de una peluquería. |
| 21 | 2026-12-16 | **Sin SSR**: la imagen sirve la SPA compilada desde Nest (`ServeStaticModule`) | El enunciado §5.4 pide una única imagen con Angular como recurso estático del backend. Conservar el SSR exigiría un segundo servidor Node en el contenedor sin beneficio evaluable. |
| 22 | 2026-12-16 | **Imágenes como binario en una colección de MongoDB**, servidas por `GET /api/v1/images/{id}`; ni GridFS ni MinIO | El enunciado §5.1 pide las imágenes en la base de datos. GridFS solo hace falta por encima de 16 MB por fichero, y MinIO añadiría un servicio más en Compose y en el clúster. |
| 23 | 2026-12-16 | **TLS opcional por variable de entorno**: activo en Docker local (puerto 443, certificado autofirmado) y desactivado en Kubernetes | El enunciado pide HTTPS en el puerto 443; en el clúster el TLS lo termina el Ingress con cert-manager, y cifrar dos veces no aporta nada. |
| 24 | 2026-12-16 | **Firebase se retira entero en la Fase 3**; lo que aún no se migra (galería, edición de horarios, lista de bloqueo, SMS) queda desactivado por *feature flags* en la v0.1 | Son funcionalidades intermedias y avanzadas (fases 4 y 5). Mantener dos backends a la vez complicaría la imagen y las pruebas, y retirar `@angular/fire` permite subir a Angular 22 (ADR 18). |
| 25 | 2026-12-16 | **Sin *refresh token* en la v0.1**: un JWT con caducidad razonable | Reduce la autenticación de la v0.1 a lo imprescindible; se añadirá si el uso real lo pide. |

## Índice de posts del blog (Medium, EN)
| Fecha | Título | URL | Release |
|---|---|---|---|
| 2026-09-08 | *Phase 1: defining the product and studying the competition* ([fuente](blog/2026-08-phase-1-scope-and-state-of-the-art.md)) | [Medium](https://medium.com/@alvarofuenteg/phase-1-defining-the-product-and-studying-the-competition-641178c6dedd) | Fase 1 |
| 2026-12-16 | *Phase 2: a monorepo, a first backend slice and a CI pipeline* ([fuente](blog/2026-12-phase-2-monorepo-backend-and-ci.md)) | [Medium](https://medium.com/@alvarofuenteg/phase-2-a-monorepo-a-first-backend-slice-and-a-ci-pipeline-e8305bd82add) | Fase 2 |
| — | (pendiente: post de la Fase 3) | — | — |

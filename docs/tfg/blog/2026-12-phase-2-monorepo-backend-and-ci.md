<!-- DRAFT: not published yet. When it goes live on Medium, put the URL here, in the README (Seguimiento section)
     and in the blog index of docs/tfg/seguimiento.md. -->

# Phase 2: a monorepo, a first backend slice and a CI pipeline

*Second post in a series about my final-year project (TFG) at Universidad Rey Juan Carlos, where I am migrating a
booking system for hair salons from Firebase to my own NestJS + MongoDB backend. This one covers Phase 2: the
repository, the first slice of the new API, tests, CI and the Angular upgrade.*

## The plan and what actually happened

On paper Phase 2 was three weeks long, from 8 to 30 September. It took closer to fourteen. The first three weeks
produced documentation only, so on 30 September I wrote the backlog (twelve issues, each with acceptance criteria and
the rubric requirement it satisfies) and moved the target to 18 October. That date passed too.

I am not going to dress it up. The dates in this project are targets, and what gets assessed is the real record, so I
log the actual start and end of every phase and the reason for each deviation. The log for this phase shows a handful
of sessions of one to three hours spread over three months, around 22 hours in total. Phases 3 and 4 have already
gone past their target dates without starting, and the next post will have to deal with that.

What did get done is more than the dates suggest, so here it is.

## One repository, history intact

The first step was turning the repository into a monorepo: `frontend/` for the Angular application and `backend/` for
the new API. I moved the app with `git mv`, so the history follows the files, and settled on npm as the only package
manager. It is boring work, but everything after it (CI, Docker, the OpenAPI export) assumes this layout.

## A backend on the framework's defaults

NestJS 12 scaffolds a project with Node 24, ES modules, Vitest with Supertest and oxlint. I kept all of that instead
of going back to Jest and ESLint. Jest on ES modules needs experimental flags or a return to CommonJS, and Vitest
keeps the Jest API, so the cost of the change is close to zero. I recorded it as a decision in the project log
because "why not Jest?" is a question I expect to be asked.

The configuration is validated with Joi when the application starts, and `GET /api/v1/health` checks that MongoDB is
reachable. That endpoint looks trivial, but it is what Kubernetes will use for its probes in Phase 4.

## The first slice: services on MongoDB

One entity, end to end, to prove the architecture before multiplying it. The `services` resource follows the layers
the project is graded on: the controller never touches the repository, the business logic lives in the service, and
the repository is the only code that talks to MongoDB.

Every query carries the tenant, which arrives in an `X-Tenant-Id` header. The list is paginated (`page` and `size`,
10 by default, 50 at most, with a `hasMore` flag for the "show more" button), `GET /:id` returns 404 for anything that
belongs to another tenant, and `POST` answers 201 with a `Location` header after validating a nested DTO.

The tests are where most of the time went: 20 unit tests with a mocked repository and 24 integration and end-to-end
tests against `mongodb-memory-server`, including one that tries to read another tenant's services. If that leaks, it
is not a UI bug, it is one business seeing another's data, so that test matters more than the rest put together.

## The contract comes from the code

The API is documented with `@nestjs/swagger`, using the Nest CLI plugin so most of the schema is inferred from the
DTOs instead of repeated in decorators. `npm run openapi` writes `docs/api/openapi.json` without needing a database,
and in development the Swagger UI is served at `/api/v1/docs` and switched off in production. An end-to-end test
checks the document, so the contract cannot drift silently from the code. The front end is meant to depend on that
file and not on any backend.

## A MongoDB image that would not start

The backend has a multi-stage Dockerfile that runs as a non-root user with production dependencies only, and a
Compose file that starts it next to MongoDB with a named volume and a health check.

The surprise was the database. `mongo:8` and `mongo:latest` refuse to start on my machine, which runs a Linux 7.0
kernel; MongoDB tracks it as SERVER-121912 and it affects kernels from 6.19 on. `mongo:8.2` does start, so Compose
pins that version. It goes into the risk log too: before choosing a database image for the cluster in Phase 4, I
need to check which kernel the nodes run.

## Linting, tests and CI

The front end started with around 260 existing lint violations, 96 of them `console` calls and 48 `any`. Fixing them first would have
eaten the phase, and enabling the rules without a baseline would have meant a permanently red build. I enabled
angular-eslint with `any` and `console` banned, and recorded the existing violations in a suppressions file that can
only shrink. New code is held to the rule from day one; old code gets paid down as it is touched.

The front end now runs Karma with headless Chrome. There are 15 tests so far (a use case, a component, the time
utilities and the `Email` value object), which is a start and not coverage. GitHub Actions runs back end and front end
as separate jobs on every pull request to `main`: lint, tests and build for each, with the npm cache. The build badge
is at the top of the README.

## Angular 19 to 21, and why not 22

The upgrade went one major version at a time, 19 to 20 to 21, reviewing each round of automatic migrations. The
templates were converted to the new built-in control flow by the migration itself, which was the part I expected to
hurt and did not.

I stopped at 21 even though 22 is the latest stable release. `@angular/fire`, which is the whole `infrastructure/firebase`
layer, only supports up to 21, and forcing 22 with `--legacy-peer-deps` would have risked breaking authentication,
Firestore and Storage in ways I cannot test without a real Firebase project. Once that layer is replaced by
`infrastructure/http`, going to 22 should be nearly free. That is one more argument for the architecture, and another
one I will only be able to confirm in Phase 3.

The new angular-eslint release brought a `prefer-inject` rule that flagged 51 constructor injections across 39
files. I added them to the baseline, which means the linter now lists exactly what has to move to `inject()` in
Phase 3.

## Did only the infrastructure layer have to change?

In the last post I said the next one would cover whatever turned out to be wrong with that assumption. I cannot answer
it yet, because I have not written `infrastructure/http`. What I did find, while checking the application before the
upgrade was merged, is a defect in the Firebase version.

Online booking does not complete in the development environment. The Firestore security rules reject an anonymous
user creating the reserved slots, and every booking needs at least one. The last slot saved there is dated 30
September. It is not caused by the code: it fails the same way before and after the Angular upgrade. The rules live
only in the Firebase console, so they were never versioned. I have not tested whether the appointment itself is also
rejected, because testing it would send a real SMS.

It also exposes a design weakness. The browser creates the appointment and its slots as separate writes, so any
failure in between leaves an orphaned appointment, and nothing prevents two clients from taking the same slot. I am
not going to fix the rules for a database that is about to be replaced. The new
backend will create the appointment and its slots in a single transaction, validated on the server. So the first
thing the migration changes is not a refactor, it is a bug.

## Next

Phase 3 is the first version on the new backend: appointments and the availability algorithm with its Strategy
pattern, authentication with JWT and the three roles, and the switch from `infrastructure/firebase` to
`infrastructure/http`, with signals and `inject()` adopted in parallel. 

The repository, with the OpenAPI contract in `docs/api/`, is at
[codeurjc-students/2026-daviweb-alvaro](https://github.com/codeurjc-students/2026-daviweb-alvaro).

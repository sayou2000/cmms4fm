# CLAUDE.md

Working notes for this repository. Read before changing build, deployment or auth code.

Design documentation for individual subsystems lives in [`docs/`](docs/README.md):
[`docs/reporting.md`](docs/reporting.md) for the `rpt_*` reporting views, saved list views and
filtered exports — read it before changing anything under `controller/analytics/`, the `rpt_*`
views, or the CSV export; [`docs/terminology-de.md`](docs/terminology-de.md) for the partly
finished German wording migration, before editing `de.ts`; [`docs/TECHNICAL_DEBT_REMEDIATION.md`](docs/TECHNICAL_DEBT_REMEDIATION.md) for the frontend dependency backlog — read it before any dependency upgrade, it records how deep each package sits and which one blocks React 18;
[`docs/custom-field-categories.md`](docs/custom-field-categories.md) for custom fields bound to
asset categories — read it before touching `CustomFieldValueService`, which deliberately
*discards* a value for the wrong category instead of refusing the request, and before deciding
anything about `mobile/`;
[`docs/ki-meldungs-triage.md`](docs/ki-meldungs-triage.md) for the asset suggestion on incoming
requests — read it before touching anything under `service/triage/`, and before assuming the
workflow engine can carry out what a matcher decided, because it cannot;
[`docs/workflow-engine-konzept.md`](docs/workflow-engine-konzept.md) for the rule automation —
read it before touching `Workflow*` or publishing a domain event from a service, because it
records why an async listener cannot persist a `CompanyAudit` entity without setting the company
by hand, why a field diff in `AssetService.update` misses every status change, and why the rule
editor asks the server what exists instead of keeping its own lists;
[`docs/automation-engine.md`](docs/automation-engine.md) is its working companion — read it
before touching `automation/capture/**` or adding a trigger, because it records that field
changes are captured from Hibernate's own dirty-property set rather than from per-service publish
points, that a rule's own writes are therefore announced back to it and only `CascadeContext`
keeps that from looping, and that one transaction may announce at most
`AUTOMATION_MAX_CHANGES_PER_TRANSACTION` changed rows before the rest is dropped with a warning;
[`docs/domaenen-events.md`](docs/domaenen-events.md) for the domain events and the after-commit
fan-out — read it before publishing a domain event, before adding a notification, mail or webhook
to a service method, and before moving anything else out of a core transaction, because it
records that a publish outside a transaction is silently dropped by every `AFTER_COMMIT`
listener, that the fan-out must not sit behind `AUTOMATION_ENABLED` while the rule engine does,
and where the line runs between an outgoing side effect (moved out) and a domain write (kept in,
until Case E1 gives at-least-once delivery);
[`docs/mcp-server-konzept.md`](docs/mcp-server-konzept.md) plus [`mcp/README.md`](mcp/README.md)
for the MCP server — read them before touching `mcp/`, the `/mcp` nginx route or anything about
`x-api-key`, because they record why tool names cannot come from `operationId`, why read/write
cannot be derived from the HTTP method in this API, and that the whole thing is dead without
`SELF_HOSTED_UNLOCK_PREMIUM=true`.

## What this is

A fork of **Atlas CMMS** (upstream: `Grashjs/cmms`, renamed from `atlas-cmms`), a maintenance management
system, adapted for self-hosting in an FM-IT consulting context.

**This is a private learning instance, not a product and not a customer deployment.** It
exists to work out which FM functions, features and processes the market actually needs, by
using them rather than by speculating about them. That purpose decides most trade-offs here:
being current enough that new capability works matters, production hardening does not.

Licensed **AGPL-3.0**: serving a modified version over a network obliges us to offer the
corresponding source, including our changes. This repository being public satisfies that, and
it has to stay public for as long as the instance is reachable. **This repository is public.
Never commit hostnames, IP addresses, database credentials, container UUIDs or customer names.**

**Contributing changes back upstream is deliberately not the plan.** Several changes here would
be good candidates — the Vite migration, the type-check wiring, a locale-independent fix for
the template tests — and an earlier version of this file said improvements were meant to go
back out. They are not. The owner is a product manager, not a developer, and upstreaming means
taking on review cycles and a maintainer relationship for a side project. The cost of that is
carrying the divergence instead, which is what the Upstream section below is for. Do not
propose upstream PRs as a next step; keep improvements local and keep the divergence table
accurate, which is the cheaper half of the same bargain.

## Stack

| Part | Tech | Port | Image |
|---|---|---|---|
| `api/` | Spring Boot 3.2.3, Java 17, Liquibase, Quartz, Envers | 8080 | `cmms4fm-api` |
| `frontend/` | React 17 + Vite, served by nginx | 3000 | `cmms4fm-frontend` |
| `docker/nginx/` | Single-domain reverse proxy | 80 | `cmms4fm-nginx` |
| `mcp/` | MCP server (TypeScript, Node 22) over the REST API | 8081 | `cmms4fm-mcp` |
| — | PostgreSQL 16 | 5432 | upstream |
| — | MinIO (attachments) | 9000 | upstream |
| `mobile/` | React Native app (Expo 53 / RN 0.79) | — | not built here, **unmodified upstream** |

The nginx service is the **only** publicly reachable one. It routes `/` → frontend,
`/api/` → api, `/storage/` → minio, `/mcp` → mcp. Single domain, so no CORS and one certificate.

## Commands

```bash
# API tests (~3 min in CI)
cd api && mvn -B test -DargLine="--add-opens java.base/java.lang=ALL-UNNAMED"

# API package
cd api && mvn clean package -DskipTests

# Frontend
cd frontend && npm install --legacy-peer-deps && npm run build   # vite build, ~1 min
cd frontend && npm run lint
cd frontend && npm start                                       # vite dev server on 3000

# MCP server (compiles with strict tsc, then runs the suite; ~2 s)
cd mcp && npm ci && npm test
```

**`mvn compile` is not a check.** Without `clean` the compiler plugin's incremental pass can
leave an edited file untranslated and still exit 0 — a type error that fails CI looks green
locally. The image build runs `mvn clean package -DskipTests`; use that, or nothing.

**The template tests fail locally on a machine whose system locale is not English, and that
is the machine's fault, not the code's.** `AbstractTemplateTest` renders with
`Locale.ENGLISH`, but there is no `mailMessages_en.properties` — only the base bundle. Java's
`ResourceBundle` fills that gap by falling back to the *JVM default locale* before it falls
back to the base bundle, so on a German workstation twenty of the thirty-four tests in
`MainLayoutConsumerTemplatesTest` (16 of 18), `MainLayoutTemplateTest` (2 of 8) and
`WorkOrderReportTemplateTest` (2 of 8) render German text and fail their first
`assertTrue(html.contains(...))`. CI runs in English and is green. They all fail identically and
at the first assertion, which makes them look like one broken shared fragment — they are not.
Run them with `-Duser.language=en -Duser.country=US` to see them pass, or ignore exactly those
twenty. (This said "eighteen" until 2026-09-06; the measured number is twenty. If a change makes
it twenty-one, that one is yours.) Making them locale-independent would mean
`setFallbackToSystemLocale(false)` on the message source, which is upstream's file and a good
candidate to contribute back.

**Local Maven tests need a JDK 17 to 21 — JDK 25 does not compile this project at all.**
`lombok.version` is pinned to 1.18.30 in `pom.xml`, which predates JDK 23; on JDK 25 the
annotation processor dies during `compile` with
`ExceptionInInitializerError: com.sun.tools.javac.code.TypeTag :: UNKNOWN`, before a single test
runs. An earlier note here claimed the full suite runs on JDK 25 — measured on 2026-09-06, it
does not, and the only JDK installed on the development machine is 25. Point `JAVA_HOME` at a 17
(what CI uses) or bump Lombok; CI is unaffected either way. Once it compiles, the seven
`*IntegrationTest` classes still error, and only because Testcontainers needs a running Docker.

**The frontend build type-checks again, and `mvn compile`'s lesson applies here too.**
`npm run build` is `tsc --noEmit && vite build`: Vite itself never looks at types — esbuild
strips them — so the compiler runs in front of it and a type error stops the build before the
bundler starts. `npm run typecheck` runs the same check alone.

This was broken for a long time and worth knowing about, because the failure mode was silent.
TypeScript 4.7.3 could not *parse* the i18next type definitions and died with 88 syntax errors
inside `node_modules` before reaching `src/` — so an empty error list for `src/` meant the
check had not run, not that it passed. TypeScript 5.9.3 reads them fine. Turning the check
back on surfaced 34 real errors that had accumulated behind it; they are fixed, and the wiring
was verified by planting a type error and confirming the build fails with exit 2 without Vite
running.

## Deployment

Images are built in CI (`.github/workflows/deploy.yml`) and pulled by Coolify. The full story —
pipeline, rollback via `IMAGE_TAG=sha-<full commit sha>`, the tests workflow, deploy timings and
the slow deploys since 2026-09-05, and the Coolify behaviour each rule below was learned from — is
in [`docs/deployment.md`](docs/deployment.md). Read it before touching `docker-compose.yml`, a
`Dockerfile`, `docker/` or `.github/workflows/`. Rules that hold regardless:

- **Never build on the deployment server** — the frontend build freezes a shared host.
- **No file bind mounts**: Coolify rewrites relative paths and Docker creates a *directory* for a
  missing source file. Directory mounts are fine. This is why the nginx config is baked in.
- **No `ports:` entries**, and **never hardcode container names** (`container_name` is ignored;
  resolve via `docker ps`).
- **Keep `frontend/docker-entrypoint.sh`**: Coolify drops empty env values and it fills them.
- **Set the domain on `nginx` only**; `PUBLIC_SERVER_URL` must match it exactly (`https://`, no
  trailing slash).
- **When bumping Vite, read its `engines` and check the frontend `Dockerfile`'s `FROM`** — npm only
  warns on a mismatch, so it fails in CI and nowhere else.
- **Route anything risky — an upstream sync above all — through a branch and PR**: CI on JDK 17 is
  the authority for the backend.

## Conventions

- `.gitattributes` pins `*.sh`, `Dockerfile`, `*.conf` and `.env.example` to **LF**.
  Development happens on Windows and these files run inside Linux containers; a CRLF
  shebang or a stray `\r` in a config value breaks the container at runtime, not at build
  time. When adding a shell script, verify it byte-wise, not just by eyeballing output —
  command substitution strips trailing whitespace and will hide the problem.
- Alpine images use `ash`. No `$'\r'`, no bashisms in entrypoints.
- Commit messages: what broke and why, not just what changed.

### `PATCH` replaces the record — it does not merge

Every entity mapper is a MapStruct update method (`X updateX(@MappingTarget X entity, XPatchDTO
dto)`), and **1 of 58 sets `nullValuePropertyMappingStrategy = IGNORE`** — `SavedViewMapper`,
which this fork added. MapStruct's default is `SET_TO_NULL`, so a field absent from the request
body is written as `null`, and an absent primitive as `0` or `false`. 46 of the 69 `PATCH`
operations take an `XPatchDTO` and behave this way; the other 23 have purpose-built bodies
(`WorkOrderChangeStatusDTO`) or none and do what their name says.

The web frontend never trips over it because its edit forms always post the complete object.
Anything else — an API client, an agent, a script — sends what the verb implies and destroys
the rest of the record. Where a column is `@NotNull` (`Part.name` is) the write fails instead,
with an error that names the constraint and not the cause, which is how this was found: an
agent trying to set a part's quantity kept failing and could not say why.

So: **read the record, change the field, send everything back.** Where a purpose-built endpoint
exists, prefer it — `POST /parts/{id}/restock` adds to stock and records the movement, while
`PATCH /parts/{id}` sets the level and, if used partially, empties the part.

Making the mappers `IGNORE` by default would fix it at the root and is a one-line
`@MapperConfig`. It is also 57 upstream files' behaviour changing at once, which needs a test
pass this instance does not have — so it is written down rather than done. If it is ever
attempted, the `PATCH` semantics of every endpoint change with it.

### Adding a list filter

Before adding or changing a list filter (`SearchCriteria`, `SpecificationBuilder`, a
`/<entity>/search` endpoint, a filter UI or a debounced search input) use the `list-filters`
skill. Enums are stored as ordinals and controllers AND in their own filter fields; both have
already produced filters that silently return nothing.

## Security posture

Upstream targets a hosted multi-tenant product where public signup is a feature. For a
private single-tenant instance that default is wrong. Changes made here:

- **`UserService.signup` always requires an invitation** to join an existing organization.
  Upstream gated that check behind `enableInvitationViaEmail`, turning a mail-delivery
  setting into an authorization one: with mail off, a `POST /auth/signup` carrying
  `{"role":{"id":N}}` joined the organization owning role N *with that role*. Role ids are
  sequential and id 1 is the super-admin role, which is company-bound — so the most
  damaging path was also the cleanest one. `invite()` persists the invitation before it
  checks the mail flag, so invitations still work with mail disabled.
- **nginx returns 403** for `/api/auth/signup` and `/api/demo/generate-account`. This is
  now redundancy, not the primary control. To onboard someone, comment the signup line out
  for the duration — the backend holds the door on its own.
- `ALLOWED_ORGANIZATION_ADMINS` restricts who may create a *new* organization. Empty means
  anyone.

### "Wrong credentials" used to mean anything at all

For minutes after every deploy the login form claimed the password was wrong. Three layers
each turned "the api is not ready" into an authentication verdict, and all three are fixed —
if a login failure ever looks implausible again, re-check them in this order:

- nginx and the frontend are static and serve the login form within milliseconds. The api
  needs Liquibase, Hibernate and Quartz — tens of seconds. `depends_on` alone waits for the
  container to *start*, not to be *ready*, so the api could also outrun postgres. Postgres now
  has a `pg_isready` healthcheck the api waits on, and the api has one on
  `/actuator/health/readiness`.
- `UserService.signin` caught `AuthenticationException` and answered 403 "Invalid
  credentials". `InternalAuthenticationServiceException` extends it, and Spring wraps
  *anything* that fails while loading the user in it — including an unreachable database. It
  is now caught first and answers 503.
- `utils/api.ts` threw away the HTTP status, and `LoginJWT` mapped every rejection to
  `wrong_credentials`. The status now travels on `ApiError`; use `isServerUnavailable(err)`
  rather than assuming a failed call means the user got something wrong.

Healthcheck note: probe `/actuator/health/readiness`, never plain `/actuator/health`. The
aggregate includes the mail indicator, which defaults to on (`ENABLE_MAIL_HEALTH_CHECK`) and
reports DOWN without SMTP configured — a probe on it never turns green. The readiness group
is pinned to `readinessState,db` in `application.yml` for exactly this reason.

### Known upstream issue: the default super admin

`ApplicationInitializer` creates `superadmin@test.com` with the hardcoded password
`pls_change_me` on first start. Both values are in the public upstream source, and
`/auth/signin` is not covered by the nginx block — no exploit needed, just the login form.

**Status: mitigated in the database, not in code.** The account on the deployed instance is
disabled (`enabled = false`), which is the correct mitigation — `CustomUserDetail.isEnabled()`
is checked during authentication, so it cannot log in, and the account still exists so the
initializer leaves it alone. Replacing the password hash is a useful second lock. But the fix
lives in the data, not the source: **any environment that starts against a fresh or restored
pre-mitigation database is vulnerable again from the first boot**, silently and with no log
line saying so. Re-check after every restore, every new environment and every database reset:

```sql
SELECT id, email, enabled FROM users WHERE email = 'superadmin@test.com';
-- expected: enabled = false. If it is true, or the row is missing, act.
```

**Do not delete this account.** The recreation guard is not "does this email exist" but
`userService.findByCompany(<super-admin company>).isEmpty()` — the initializer recreates the
account with the default password whenever the super-admin role's company has no users at all.
Two consequences: deleting the account brings it straight back with `pls_change_me`, and if
another user happens to sit in that company, deleting it does *not* bring it back and the
instance is left with no super admin at all.

**The code-level fix is in.** `getSuperAdminSignupRequest` no longer hardcodes
`pls_change_me`; it generates a random password and logs it once at WARN. Logging it is
deliberate — without it a fresh instance has no way in at all — but it means the credential
appears in the boot log of the very first start and nowhere else. A fresh database is
therefore no longer reachable from the public source, and the instruction above still applies
to whoever reads that log: sign in once, change it, disable the account, do not delete it.

`dev-docs/SuperAdmin password update guide.md` describes signing in with the default password
in order to change it. That path does not work while the account is disabled, which is intended.

### Self-hosting premium unlock

Upstream gates API access (`x-api-key`), webhooks, workflows, CSV import and the usage
limits (assets, work orders, users, ...) behind two stacked checks: the company's
`SubscriptionPlan` features *and* a `LicenseEntitlement` that `LicenseService` validates
against `api.keygen.sh`. For a private single-tenant instance that is both a paywall
around AGPL source we already have and a hard dependency on a third party.

**Setting the variable in Coolify is not enough on its own, and the failure is silent.** The
`api` service in `docker-compose.yml` enumerates its environment explicitly, so a variable that
no `${...}` in that block references never reaches the container — the application falls back to
its own default and nothing in any log says why. `SELF_HOSTED_UNLOCK_PREMIUM`,
`AUTOMATION_ENABLED` and `TRIAGE_ENABLED` are listed there now; **any further switch has to be
added in both places**, the application's `application.yml` and that block.

`SELF_HOSTED_UNLOCK_PREMIUM=true` (default `false`) opens both gates without any outbound
call:

- `LicenseService.getLicensingState()` short-circuits to a fully-entitled state (every
  `LicenseEntitlement`, `usersCount = MAX`) — this covers `hasEntitlement(...)` and every
  `checkUsageBasedLimit(...)` across the services.
- `ApplicationInitializer` grants the **FREE** plan all `PlanFeatures` on boot. Every
  company defaults to FREE ([`SubscriptionService`](api/src/main/java/com/grash/service/SubscriptionService.java)),
  so this unlocks the plan-gated half of the checks instance-wide.

Both halves are required together — the `x-api-key` path checks license `AND` plan in
`ApiKeyAuthFilter` and `ApiKeyService.create`. The asset/work-order REST endpoints
themselves are **not** license-gated; only `ROLE_CLIENT` + the create permission. So a
plain JWT login (`/auth/signin`) can already create assets without this flag — the flag is
for the convenient long-lived API-key path and the rest of the premium surface.

Leave it `false` on any hosted/multi-tenant deployment; it removes the paywall the
upstream billing model relies on. **Caveat:** the FREE-plan change is persisted, so turning
the flag back off does not re-lock FREE — reset its feature set by hand if you need
upstream FREE behaviour again. When syncing upstream, re-check `LicenseService`,
`ApplicationInitializer` and `ApiKeyAuthFilter`, since our changes live there.

## Open items

Known defects and deferred work are in [`docs/open-items.md`](docs/open-items.md) — read it
before working on healthchecks or deploy speed, the `mcp` service's startup, parts and stock
(`restock`), MCP access control, or work-order search permissions. One entry is a prohibition:
**one API key serves every MCP client, so never switch any client to a writing profile before
that is fixed.**

## Upstream

`dev-docs/` holds upstream documentation (TLS, LDAP, disabling users, running SQL,
backups). It describes the upstream deployment model, not ours — treat compose snippets
there as illustrative.

**The upstream repository was renamed** from `Grashjs/atlas-cmms` to `Grashjs/cmms`; the old
path 404s. The remote is configured as `upstream`, so `git fetch upstream` works.

### Keeping in step with upstream

Sync monthly, or before starting anything larger, with the `upstream-sync` skill. The rationale,
the calibration from earlier syncs and the **divergence table** — every file where this fork
differs from upstream and how a merge must treat it — are in
[`docs/upstream-divergence.md`](docs/upstream-divergence.md). **Before editing an upstream file
under `api/` or `frontend/`, check whether it has a row there**: several fork fixes look like
trivial take-theirs merges and silently come back as bugs. Rules that always hold:

- Sync on a branch with a PR, and merge it with **"Create a merge commit" — never squash or
  rebase a sync**.
- "Both, not either": when upstream changes something next to a fork change, usually keep both.
- Keep `frontend/docker-entrypoint.sh`; upstream's inlined `CMD` crash-loops behind Coolify.
- Add a divergence-table row for every new departure from upstream, in the same change.

# Keeping in step with upstream

Moved out of the root `CLAUDE.md` on 2026-11-21 so it loads only when needed; the root file keeps the rules that must always hold and points here.


**Upstream is alive and fast: roughly eleven commits a day.** In the three weeks between the
fork (2026-08-02) and the first sync (2026-08-26) it produced 264 of them. This is drift, not
a backlog that sits still, so the interval is the whole game — the work per sync grows faster
than the time between them, because changes start landing on top of each other.

**Sync monthly, or before starting anything larger.** The whole routine — analysis, standing conflict
resolutions, local checks, deploy watch, aftercare — is the `upstream-sync` skill in
`.claude/skills/upstream-sync/`; its scripts are runnable by hand too. In short, cheapest first:

1. **Try GitHub's "Sync fork" button** on the repository page. It only handles the trivial
   case and refuses when there are conflicts — but when it works there is nothing else to do.
   The more often you sync, the more often it is enough.
2. **Otherwise do it locally**, on a branch, with a pull request:
   ```bash
   git fetch upstream
   git checkout -b chore/upstream-sync main
   git merge upstream/main        # resolve, then push and open a PR against main
   ```
   The branch-and-PR detour is not ceremony: CI on JDK 17 is what catches a bad resolution,
   and it caught one on the first sync.
3. **Merge the PR with "Create a merge commit".** Never squash and never rebase a sync — that
   discards the merge base, and the next `git merge upstream/main` will present all of
   upstream's commits again, conflicts and all, against code you already have.

**What the first sync actually cost, as a calibration point:** 264 commits, of which 394 files
merged cleanly and 25 needed a decision. One real mistake got through to CI (see
`AssetServiceTest` in the table below). Roughly a working afternoon, most of it diagnosis
rather than merging.

**The recurring shape is "both, not either".** Upstream adds something next to a place this
fork already changed, and the answer is usually to keep both rather than pick a winner — their
refresh-token return value *and* our 503 handling, their sanitisation *and* our category
binding. Reflexively taking one side is how a fix gets silently dropped.

**Where upstream had already solved our problem, take theirs.** It happened three times on the
first sync, and each time adopting their version shrank the divergence permanently. The one
exception worth stating: the frontend `CMD`. Upstream inlines `runtime-env-cra && nginx`, which
is exactly what crash-loops behind Coolify — `docker-entrypoint.sh` has to stay.

**Upstream modernises the backend and not the frontend.** That asymmetry decides what is worth
doing here. Backend dependency currency arrives for free by syncing: the first sync brought
Liquibase 5, Thymeleaf 6, JWT 0.13 and google-cloud-storage 2.64, and dropped `firebase`,
`axios` and `jsonwebtoken` from the frontend, which cleared one critical and six high findings
without a single risky upgrade. Their frontend, meanwhile, has not moved: still React 17.0.2,
MUI 5.8.2, TypeScript 4.7.3 and `react-scripts`.

**So think twice before moving further ahead of them there.** This fork is already off CRA and
on TypeScript 5.9, and that divergence is small and paid for. React 18/19 or a MUI major would
be neither: upstream is active in `frontend/`, and every future sync would land on code written
against React 17 and MUI 5. For an instance whose purpose is finding out which features matter,
having upstream's features is worth more than having React 19.

**Keeping own changes cheap.** A file only this fork has can never conflict. Where a change can
live in a new file rather than inside an upstream one, that is worth a little awkwardness — it
is the difference between paying for it once and paying at every sync.

When syncing upstream changes, re-check the files we have diverged in. This list is what a
merge has to walk, so keep it accurate — a wrong entry wastes time, a missing one gets a
fix silently overwritten:

| Area | Files |
|---|---|
| Signup hardening | `UserService.signup`: joining an organization always needs an invitation (406), not only when invitation mails are on. Upstream's super-admin check behind it (403, since 2026-09) is therefore unreachable here and kept only to shrink the diff. **Also `UserServiceTest`**: upstream's `superAdminRole_withoutInvitationEmailOrInvitation_throwsForbidden` is adapted to expect the 406 - when upstream edits that test, re-apply |
| Default super admin password | `ApplicationInitializer.getSuperAdminSignupRequest` |
| Premium unlock | `LicenseService`, `ApplicationInitializer`, `application.yml` |
| Category-bound custom fields | `CustomField`, `CustomFieldService`, `CustomFieldValueService`, `CustomFieldRepository`, `AssetService.setAssetCustomFields`. **Also `AssetServiceTest`**: `AssetService` calls the *seven*-argument `setCustomFields` because it passes the category id, while upstream's tests stub the six-argument overload. Mockito's strict stubs then reject the call and the surrounding verifies fail with it. When upstream touches that test, re-add the seventh `any()` — the test is right about their code and wrong about ours |
| Vendor/customer custom fields | `Settings/Features/Contractors/CustomFields.tsx` and `Settings/Features/Vendors/CustomFields.tsx` pass the `CustomFieldEntityType` **the other way round from upstream**, which has the two swapped: fields created under the customers tile were stored as `VENDOR` and appeared on vendors. The forms (`VendorsAndCustomers/Customers.tsx`, `Vendors.tsx`) are the authority on which type belongs where. A sync that touches these one-line files will look like a trivial take-theirs and reintroduce the bug |
| Category description in `CategoryMiniDTO` | `CategoryMiniDTO` carries `description`, and the asset detail view plus the category select render it. Upstream's mini DTO is id and name only; a sync taking theirs makes the field vanish from every category dropdown without breaking anything visibly |
| Error handling in auth | `UserService.signin` and `LdapService.signinLdap` each keep a `catch (InternalAuthenticationServiceException)` returning 503 **in front of** the `AuthenticationException` catch. Upstream returns a refresh-token pair from the same method, so a sync usually conflicts here — the answer is both, their return plus our catch. **The catch depends on `CustomUserDetailsService.loadUserByUsername` throwing `UsernameNotFoundException` for an unknown email**: any other exception gets wrapped as internal and answers 503, which told an attacker which addresses have an account (fixed 2026-09-29; upstream still uses `whoami(...).get()` there, so a sync that takes theirs brings it back) |
| Work order → purchase order | `PurchaseOrder`, `PurchaseOrderService`, `PurchaseOrderController`, `PurchaseOrderRepository` |
| Light sidebar | `layouts/ExtendedSidebarLayout/Sidebar/**`, `theme/schemes/*.ts` |
| Sidebar order and labels | `Sidebar/SidebarMenu/items.ts` (order, no two-child dropdowns, `activePath`), `SidebarMenu/index.tsx`, `i18n/translations/de.ts` |
| Build stamp | Sidebar shows "Stand <commit date> · <sha>" (`Sidebar/BuildInfo.tsx`, new; `Sidebar/index.tsx` renders it under the footer and adds its height to `padding-bottom`). CI passes `GIT_SHA`, `GIT_COMMIT_TIME`, `GIT_REPO` as build args (`deploy.yml`); the frontend image writes them to a static `build-info.json`, the api image bakes them into `ENV` for `BuildInfoController` (new, `@Hidden`, so not an MCP tool). Baked in, so no `docker-compose.yml` entry. If frontend and api report different shas the stamp turns into a warning: a deploy that only half went through. A stamp reading "Lokaler Build" means the image was built outside CI |
| Branding | `components/LogoSign` (caption under the mark), `public/favicon*`, `public/static/images/logo/**`, `frontend/scripts/build-logo-assets.ps1`, `docs/logo_v3.png`, `docs/fav_fm_v2..png` |
| Reporting: column registry | `CsvFileGenerator` (work-order and asset writers now delegate), `utils/csv/**`, `CsvFileGeneratorTest` (constructs the generator instead of `@InjectMocks`) |
| Reporting: filtered export | `ExportController`, `AsyncExportService`, `WorkOrderService.findForExport`, `AssetService.findForExport`. `WorkOrderService.findForExport` calls `locationFilterService.expandLocationFilters` like upstream's list methods do (2026-11-21); without it the export holds fewer rows than the list it came from. **Frontend:** `hooks/useExport.ts` `isExportableColumn` also drops upstream's custom-field list columns (`customField_<id>`, 2026-12-10) from the column selection the Assets and Work Orders pages send; the backend registry has no key for them and rejects the whole export on one unknown key. If upstream ever exports custom fields, give them registry keys instead |
| Reporting: shared asset scoping | `AssetService.getSearchCriteria` (extracted out of `AssetController.search`) |
| Reporting: export headers | `messages.properties`, `messages_de_DE.properties` (appended keys) |
| Saved views | `SavedView*` (new files), `frontend` work-order and asset list pages, `hooks/useTableState.ts`, `hooks/useExport.ts` |
| Request triage | Almost all new files (`service/triage/**`, `event/**`, `RequestQualification*`, `AssetTriageRepository`, `frontend` `QualificationCard.tsx` + `slices/requestQualification.ts`), so a sync should not touch them. The exceptions are the ones to watch: **`RequestController`** carries one added line at the end of `onRequestCreation` — the published `RequestCreatedEvent` — and upstream edits that method; and `RequestDetails.tsx` renders `<QualificationCard>` above the approve buttons. `AssetRepository` is deliberately *not* involved: the triage query lives in its own repository interface so it cannot conflict |
| Rule automation (new engine) | `api/.../automation/**` and the `frontend` `Settings/Features/Automation/**`, `slices/automation.ts`, `models/owns/automation.ts` are all new, so a sync cannot touch them. Two edited files matter. **`AssetService`**: our earlier `EntityChangedEvent` publish in `dispatchAssetStatusChangeWebhook` is **gone again** — field changes now come from Hibernate, and publishing there too would run every rule twice; if a sync reintroduces it, delete it rather than merging it. `application.yml` carries the `automation.*` keys. On the frontend `router/app.tsx`, `Settings/Features/index.tsx`, `store/rootReducer.ts` plus the appended `en.ts`/`de.ts` keys each hold one added line or block. The one thing to re-check after a Hibernate or Spring upgrade is `automation/capture/ChangeListenerRegistrar`, which unwraps `SessionFactoryImpl` and calls `requireService(EventListenerRegistry)` — an API that has moved between Hibernate majors before. It runs in `@PostConstruct`, so a break fails the whole context and every integration test with it, which is the right way round |
| Domain events and fan-out (Case E2) | `api/.../event/fanout/**` and `automation/event/SemanticEventPublisher` are new, so a sync cannot touch them. Five upstream files were **emptied out**, and that is where a merge will land: `RequestService.approve` and `cancel`, `WorkOrderService.changeStatus` and the meter alarm each lost their webhook/notification/mail block and gained a publish; `PurchaseOrderController.respond` gained `@Transactional` plus a publish; The meter alarm moved: upstream shifted it from `ReadingController` into `ReadingService.processMeterTriggers` (2026-09-08), running inline before the save; this fork drops that method and `ReadingService.create`/`patch` publish `ReadingRecorded` after the save instead. Upstream's controller is taken as-is, so the next sync that edits `processMeterTriggers` lands as a conflict here, not silently. If upstream extends one of those blocks, the change belongs in the matching `event/fanout/` handler, **not** back into the service — merging it back reintroduces the pre-commit race the move removed, and the notification will then be sent twice. `AutomationMetaService.LIVE_SEMANTIC_TRIGGERS` names the five live pairs and has to stay in step with the publish points |
| File search and filters | `content/own/Files/index.tsx`, `content/own/Files/Filters/**` |
| File→asset/work-order links | `File` (`workOrders` join table), `FileShowDTO`, `FileMapper` |
| Build tooling (frontend) | **Upstream is still Create React App; this fork is not.** `frontend/vite.config.ts` (new), `frontend/index.html` (moved out of `public/`), `frontend/package.json` scripts, `src/config.ts` + `src/serviceWorker.ts` (`import.meta.env` instead of `process.env`), `src/vite-env.d.ts`. Deleted here: `config-overrides.js`, `src/react-app-env.d.ts`. An upstream change touching the build, `public/index.html` or `REACT_APP_*` needs translating, not merging |
| Container plumbing | frontend `Dockerfile` + `docker-entrypoint.sh`, `docker/nginx/**`, `docker-compose.yml` |
| MCP server | `mcp/**` is entirely new, so a sync cannot touch it. What it *reads* can change under it, and that is what to re-check: `springdoc` settings in `application.yml` (the document's group URL — `SPEC_GROUP` defaults to `atlas-cmms`), `ApiKeyAuthFilter` (the auth path it relies on), and the endpoints its curated tools name. A renamed or removed endpoint from the curated table fails `mcp/test/catalog.test.ts` rather than failing silently at runtime — refresh `mcp/test/fixtures/api-docs.json` from the running instance after a sync and run `npm test` in `mcp/` |
| Part references in multi-parts | `MultiPartsService.create`/`patch` resolve the requested part ids through `PartService.resolveRequestedParts` before the mapper and `setParts` them in. Upstream's version (2026-09-08) takes a `User` and does the permission checks in the service; the fork keeps that signature and derives the company from `user.getCompany()` rather than adding a parameter. A sync that takes upstream's method body drops the resolution, and multi-parts with parts fail again on detached entities |
| Old workflow engine | `WorkflowService.patchContents` (edit a rule in place instead of delete-and-recreate, keeping its id and `enabled`) and the `TITLE_CONTAINS` condition in `WorkflowCondition`, plus the rule editor in `Settings/Features/Workflows/index.tsx`. Upstream is active here: on 2026-11-21 it added the `APPROVE` action, a `@Lazy` `RequestService` setter and descendant-location matching in the same two files, all of which merged cleanly next to ours |
| Request approval test | `RequestServiceTest.approveFromWorkflow_doesNotReTriggerWorkflows` (upstream, 2026-11-21) stubs notification and mail calls that live in `RequestFanout` here, so strict Mockito rejects them. The fork version drops those stubs and verifies the `APPROVED` publish instead - when upstream edits that test, re-apply. The fork's own `cancel_announcesTheRejection` stubs `findByIdForUpdate`, which `cancel()` reads with since upstream's lock (2026-12-10) |
| List footer and category search | `CustomDatagrid2`: the pagination toolbar is 40px, not upstream's 52px; since 2026-12-10 the style sits on `TablePagination` itself. `CustomSelect2`: the category search also matches the option's description, through upstream's accent-insensitive `matchesSearch`. Both conflict whenever upstream edits the lines; keep both sides |

`ApiKeyAuthFilter` is **not** in that list. It reads the license and plan gates that
`SELF_HOSTED_UNLOCK_PREMIUM` opens, so it is worth reading to understand the unlock — but
it is untouched upstream code and needs no merge attention.

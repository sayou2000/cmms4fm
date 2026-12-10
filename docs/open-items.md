# Open items

Moved out of the root `CLAUDE.md` on 2026-11-21 so it loads only when needed; the root file keeps the rules that must always hold and points here.


- Make the nginx signup block toggleable via an environment variable (`envsubst` templates
  are supported by the nginx image) instead of editing the config.
- **The api healthcheck has never once been green.** It probes
  `/actuator/health/readiness`, but `WebSecurityConfig` does not permit that path, so
  Spring Security answers 403 and the probe fails from the first second of every container's
  life (`FailingStreak` in the thousands). Nothing depends on the check, so it gates nothing —
  which is exactly why it went unnoticed. The fix is one line in the permit list:
  `.requestMatchers("/actuator/health/readiness", "/actuator/health/liveness").permitAll()`.
  Worth doing: a signal that is permanently red trains everyone to ignore it, and on this
  codebase misleading health and error signals have already cost hours (see "Wrong
  credentials" above). It also already costs something: the `mcp` service cannot wait on
  `service_healthy` for the api and settles for `service_started`, retrying the OpenAPI
  document itself instead. And it is now a suspect in the slow deploys above — if Coolify
  waits for containers to report healthy, a check that is red by construction is the first
  place to look.
- **A service must not treat a slow neighbour as fatal — the `mcp` container proved it.** It
  loaded the OpenAPI document *before* listening, gave up after 150s and exited; Coolify
  restarted it into the same race and the stack reached `Restart limit reached`. The race was
  unwinnable: `mcp` waits on the api with `service_started`, satisfied when the api *container*
  starts, while the api needs upwards of 150s to be usable — both clocks start together on a
  cold machine. Every deploy against an already-running api worked, so it survived every test
  until the server was restarted. Fixed: it listens first, fetches in the background, retries
  forever with a capped backoff, and separates `/livez` (process up, what the container
  healthcheck probes) from `/healthz` (tools actually servable, 503 with the reason otherwise).
  The general form is worth keeping: **on this stack the api is the slow one, so anything that
  depends on it needs a waiting state rather than a deadline.**
  [`docs/mcp-server-konzept.md`](docs/mcp-server-konzept.md) §12.6.
- **`restock` silently does nothing for a part flagged `nonStock`, and answers success.**
  `PartService.restockPart` returns early on `part.isNonStock()`, after which
  `POST /parts/{id}/restock` still responds `{"success": true, "message": "Restocked
  successfully"}`. Upstream behaviour, found when a stock booking through the MCP server
  appeared to work and changed nothing. Two more things in the same corner are worth knowing
  before touching parts: `PartQuantity` is a *line item* on a work order or purchase order and
  never touches stock, while stock lives in `Part.quantity`; and `PATCH /parts/{id}` **sets**
  that level absolutely with no `PartTransaction`, whereas `restock` **adds** and records the
  movement.
- **The MCP tool scope cannot be set per client — open, and deliberately so.** `MCP_PROFILE`
  is one variable on one service, so every client sees the same tools; the design text promises
  a profile per use case and cannot deliver it from a single deployment. It costs nothing here,
  where the point is to find out which functions matter and `full` is the right setting, but it
  is the first thing a customer would ask for.
  [`docs/mcp-server-konzept.md`](docs/mcp-server-konzept.md) §13 records the three options with
  their costs, what can be promised today without new code, and what a customer would want
  beyond it. Read it before promising anything about access control, and note the distinction it
  turns on: a profile governs what a model *sees*, the key's user governs what may *happen*.
- **One API key serves every MCP client.** The rule the design sets is one minimally permitted
  CMMS *user* per lasting client, because the profile only governs what a model can see while
  the key's user governs what it may do. Read-only use makes this cheap to defer; **switching
  any client to a writing profile without fixing it first is the mistake to avoid.**
- **`POST /work-orders/search` returns the whole company** for a user who has no work-order
  view permission at all. `WorkOrderService.getSearchCriteria` only ever narrows: it adds the
  company filter, then adds the own-records filter *inside* an `if (viewPermissions contains
  WORK_ORDERS)`, so lacking that permission means no narrowing rather than no access.
  Upstream behaviour, found while building the filtered export. `AssetService.getSearchCriteria`
  gets this right (it throws), which is the shape the fix should take. Reporting-specific
  detail in [`docs/reporting.md`](docs/reporting.md#5-stage-1--filtered-export).

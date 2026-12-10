# Deployment

Moved out of the root `CLAUDE.md` on 2026-11-21 so it loads only when needed; the root file keeps the rules that must always hold and points here.


**Images are built in CI and pulled by Coolify. Never build on the deployment server** —
the frontend build is the memory-hungry step and will freeze a shared host.

```
push to main → .github/workflows/deploy.yml
             → builds api, frontend, nginx, mcp in parallel (GHA cache per image)
             → pushes ghcr.io/<owner>/cmms4fm-{api,frontend,nginx,mcp}:latest and :sha-<commit>
             → curls the Coolify deploy webhook
```

`docker-compose.yml` resolves `${IMAGE_TAG:-latest}`. To roll back, set `IMAGE_TAG` to a
`sha-<commit>` value in Coolify and redeploy — note the tag carries the **full** commit sha,
not the short one. Required repo secrets: `COOLIFY_WEBHOOK_URL`, `COOLIFY_API_TOKEN`.

**The builder image's Node version is coupled to Vite and nothing enforces it.** `vite@8`
declares `engines.node "^20.19.0 || >=22.12.0"`; the frontend Dockerfile was on `node:21.6.1`,
which satisfies neither, and the image build failed while every local build stayed green —
developers here run a much newer Node, and npm only *warns* on an engines mismatch instead of
refusing to install. So the mismatch is invisible until CI, and it looks like the application
broke rather than the toolchain. When bumping Vite, read `engines` and check the `FROM` line.

`.github/workflows/tests.yml` runs the Maven suite and the `mcp/` suite as separate jobs, so a
test failure does not block an image build and a build failure stays distinguishable from a
test failure. It also runs on `pull_request`, which is the reason to route anything risky — an
upstream sync above all — through a branch and a PR: CI on JDK 17 is the authority for the
backend, and it has already caught a bad merge resolution that a local build called green.

**A deploy takes about 50 seconds** since the move to Vite; it used to be around five minutes.
If one suddenly takes minutes again, that is a signal worth following rather than waiting out.

**That number stopped holding on 2026-09-05, the day the `mcp` image joined the stack.** One
deploy took **23m37s** and succeeded; a second one, triggered through Coolify's API a minute
later, sat "In progress" for over forty minutes and blocked the queue behind it until it
cleared on its own. The whole domain answers `no available server` for the duration, which
reads like an outage and is a redeploy. A fourth image being pulled for the first time explains
seconds, not twenty minutes, so the cause is more likely something being *waited on* — see the
two red healthchecks under Open items. Not diagnosed; recorded so the next slow deploy is not
mistaken for a first occurrence.

## Coolify behaviour worth knowing

Each of these cost a failed deployment. They are not documented upstream.

- **Relative bind mounts do not use the git checkout.** Coolify rewrites `./foo` to
  `/data/coolify/applications/<uuid>/foo` and Docker creates a *directory* when the source
  file is missing — which then cannot mount onto a file. This is why the nginx config is
  baked into an image instead of mounted. Do not reintroduce file bind mounts.
  Directory mounts (`./logo`, `./config`) are fine.
- **`container_name` is ignored.** Containers are named `<service>-<resource-uuid>-<id>`.
  Scripts must resolve names via `docker ps`, never hardcode.
- **Empty environment values are not passed through as compose defaults.** Upstream relies
  on `${VAR:- }` producing a single space to keep optional keys truthy for
  `runtime-env-cra`; that space does not survive Coolify. `frontend/docker-entrypoint.sh`
  fills blanks before generating `runtime-env.js`. Do not remove it.
  Despite the name, `runtime-env-cra` survived the move off Create React App untouched: it
  only reads the key list from `.env` and writes `window.__RUNTIME_CONFIG__` into a JS file
  in the served directory, which has nothing to do with the bundler. `index.html` loads it
  with `defer` *before* the app's module script, and both being deferred means they run in
  document order — so the config is in place before the app reads it. Keep that order.
- **No host port publishing.** Coolify's proxy routes to the container; a `ports:` entry
  bypasses TLS and collides with other stacks on the host.
- **Domains are per service.** Set the domain on `nginx` only. Setting it on `frontend`
  as well creates two Traefik routers competing for the same host rule, and bypasses the
  `/api/` and `/storage/` routes entirely. `PUBLIC_SERVER_URL` must match the domain
  exactly — `https://`, no trailing slash. A mismatch shows up as a loading UI with a
  failing login, which reads like a backend fault but is configuration.

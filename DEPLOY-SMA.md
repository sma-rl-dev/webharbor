# DEPLOY-SMA: tester-env tooling for WebHarbor sites

This fork (`sma-rl-dev/webharbor`, branch `tester-env-baseline`) adds a per-site
tester-env deployment on top of upstream `aiming-lab/WebHarbor` @ `db506e3a`.
Corpus apps are named `webharbor-<site>`; all share the `apps/webharbor` submodule.

```bash
./tester-env deploy --site bestbuy --run-id demo --port 40059   # build + fresh container
./tester-env verify --site bestbuy --run-id demo --port 40059   # /_health counts + CSRF form login
./tester-env reset  --site bestbuy --run-id demo --port 40059   # compose down (DB is in-container)
```

`--site` defaults to `TESTER_ENV_APP` minus the `webharbor-` prefix. `IMAGE_TAG` is
used verbatim as the image name; `RUN_ID` scopes only the compose project/container.

## Files

- `tester-env`, `Dockerfile.tester-env`, `Dockerfile.tester-env.dockerignore`,
  `docker-compose.tester-env.yml`: shared tooling. The build context is only
  `requirements.lock`; the site arrives as the `site` named context (`sites/<site>/`),
  so the other ~150 sites never enter the build.
- `sites/<site>/tester-env-seed.json`: credentials, expected `/_health` counts, login check
  and named records. `verify` reads it.
- Per-site heavy assets (`instance_seed/`, `static/images/`, `static/external_cache/` if
  non-empty) are force-added to git (gitignored upstream) so builds are offline.
  `./tester-env-fetch-assets <site>` fetches them from `ChilleD/WebHarbor` @ the
  `.assets-revision` pin (via `scripts/fetch_assets.sh`, run inside the Dockerfile's pinned
  python image, so the host needs only Docker) and force-adds them. It refuses files over
  95 MB (GitHub's limit is 100 MB).

## Adding a site

The corpus slug is `webharbor-<site>` with `_` written as `-` (`webharbor-micro-center` ->
`sites/micro_center`); `tester-env` maps it back. The default port is the site's `port` in
`harbor/sites-metadata.json`. Everything below happens inside `sites/<site>/`: the fork root
is shared by every site, so root tooling changes are operator work, never part of adding a site.

1. `./tester-env-fetch-assets <site>`, then commit the assets.
2. Add `sites/<site>/tester-env-seed.json` (copy bestbuy's shape). `login_check.field` is the
   login form's identifier field (default `email`; github uses `login`).
3. The site needs a `/_health` route returning the counts in the manifest `health` (add one
   if absent, as amazon and github did) and must run from `from app import app` (upstream's
   own launch path; `__main__` blocks do not run).
4. Check the site for hardcoded hosts/ports and external network calls.

## Shared tooling changes after bestbuy

- `Dockerfile.tester-env` CMD copies `instance_seed/` to `instance/` before starting: bestbuy's
  app.py copies its own seed, but amazon/github (like upstream, where `websyn_start.sh` does
  the copy) expect it done outside the app. Harmless for bestbuy.
- `tester-env verify`: the CSRF token regex ignores attribute order (amazon renders
  `id=... name=... type=hidden value=...`), and the login field name comes from
  `login_check.field` (github's is `login`).

## bestbuy evidence (2026-12-02)

Cold build 52 s (base image pull included), cached redeploy ~3 s, template mutation
rebuild ~4.7 s. Reset = compose down (1 s) then deploy; DB in container is byte-identical to
`instance_seed/bestbuy.db`. `requirements.lock` hashes fail to install (SQLAlchemy), so the
Dockerfile strips hashes and keeps the `==` pins.

## amazon / github evidence (2026-12-02)

amazon: assets 1.8 MB DB + 68 MB images (1389 files), github: 6.0 MB DB + 74 MB images
(526 files); neither has an `external_cache`. Builds with the python base and pip layers
already cached from bestbuy took ~6 s; cached redeploy 3-4 s; template mutation rebuild
5.8 s (amazon) / 7.9 s (github). Two state-change + reset cycles leave the in-container DB
byte-identical to `instance_seed`. Both reachable at 172.16.0.1:<port>.

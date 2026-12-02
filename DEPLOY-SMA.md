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
- Per-site heavy assets (`instance_seed/`, `static/images/`) are force-added to git
  (they are gitignored upstream) so builds are offline. Fetched from
  `ChilleD/WebHarbor` @ the `.assets-revision` pin with `scripts/fetch_assets.sh <site>`
  (needs Python >= 3.11.4 for `tarfile` filters).

## Adding a site

1. `scripts/fetch_assets.sh <site>`; `git add -f sites/<site>/instance_seed sites/<site>/static/images`.
2. Add `sites/<site>/tester-env-seed.json` (copy bestbuy's shape).
3. Check the site for hardcoded hosts/ports and external network calls.

## bestbuy evidence (2026-12-02)

Cold build 52 s (base image pull included), cached redeploy ~3 s, template mutation
rebuild ~4.7 s. Reset = compose down (1 s) then deploy; DB in container is byte-identical to
`instance_seed/bestbuy.db`. `requirements.lock` hashes fail to install (SQLAlchemy), so the
Dockerfile strips hashes and keeps the `==` pins.

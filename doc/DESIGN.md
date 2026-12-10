# AnonymousOverflow — packaging design

AnonymousOverflow is a Go SSR proxy that re-renders StackOverflow pages server-side; the property that shapes this package is that upstream hardcodes root-relative links (`/static/…`, `href="/"`), so the app must own the root of a domain.

Anything not mentioned below is standard YunoHost boilerplate identical in most packages.

## Lifecycle

- **Install:** refuse non-`/` path → init `jwt_signing_secret`/`app_url` settings → extract source → `go build` the single binary as the app user → render `.env` (0600) → systemd/nginx → start gated on the "Running in production mode" journal line ([scripts/install L70](../scripts/install#L70)).
- **Upgrade:** same build after `--full_replace --keep=".env"` ([scripts/upgrade L33](../scripts/upgrade#L33)); `.env` and settings survive untouched.
- **Backup/restore:** install dir, nginx conf and systemd unit archived; nothing is regenerated on restore — settings (incl. secret) come back with the archive.

## Decisions

- **Source:** GitHub tag tarball v1.14.1 pinned by sha256 ([manifest.toml L49-L51](../manifest.toml#L49-L51)); `autoupdate.strategy = "latest_github_tag"`; upstream ships no release binaries, hence the source build.
- **Runtime:** `[resources.go] version = "1.22"` (core goenv resource; resolves 1.22.x, PATH auto-loaded by the go helper); build runs as `$app` with `HOME=/tmp/gobuild-$app` so the module/build caches stay out of `/root` ([scripts/install L42-L44](../scripts/install#L42-L44)); stderr merged to stdout because `go: downloading` lines are noise the CI harness counts as warnings ([scripts/install L44](../scripts/install#L44)).
- **Services:** only the app systemd unit; static binary, no sidecars. App stdout goes to the journal (no `StandardOutput=append:` file log, hence no logrotate and no `--log=` on service add).
- **Storage:** no DB, no data dir — the app is stateless; image-proxy tokens are self-contained JWTs.
- **Auth:** app has no login of its own → single SSOv1 permission on `/`, default group `all_users` ([manifest.toml L45](../manifest.toml#L45)): an ungated instance is an open proxy whose abuse throttles the server IP at StackOverflow. `ldap = "not_relevant"`, no auth_header concerns.
- **Email:** no mail.
- **Path:** root-only, enforced by `ynh_die` in install ([scripts/install L14-L17](../scripts/install#L14-L17)) and in change_url ([scripts/change_url L28-L31](../scripts/change_url#L28-L31)); nginx `proxy_pass` keeps the URI untouched (no prefix stripping to compensate).
- **Ports/firewall:** loopback-only `$port`, no `--needs_exposed_ports`; outbound HTTPS to stackoverflow.com/stackexchange.com is the app's data path.
- **Scheduler:** none.
- **Migration:** single-version repo, no version hops yet; `jwt_signing_secret` via `ynh_app_setting_set_default` so upgrades never rotate it ([scripts/install L23](../scripts/install#L23)); `app_url` setting re-derived from `$domain` in install/upgrade/change_url.
- **Sandboxing:** example_ynh hardening baseline, no relaxations (network egress is covered by the template's `RestrictAddressFamilies`).
- **Backup:** install dir + nginx + systemd unit only; logs live in the journal (not archived); on restore, `daemon-reload` + `enable` before start.
- **Admin-surface:** no config panel; tuning knobs (public visibility) are portal permissions, not settings.

## Don't break

- Do not remove the root-path `ynh_die` guards or the `exclude = ["install.subdir", "change_url"]` pair ([tests.toml L8](../tests.toml#L8)) — both encode the upstream root-relative-link constraint; without the guard a subdir install "succeeds" and serves broken HTML.
- Do not drop `proxy_set_header X-Forwarded-For` ([conf/nginx.conf L6](../conf/nginx.conf#L6)): upstream's per-IP rate limiter keys on it; removing it can get the whole instance blocked by StackOverflow.
- `ynh_setup_source --keep=".env"` on upgrade is load-bearing with the `ynh_config_add` re-render: the file holds the JWT secret; do not let a `full_replace` wipe it.
- `chmod 600` on `.env` (secret) must stay after every `ynh_config_add` (helper writes 640).
- Question pages may 500 when StackOverflow blocks the server IP; that is upstream behavior, not a packaging regression (see doc/ADMIN.md).
- Do not reintroduce `StandardOutput=append:/var/log/...` together with `--wait_until`: the file path tails with `--lines=0`, and this app prints its startup line once, microseconds after systemd creates the file — detection becomes a lost race ~half the time (CI install FAIL 2026-12-10). The journal path re-reads `journalctl --since` every iteration and is race-free.
- `multi_instance = false` with no self-guard: YNH 12 does not enforce the flag, but root-only installs collide on the domain's `/` nginx location long before any shared state matters; reinstall after `remove` is the supported second-install path.

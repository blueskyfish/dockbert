# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Dockbert is a single-container Traefik edge router (pinned image `traefik:v3.8.2`) for a Linux Docker host. There is no application code, build step, linter or test suite: the project is `docker-compose.yml`, the Bash wrapper `dockbert`, and documentation (`readme.md` in English, `docs/` in German).

## Commands

```shell
docker network create dockbert_net   # one-time; the network is declared `external: true`
./dockbert help                      # usage (skips the env check; unknown commands exit 1)
./dockbert debug                     # docker compose up (foreground, Ctrl+C to stop)
./dockbert start                     # docker compose up -d
./dockbert stop                      # docker compose down
docker logs -f dockbert_traefik      # follow logs
docker compose config                # validate compose file / env substitution without starting
```

Verifying a change (from `docs/letsencrypt-setup.md`): `curl -I http://$DOCKBERT_DOMAIN` must return a 308 redirect to https (`-I` sends HEAD; a GET gets 301); `curl -vI https://$DOCKBERT_DOMAIN 2>&1 | grep -i issuer` shows the certificate issuer.

## How the pieces fit together

- **Configuration is env-driven.** `dockbert` first changes into its own directory (resolving symlinks, so it works from the PATH), then sources `~/dockbert.env` if present, then aborts unless `DOCKBERT_DOMAIN`, `DOCKBERT_USERS_FILE`, `DOCKBERT_ACME_EMAIL`, `DOCKBERT_ACME_PATH` are set (`DOCKBERT_CONTAINER_NAME` is optional, default `dockbert_traefik`). For `start`/`debug` it also requires the users file to be a file, the ACME path to be a directory and an existing `acme.json` to have mode `600`, because Docker silently creates a directory for a missing bind-mount source. Compose interpolates these directly. Adding a new required variable means updating the script's check, the compose file, `readme.md` and the env table in `docs/traefik-v3-compose-reference.md`.
- **All Traefik static config lives in `command:` flags** in `docker-compose.yml` (no `traefik.yml`). Dynamic config that labels cannot express (TLS options) lives in `config/dynamic/`, read by the file provider and mounted read-only; reference it as `…@file`. Use the lowercase canonical CLI spelling (`--entrypoints`, `--certificatesresolvers`), not v2 CamelCase. Do not reintroduce v2-only options such as `--pilot.*` (prevents startup in v3), `--api.debug=true`, `--core.defaultRuleSyntax`, or the top-level `version:` key.
- **Entrypoints:** `web` (:80) globally redirects to `websecure` (:443) with a permanent redirect (301 for GET, 308 for other methods); port 80 must stay open for the ACME HTTP-01 challenge.
- **Certificates:** resolver name `myresolver`, stored in `${DOCKBERT_ACME_PATH}/acme.json` (must be mode `600`). The Let's Encrypt staging `caserver` line and optional `certificatesduration` values (1536 for 64-day, 1080 for 45-day certificates) are kept as commented-out flags. Keep the default 2160: it renews 30 days before expiry and also works for the shorter certificates (1536/1080 shrink that to 10 days); only sub-30-day certificates (`shortlived`) need a change. See `docs/letsencrypt-setup.md` §5.
- **Dashboard:** `DOCKBERT_DOMAIN` must be a dedicated host (no app on it): the dashboard router takes `/api` and `/dashboard` there and its TLS option applies to the whole host. Exposed only via a labelled router on `Host(DOCKBERT_DOMAIN)` with `/api` or `/dashboard` paths, TLS and a BasicAuth middleware reading the htpasswd file mounted at `/etc/users.passwd`. `--api.insecure=false` must stay. It uses the TLS option `pqonly@file` (TLS 1.3, post-quantum key exchange only); every other router gets `default` (post-quantum preferred, classic fallback). See `docs/traefik-v3-compose-reference.md`, "Post-Quanten-TLS".
- **Other services** are routed by joining the external `dockbert_net` network and setting `traefik.enable=true` labels (`exposedbydefault=false`, `providers.docker.network=dockbert_net`).

## Keep in sync

`docs/traefik-v3-compose-reference.md` states it matches the root `docker-compose.yml` exactly; when changing the compose file (including the image tag), update that reference too, and the version mentioned in `readme.md`.

## Git conventions

Commit messages must follow [Conventional Commits](https://www.conventionalcommits.org/) (`type(scope): summary`, e.g. `feat(traefik): …`, `fix(script): …`, `docs: …`, `chore: …`); mark breaking changes with `!` and a `BREAKING CHANGE:` footer. Work happens on a branch (e.g. `feature/<topic>`), not directly on `main`.

This is enforced by a commitlint `commit-msg` hook in `.githooks/` (config: `commitlint.config.mjs`, `@commitlint/config-conventional`). `npm install` installs commitlint and sets `core.hooksPath` via the `prepare` script. Check a range with `npx commitlint --from main --to HEAD`. Node is dev tooling only; the server needs none of it.

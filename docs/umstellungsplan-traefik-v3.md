# Umsetzungsplan: Migration Dockbert auf Traefik Version 3

Datum: 11.12.2026 · Projekt: Dockbert · Zielversion: **traefik:v3.8.2 (gepinnt)** · Verschlüsselung: Let's Encrypt (HTTP-01)

## 1. Ist-Analyse

Das Repository besteht aus:

- **`docker-compose.yml`** — Traefik-Edge-Setup in **v2-Syntax**:
  - `image: traefik:latest` → jede `docker pull`-Operation kann ein anderes Verhalten liefern; bei Wechsel auf v3 sogar ein unkontrolliertes Major-Upgrade
  - CamelCase-Flags (`--entryPoints`, `--certificatesResolvers.myresolver.acme.*`)
  - `--pilot.dashboard=false` — die `pilot`-Sektion ist in v3 **entfernt** und würde den Containerstart verhindern ([Migration Guide](https://doc.traefik.io/traefik/v3.8/migrate/v3/))
  - `--api.debug=true` — Debug-Endpunkte dauerhaft aktiv (unnötige Angriffsfläche)
  - Kein erzwungener HTTP→HTTPS-Redirect (Port 80 nur für ACME-Challenge)
  - `version: '3.5'` — obsoletes Top-Level-Element ([Compose Spec](https://compose-spec.io/))
- **`readme.md`** — dokumentiert das v2-Setup
- **`dockbert`** — Bash-Start/Stopp-Script (`docker-compose up/down`), keine Traefik-Abhängigkeit außer der Env-Prüfung

## 2. Zielsystem

- Traefik **v3.8.2**, Image-Tag fest gepinnt (`traefik:v3.8.2`) statt `latest` — reproduzierbare Deployments, kontrollierte Upgrades per explizitem Versions-Bump.
  Quelle: [Docker Hub traefik](https://hub.docker.com/_/traefik), [Traefik Releases](https://github.com/traefik/traefik/releases/latest)
- Let's Encrypt über ACME HTTP-01-Challenge (Port 80 bleibt erreichbar) mit globalem Permanent-Redirect auf HTTPS
- Minimale TLS-Version 1.2 (Traefik-Default; siehe Abschnitt 4)
- Dokumentation in `docs/`

## 3. Konkrete Änderungen

| Alt (v2) | Neu (v3) | Begründung / Quelle |
|---|---|---|
| `image: traefik:latest` | `image: traefik:v3.8.2` | Gepinnte Version: kein unkontrolliertes Upgrade beim Pull; sauberes Rollback. [Docker Hub](https://hub.docker.com/_/traefik) |
| `version: '3.5'` | (entfällt) | Obsoletes Top-Level-Element, erzeugt Warnungen. [Compose Spec](https://compose-spec.io/) |
| `--entryPoints` / `--certificatesResolvers...` | `--entrypoints` / `--certificatesresolvers...` | Traefik parst Flags case-insensitiv (aktuelle Doku zeigt teils weiterhin CamelCase), aber die kanonische CLI-Referenz ist kleingeschrieben — wir richten uns konsistent danach. [CLI-Referenz](https://doc.traefik.io/traefik/v3.8/reference/static-configuration/cli/) |
| `--pilot.dashboard=false` | (entfällt) | `pilot` wurde aus v3 entfernt; nicht unterstützte statische Optionen verhindern den Start. [Migration Guide v3.8](https://doc.traefik.io/traefik/v3.8/migrate/v3/) |
| `--api.debug=true` | (entfällt, nur temporär zur Diagnose) | Debug-Endpunkte schließen; Minimierung der Angriffsfläche. [API-Doku](https://doc.traefik.io/traefik/operations/api/) |
| (kein Redirect) | `--entrypoints.web.http.redirections.entrypoint.{to,scheme,permanent}` | Globaler permanenter HTTP→HTTPS-Redirect (301 bei GET, 308 bei anderen Methoden) direkt am EntryPoint statt über eine Middleware. [Entrypoints-Doku](https://doc.traefik.io/traefik/routing/entrypoints/) |
| (nichts) | `--providers.docker.network=dockbert_net` | Explizites Netzwerk, damit auch Containers aus anderen Compose-Projekten am richtigen Netz gefunden werden. [Docker-Provider-Doku](https://doc.traefik.io/traefik/reference/install-configuration/providers/docker/) |
| `--global.sendAnonymousUsage=false` | unverändert (kleingeschrieben) | bleibt gültig in v3. [CLI-Referenz](https://doc.traefik.io/traefik/v3.8/reference/static-configuration/cli/) |

Nicht nötig: `--core.defaultRuleSyntax=v2` bzw. `-v3` — die Router-Regeln im Projekt (`Host(...)`-Matcher mit `&&`) sind bereits v3-kompatibel. Wichtig: `core.defaultRuleSyntax` ist seit **v3.4 deprecated** und wird im nächsten Major entfernt; auf dieses Übergangs-Flag sollte vollständig verzichtet werden. Quelle: [Migration v3.8](https://doc.traefik.io/traefik/v3.8/migrate/v3/)

## 4. Let's Encrypt / Verschlüsselung

- **ACME HTTP-01-Challenge** auf EntryPoint `web` (Port 80): Traefik fängt `/.well-known/acme-challenge/` selbst ab, der globale Redirect greift erst danach. Quelle: [ACME-Doku](https://doc.traefik.io/traefik/https/acme/)
- **`acme.json` Rechte `600`** — der ACME-Speicher enthält sensible Schlüsselmaterial. Quelle: [ACME-Doku](https://doc.traefik.io/traefik/https/acme/)
- **Staging vor Produktion**: Erster Zertifikats-Test gegen die [Let's-Encrypt-Staging-CA](https://letsencrypt.org/docs/staging-environment/), um die [Rate Limits](https://letsencrypt.org/docs/rate-limits/) der Produktions-CA nicht zu treffen.
- **TLS-Mindestversion**: Traefik v3 akzeptiert standardmäßig nur TLS ≥ 1.2 (`minVersion: VersionTLS12`); explizites Konfigurieren ist nicht nötig, kann aber über dynamische TLS-Options erzwungen werden. Quelle: [TLS-Doku](https://doc.traefik.io/traefik/https/tls/); Hintergrund TLS 1.0/1.1: [RFC 8996](https://datatracker.ietf.org/doc/html/rfc8996)

## 5. Umsetzungsschritte

1. **Backup** des laufenden Setups und der `acme.json` (bei Verlust müssen alle Zertifikate neu ausgestellt werden).
2. Feature-Branch `feature/traefik-v3`; `docker-compose.yml` auf `traefik:v3.8.2` und die Flags gemäß Abschnitt 3 umstellen (Referenz siehe `docs/traefik-v3-compose-reference.md`).
3. `readme.md` anpassen (v3-Abschnitte, Verweis auf `docs/`; die Staging-CA wird über die auskommentierte `caserver`-Zeile aktiviert).
4. **Test mit Staging-CA**: `--certificatesresolvers.myresolver.acme.caserver` auf die [Staging-URL](https://letsencrypt.org/docs/staging-environment/) setzen, `dockbert debug`, Logs prüfen (keine obsolete-Flag-Warnungen, ACME-Issuance erfolgreich), Dashboard via `https://…/dashboard/` testen.
5. Redirect prüfen: `curl -I http://<domain>` muss `308 Permanent Redirect` nach `https://` liefern (`-I` sendet HEAD; ein GET bekommt `301`). Quelle: [Entrypoints-Doku](https://doc.traefik.io/traefik/routing/entrypoints/)
6. Staging-CA entfernen → produktives Zertifikat wird automatisch ausgestellt und fortlaufend erneuert ([Renewal](https://doc.traefik.io/traefik/https/acme/)).
7. Migration auf produktivem Host im Wartungsfenster: `dockbert stop`, compose austauschen, `dockbert start`; Logs beobachten.
8. **Rollback**: falls Probleme — alte `docker-compose.yml` aus dem Branch/Backup wiederherstellen, `acme.json` bleibt verwendbar (Struktur ist identisch geblieben).
9. Feature-Branch mergen, Backup nach 30 Tagen entfernen.

Optional (separater Task): das Script `dockbert` vom legacy-Binary `docker-compose` auf das Compose-Plugin `docker compose` umstellen (v2-Syntax des Plugins ist heute Standard). Quelle: [Docker Compose Docs](https://docs.docker.com/compose/)

## 6. Dokumentation im Ordner `docs/`

| Datei | Inhalt |
|---|---|
| `docs/umstellungsplan-traefik-v3.md` | dieser Umsetzungsplan |
| `docs/traefik-v3-compose-reference.md` | das neue vollständige `docker-compose.yml` inkl. aller Env-Variablen und Erläuterungen |
| `docs/letsencrypt-setup.md` | Schritt-für-Schritt-Anleitung Let's Encrypt: Variablen, `htpasswd`, `acme.json`-Rechte, Staging vs. Produktion, Renewal |
| `docs/migration-notes.md` | Kurzfassung der v2→v3-Änderungen mit Links zur offiziellen Migrationsdoku |

Die bestehende `readme.md` bleibt als Kurzanleitung bestehen und verweist auf `docs/`.

## 7. Quellen

- Migration v2 → v3, gepinnt v3.8: <https://doc.traefik.io/traefik/v3.8/migrate/v3/>
- CLI-Referenz, gepinnt v3.8: <https://doc.traefik.io/traefik/v3.8/reference/static-configuration/cli/>
- Entrypoints inkl. Redirections: <https://doc.traefik.io/traefik/routing/entrypoints/>
- ACME / Let's Encrypt in Traefik: <https://doc.traefik.io/traefik/https/acme/>
- TLS in Traefik: <https://doc.traefik.io/traefik/https/tls/>
- Docker Hub Traefik-Images: <https://hub.docker.com/_/traefik>
- Traefik Releases (Version v3.8.2): <https://github.com/traefik/traefik/releases/latest>
- Compose-Spec (obsolete `version`): <https://compose-spec.io/>
- Let's Encrypt Rate Limits: <https://letsencrypt.org/docs/rate-limits/>
- Let's Encrypt Staging: <https://letsencrypt.org/docs/staging-environment/>
- RFC 8996 (Deprecation TLS 1.0/1.1): <https://datatracker.ietf.org/doc/html/rfc8996>

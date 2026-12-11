# Migration Notes: Traefik v2 → v3 (Dockbert)

Kurzfassung der für Dockbert relevanten Breaking Changes, gepinnt auf **v3.8**:
Offizielle Quellen: [Migration Guide v3.8](https://doc.traefik.io/traefik/v3.8/migrate/v3/) · [Release v3.8.2](https://github.com/traefik/traefik/releases/latest)

## Statische Konfiguration

| Punkt | v2 → v3 |
|---|---|
| **Pilot** | Entfernt (Abschaltung war Okt. 2022). Nicht unterstützte statische Optionen verhindern in v3 **den Start** → `--pilot.dashboard=false` streichen. |
| **Flag-Schreibweise** | Kanonische CLI-Referenz kleingeschrieben (`--certificatesresolvers.…`). Traefik parst case-insensitiv, Dockbert richtet sich einheitlich nach der Referenz. |
| **Rule Syntax** | `core.defaultRuleSyntax` (Übergangs-Flag v2/v3) ist seit v3.4 **deprecated** und wird im nächsten Major entfernt. Dockbert nutzt bereits v3-kompatible `Host()`-Regeln, daher kein Übergangs-Flag nötig. |
| **EntryPoints: Redirects** | HTTP→HTTPS-Redirects sind jetzt direkt am EntryPoint konfigurierbar (`--entrypoints.web.http.redirections.entrypoint.{to,scheme,permanent}`). |
| **EntryPoints: encodedCharacters** | v3 sanitizes encoded Zeichen im Request-Pfad (`%2f`, `%5c`, …) — Default-Verhalten geändert, für Dockbert ohne Auswirkung. |

## Docker Compose

- `version:` Top-Level-Element ist in der [Compose-Spec](https://compose-spec.io/) obsolet → entfernt.
- Legacy-Binary `docker-compose` → Compose-Plugin `docker compose` (Standard heute; das Script `dockbert` nutzt `docker compose`).

## Umbenennung von Netzwerk und Container

Netzwerk `dockbert-net` → `dockbert_net`, Standard-Containername `dockbert-traefik` → `dockbert_traefik`. Bestehende Hosts vor dem ersten Start mit v3 migrieren:

```shell
$ dockbert stop
$ docker network create dockbert_net
# In den Compose-Dateien aller Apps hinter Traefik das externe Netzwerk
# von dockbert-net auf dockbert_net umstellen und die Apps neu starten.
$ dockbert start
# Wenn keine App mehr daran hängt:
$ docker network rm dockbert-net
```

Apps, die noch an `dockbert-net` hängen, sind über Traefik nicht mehr erreichbar (404/502), weil `--providers.docker.network=dockbert_net` gesetzt ist.

## Verschlüsselung (Let's Encrypt)

- ACME-Resolver-Konzept ist unverändert geblieben (`certificatesresolvers.<name>.acme.*`); `acme.json`-Struktur ist **abwärtskompatibel** — bestehender Speicher kann weiterverwendet werden.
- Weiterhin HTTP-01-Challenge auf Port 80; ergänzt durch globalen Permanent-Redirect auf HTTPS (301 bei GET, 308 bei anderen Methoden).
- `acme.json` benötigt Rechte `600` ([ACME-Doku](https://doc.traefik.io/traefik/https/acme/)).
- Erst Staging-CA ([Staging-Umgebung](https://letsencrypt.org/docs/staging-environment/)), dann Produktion ([Rate Limits](https://letsencrypt.org/docs/rate-limits/)).

## Migrationsreihenfolge (offiziell empfohlen)

1. Statische Konfiguration anpassen und Traefik v3 **testen** ([Step 1](https://doc.traefik.io/traefik/v3.8/migrate/v3/)).
2. Produktivmigration mit Monitoring und Rollback-Fähigkeit ([Step 2](https://doc.traefik.io/traefik/v3.8/migrate/v3/)).
3. Dynamische Konfiguration (Labels/Routen) bei Bedarf schrittweise auf neue Syntax umstellen ([Step 3](https://doc.traefik.io/traefik/v3.8/migrate/v3/)) — bei Dockbert bereits Schritt 1 abgedeckt.

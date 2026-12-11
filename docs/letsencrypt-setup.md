# Dockbert – Let's Encrypt Einrichtung

Gepinntes Image: **`traefik:v3.8.2`** · Zertifikate: Let's Encrypt über ACME HTTP-01-Challenge ([Traefik ACME-Doku](https://doc.traefik.io/traefik/https/acme/))

## 1. Vorbereitung auf dem Host

```shell
# Verzeichnis für den ACME-Speicher
$ mkdir -p ${HOME}/etc/traefik/acme
$ touch ${HOME}/etc/traefik/acme/acme.json
$ chmod 600 ${HOME}/etc/traefik/acme/acme.json
```

> **Wichtig:** `acme.json` muss die Rechte `600` haben — sonst startet die ACME-Ausstellung nicht. Der Speicher enthält die privaten Schlüssel der Zertifikate.
> Quelle: [Traefik ACME-Doku](https://doc.traefik.io/traefik/https/acme/)

```shell
# BasicAuth-Datei für das Dashboard
$ htpasswd -cB ${HOME}/etc/users.passwd sarah   # fragt das Passwort ab (bcrypt)
```

## 2. Umgebungsvariablen (`dockbert.env`)

```ini
DOCKBERT_DOMAIN=traefik.example.org
DOCKBERT_USERS_FILE=${HOME}/etc/users.passwd
DOCKBERT_ACME_EMAIL=sarah@example.org
DOCKBERT_ACME_PATH=${HOME}/etc/traefik/acme
```

## 3. Testen mit der Staging-CA (empfohlen)

Erste Tests immer gegen die Let's-Encrypt-**Staging-Umgebung**, um die [Rate Limits](https://letsencrypt.org/docs/rate-limits/) der Produktions-CA (u. a. 50 Zertifikate pro registrierter Domain/Woche) nicht zu erschöpfen.

In `docker-compose.yml` die eine Zeile aktivieren:

```yaml
- "--certificatesresolvers.myresolver.acme.caserver=https://acme-staging-v02.api.letsencrypt.org/directory"
```

Quelle: [Let's Encrypt Staging](https://letsencrypt.org/docs/staging-environment/) · Traefik: [caserver-Option](https://doc.traefik.io/traefik/https/acme/#the-acme-certificates-list)

Starten und prüfen:

```shell
$ dockbert debug
# Erwartung im Log: Zertifikat von "(STAGING) Let's Encrypt" ausgestellt
$ curl -vI https://${DOCKBERT_DOMAIN} 2>&1 | grep -i issuer
$ curl -I http://${DOCKBERT_DOMAIN}     # muss 308 Redirect nach https:// liefern (HEAD; ein GET bekommt 301)
```

## 4. Produktion

Staging-Zeile wieder auskommentieren und neu starten. Das Produktionszertifikat wird automatisch ausgestellt und von Traefik fortlaufend **vor Ablauf erneuert** (Let's-Encrypt-Zertifikate laufen nach 90 Tagen ab; Traefik erneuert eigenständig im Hintergrund).
Quelle: [Traefik ACME-Doku](https://doc.traefik.io/traefik/https/acme/) · [Let's Encrypt Zertifikatslaufzeit](https://letsencrypt.org/docs/glossary/)

Der permanente Redirect (`http` → `https`, 301 bei GET, 308 bei anderen Methoden) ist im Compose-File fest konfiguriert — Port 80 bleibt dadurch nur für Klartext-Anfragen offen, die Traefik umleitet oder (für die ACME-Challenge) selbst beantwortet.

## 5. Zertifikatslaufzeiten: Was ändert sich bei Let's Encrypt?

Let's Encrypt verkürzt die Standard-Zertifikatslaufzeit schrittweise (Roadmap, Quellen: [errorbudget.io](https://errorbudget.io/articles/47-day-tls-certificates-migration-plan.html), [Mallory-Newsdigest](https://mallory.ai/stories/01a1f1ff-fc67-7c53-8e2a-09de6dd00f93)):

| Datum | Änderung |
|---|---|
| seit 13. Mai 2026 | Opt-in: ACME-Profil `tlsserver` stellt 45-Tage-Zertifikate aus |
| seit 14. Okt. 2026 | Staging-CA stellt 64-Tage-Zertifikate aus |
| **10. Feb. 2027** | Produktions-CA stellt standardmäßig **64-Tage**-Zertifikate aus; Authorization-Reuse sinkt auf 10 Tage |
| **16. Feb. 2028** | Produktions-CA stellt standardmäßig **45-Tage**-Zertifikate aus; Authorization-Reuse sinkt auf 7 Stunden |
| März 2029 | CA/Browser-Forum: Branch-Maximum 47 Tage |

**Auswirkung auf die Traefik-Konfiguration:** Traefik berechnet das Renewal-Fenster aus der Option `certificatesDuration` (Stunden), Default `2160` = 90 Tage ([Traefik ACME-Doku](https://doc.traefik.io/traefik/https/acme/)). Solange die tatsächliche Laufzeit von der konfigurierten Dauer abweicht, stimmt das Renewal-Fenster nicht mehr — bei stark abweichenden Laufzeiten (z. B. Profil `shortlived`) kann Traefik sogar bei jedem Neustart neu ausstellen (Praxisbericht: [jacar.es](https://jacar.es/en/lets-encrypt-45-day-certificates-acme-profiles)).

**Zu spielende Änderungen** (jeweils ein Flag in `docker-compose.yml`):

| Ab | Flag |
|---|---|
| heute bis 09. Feb. 2027 | nichts — Default `2160` (90 Tage) passt weiterhin |
| 10. Feb. 2027 | `--certificatesresolvers.myresolver.acme.certificatesduration=1536` (64 Tage) |
| 16. Feb. 2028 | `--certificatesresolvers.myresolver.acme.certificatesduration=1080` (45 Tage) |

Beide Flags liegen bereits auskommentiert in `docker-compose.yml` (und in der [Compose-Referenz](traefik-v3-compose-reference.md)) und müssen nur aktiviert bzw. umgestellt werden.

**Hinweise:**

- Wer früher auf 45-Tage-Zertifikate wechseln möchte: ACME-Profil `profile=tlsserver` plus `certificatesduration=1080` setzen (Opt-in seit Mai 2026, Quellen oben).
- ARI (ACME Renewal Information), mit dem die CA das Renewal-Timing selbst vorgibt, wird von Traefik bisher nicht unterstützt — Tracking: [traefik/traefik#12461](https://github.com/traefik/traefik/issues/12461).
- Durch die kürzeren Laufzeiten steigt die Renewal-Frequenz; die [Rate Limits](https://letsencrypt.org/docs/rate-limits/) (Renewals sind großzügig befreit) sind dafür ausgelegt, aber Renewal-Logs sollten beobachtet werden.

## 6. Störungssuche

- Log mit `--log.level=INFO` (temporär `DEBUG`) beobachten: `docker logs -f dockbert_traefik`
- Rate Limit getroffen? Fehlermeldung im Log zeigt `tooManyRequests`; dann 1 Stunde warten und via Staging weiterarbeiten ([Rate Limits](https://letsencrypt.org/docs/rate-limits/))
- `acme.json` versehentlich geleert/gelöscht? Backup einspielen; sonst stellt Traefik alle Zertifikate neu aus — dabei Rate Limits beachten.

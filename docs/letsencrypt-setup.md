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
DOCKBERT_DOMAIN=traefik.example.org   # eigener Host nur für das Dashboard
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

**Auswirkung auf die Traefik-Konfiguration:** Traefik leitet aus der Option `certificatesduration` (Stunden, Default `2160` = 90 Tage) ab, wie früh es vor Ablauf erneuert: ab 90 Tagen 30 Tage vorher (Prüfung täglich), ab 30 Tagen 10 Tage vorher (alle 12 Stunden), ab 6 Tagen 2 Tage vorher (alle 2 Stunden). Quelle: `getCertificateRenewDurations` in [`pkg/provider/acme/provider.go`](https://github.com/traefik/traefik/blob/v3.8/pkg/provider/acme/provider.go) (v3.8).

Mit dem Default funktionieren auch die kürzeren Zertifikate: Traefik erneuert, sobald weniger als 30 Tage übrig sind — bei 64 Tagen nach etwa 34 Tagen, bei 45 Tagen nach etwa 15 Tagen. Das ist **mehr** Puffer als mit `1536` oder `1080` (dann nur 10 Tage vor Ablauf), kostet nur häufigere Ausstellungen. Ein Problem wird der Default erst bei Laufzeiten unter 30 Tagen (z. B. Profil `shortlived`, 6 Tage): Dann ist jedes neue Zertifikat sofort „fällig“, und Traefik stellt ständig neu aus (Praxisbericht: [jacar.es](https://jacar.es/en/lets-encrypt-45-day-certificates-acme-profiles)).

**Empfehlung:** Default `2160` beibehalten. Die Flags sind optional:

| Laufzeit | Flag | Wirkung |
|---|---|---|
| 90 Tage (bis 09. Feb. 2027) | nichts | Erneuerung 30 Tage vor Ablauf |
| 64 Tage (ab 10. Feb. 2027) | nichts nötig; optional `--certificatesresolvers.myresolver.acme.certificatesduration=1536` | Default: nach ~34 Tagen; mit Flag: 10 Tage vor Ablauf (weniger Ausstellungen, weniger Puffer) |
| 45 Tage (ab 16. Feb. 2028) | nichts nötig; optional `--certificatesresolvers.myresolver.acme.certificatesduration=1080` | Default: nach ~15 Tagen; mit Flag: 10 Tage vor Ablauf |
| 6 Tage (Profil `shortlived`) | **erforderlich:** `--certificatesresolvers.myresolver.acme.certificatesduration=144` | Erneuerung 2 Tage vor Ablauf |

Die Flags für 64 und 45 Tage liegen auskommentiert in `docker-compose.yml` (und in der [Compose-Referenz](traefik-v3-compose-reference.md)).

**Hinweise:**

- Wer früher auf 45-Tage-Zertifikate wechseln möchte: ACME-Profil `tlsserver` setzen (Opt-in seit Mai 2026, Quellen oben); `certificatesduration` kann auf dem Default bleiben.
- ARI (ACME Renewal Information), mit dem die CA das Renewal-Timing selbst vorgibt, wird von Traefik bisher nicht unterstützt — Tracking: [traefik/traefik#12461](https://github.com/traefik/traefik/issues/12461).
- Durch die kürzeren Laufzeiten steigt die Renewal-Frequenz; die [Rate Limits](https://letsencrypt.org/docs/rate-limits/) (Renewals sind großzügig befreit) sind dafür ausgelegt, aber Renewal-Logs sollten beobachtet werden.

## 6. Störungssuche

- Log mit `--log.level=INFO` (temporär `DEBUG`) beobachten: `docker logs -f dockbert_traefik`
- Rate Limit getroffen? Fehlermeldung im Log zeigt `tooManyRequests`; dann 1 Stunde warten und via Staging weiterarbeiten ([Rate Limits](https://letsencrypt.org/docs/rate-limits/))
- `acme.json` versehentlich geleert/gelöscht? Backup einspielen; sonst stellt Traefik alle Zertifikate neu aus — dabei Rate Limits beachten.

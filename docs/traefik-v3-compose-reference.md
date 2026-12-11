# Dockbert – Traefik v3 Compose-Referenz

Gepinntes Image: **`traefik:v3.8.2`** ([Traefik Releases](https://github.com/traefik/traefik/releases/latest), [Docker Hub](https://hub.docker.com/_/traefik))

Das produktive `docker-compose.yml` im Repo-Root entspricht exakt dieser Referenz.

## docker-compose.yml

```yaml
#
# Dockbert "Traefik" service
#
# Traefik v3, gepinnte Version (siehe docs/traefik-v3-compose-reference.md)
#

services:
  traefik:
    image: 'traefik:v3.8.2'
    container_name: '${DOCKBERT_CONTAINER_NAME:-dockbert_traefik}'
    restart: "unless-stopped"
    command:
      - "--log.level=INFO"
      - "--log.format=common"
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--providers.docker.network=dockbert_net"
      - "--entrypoints.web.address=:80"
      # Globaler Permanent-Redirect auf HTTPS (GET: 301, andere Methoden inkl. HEAD: 308)
      - "--entrypoints.web.http.redirections.entrypoint.to=websecure"
      - "--entrypoints.web.http.redirections.entrypoint.scheme=https"
      - "--entrypoints.web.http.redirections.entrypoint.permanent=true"
      - "--entrypoints.websecure.address=:443"
      - "--api.insecure=false"
      - "--api.dashboard=true"
      - "--global.sendanonymoususage=false"
      # Keine Versionsprüfung (kein Kontakt zu Traefik beim Start)
      - "--global.checknewversion=false"
      # Anfragen mit Header-Aliasen (z. B. X_Forwarded_For, X.Forwarded.For) mit 400 abweisen,
      # damit PHP/CGI/WSGI-Backends keine von Traefik gesetzten Header untergeschoben bekommen
      - "--global.aliasheadersstrategy=reject"
      - "--certificatesresolvers.myresolver.acme.email=${DOCKBERT_ACME_EMAIL}"
      - "--certificatesresolvers.myresolver.acme.storage=/etc/traefik/acme/acme.json"
      # Zum Testen gegen die Let's-Encrypt-Staging-CA aktivieren (siehe docs/letsencrypt-setup.md):
      # - "--certificatesresolvers.myresolver.acme.caserver=https://acme-staging-v02.api.letsencrypt.org/directory"
      - "--certificatesresolvers.myresolver.acme.httpchallenge=true"
      - "--certificatesresolvers.myresolver.acme.httpchallenge.entrypoint=web"
      # Zertifikatslaufzeit (Stunden) für das Renewal-Fenster.
      # Default: 2160 (90 Tage). Wird ab 10.02.2027 (64 Tage) bzw. 16.02.2028 (45 Tage) angepasst:
      # siehe docs/letsencrypt-setup.md, Abschnitt 5.
      # Ab 10.02.2027:
      # - "--certificatesresolvers.myresolver.acme.certificatesduration=1536"
      # Ab 16.02.2028:
      # - "--certificatesresolvers.myresolver.acme.certificatesduration=1080"
    labels:
      # Dashboard
      - "traefik.enable=true"
      - "traefik.http.routers.dashboard.rule=Host(`${DOCKBERT_DOMAIN}`) && (PathPrefix(`/api`) || PathPrefix(`/dashboard`))"
      - "traefik.http.routers.dashboard.entrypoints=websecure"
      - "traefik.http.routers.dashboard.tls=true"
      - "traefik.http.routers.dashboard.tls.certresolver=myresolver"
      - "traefik.http.routers.dashboard.service=api@internal"
      - "traefik.http.routers.dashboard.middlewares=auth"
      - "traefik.http.middlewares.auth.basicauth.usersfile=/etc/users.passwd"
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - "${DOCKBERT_USERS_FILE}:/etc/users.passwd"
      - "${DOCKBERT_ACME_PATH}:/etc/traefik/acme"
      - "/var/run/docker.sock:/var/run/docker.sock:ro"
    networks:
      - dockbert_net


#
# Networks
#
# - dockbert_net: Listen for the traefik edge router
#
# Command:
#   docker network create dockbert_net
#   docker network ls
# Output
# NETWORK ID     NAME           DRIVER    SCOPE
# xxxxxxxxxxxx   dockbert_net   bridge    local
#

networks:
  dockbert_net:
    driver: bridge
    external: true
```

## Umgebungsvariablen

| Variable | Pflicht | Bedeutung |
|---|---|---|
| `DOCKBERT_DOMAIN` | ja | Domain für das Dashboard (Router-Regel und Zertifikat) |
| `DOCKBERT_CONTAINER_NAME` | nein | Containername, Default `dockbert_traefik` |
| `DOCKBERT_USERS_FILE` | ja | Pfad zur `htpasswd`-Datei für das Dashboard (BasicAuth) |
| `DOCKBERT_ACME_EMAIL` | ja | E-Mail für die Let's-Encrypt-Registrierung (Ablaufhinweise) |
| `DOCKBERT_ACME_PATH` | ja | Host-Verzeichnis, in dem `acme.json` liegt (muss Rechte `600` haben) |

Details zur Einrichtung: [`docs/letsencrypt-setup.md`](letsencrypt-setup.md)

## Flag-Erläuterungen (v3-Syntax)

| Flag | Zweck |
|---|---|
| `--providers.docker.network=dockbert_net` | Docker-Provider prüft dieses Netz zuerst; nötig, wenn Ziel-Container in anderen Compose-Projekten laufen ([Docker-Provider](https://doc.traefik.io/traefik/reference/install-configuration/providers/docker/)) |
| `--entrypoints.web.http.redirections.entrypoint.*` | Globaler Permanent-Redirect `web` → `websecure` (301 bei GET, 308 bei anderen Methoden, `https`) ([Entrypoints](https://doc.traefik.io/traefik/routing/entrypoints/)) |
| `--api.insecure=false` + Dashboard-Router | Dashboard nur über gesicherten Router mit TLS und BasicAuth, nie direkt exponiert ([API-Sicherheit](https://doc.traefik.io/traefik/operations/api/)) |
| `--certificatesresolvers.myresolver.acme.*` | ACME-Resolver mit HTTP-01-Challenge auf EntryPoint `web` ([ACME](https://doc.traefik.io/traefik/https/acme/)) |
| `--global.checknewversion=false` | Keine Versionsprüfung beim Start und danach; Traefik nimmt keinen Kontakt zu traefik.io auf. Updates erfolgen gezielt über den Image-Tag |
| `--global.aliasheadersstrategy=reject` | Weist auf allen Entrypoints Anfragen mit `400 Bad Request` ab, wenn ein Header-Name einen anderen Header nachahmt (`X_Forwarded_For`, `X.Real.Ip`). PHP, CGI und WSGI machen aus `-`, `_` und `.` denselben Variablennamen; ohne diese Option könnte ein Client so von Traefik gesetzte Header wie `X-Forwarded-For` überschreiben. `delete` würde nur den Header entfernen und die Anfrage durchlassen; `reject` kann ältere Clients aussperren, die Header mit Unterstrich senden |

## Entfallen gegenüber v2

| Alt | Grund |
|---|---|
| `--pilot.dashboard=false` | `pilot` in v3 entfernt; Option würde den Start verhindern ([Migration](https://doc.traefik.io/traefik/v3.8/migrate/v3/)) |
| `--api.debug=true` | Debug-Endpunkte nur temporär zur Diagnose ([API](https://doc.traefik.io/traefik/operations/api/)) |
| `version: '3.5'` | Obsolet in der Compose-Spec ([Compose Spec](https://compose-spec.io/)) |

## TLS-Standards

Traefik v3 verhandelt standardmäßig mindestens TLS 1.2 und moderne Cipher-Suites; die TLS-Defaults sind in der [TLS-Dokumentation](https://doc.traefik.io/traefik/https/tls/) beschrieben. TLS 1.0/1.1 sind seit 2021 offiziell deprecated ([RFC 8996](https://datatracker.ietf.org/doc/html/rfc8996)) — sie können über dynamische TLS-Options zusätzlich explizit unterbunden werden, der Default genügt hier.

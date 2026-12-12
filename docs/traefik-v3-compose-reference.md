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
      # Dynamische Konfiguration (TLS-Optionen), siehe config/dynamic/
      - "--providers.file.directory=/etc/traefik/dynamic"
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
      # Zertifikatslaufzeit (Stunden), bestimmt wie früh Traefik erneuert.
      # Default 2160 (90 Tage): Erneuerung 30 Tage vor Ablauf; passt auch für die kürzeren
      # Zertifikate ab 10.02.2027 (64 Tage) bzw. 16.02.2028 (45 Tage).
      # Optional, dann nur noch 10 Tage vor Ablauf (siehe docs/letsencrypt-setup.md, Abschnitt 5):
      # - "--certificatesresolvers.myresolver.acme.certificatesduration=1536"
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
      # Nur Post-Quanten-TLS fürs Dashboard (TLS-Optionen in config/dynamic/tls.yml)
      - "traefik.http.routers.dashboard.tls.options=pqonly@file"
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - "${DOCKBERT_USERS_FILE}:/etc/users.passwd"
      - "${DOCKBERT_ACME_PATH}:/etc/traefik/acme"
      - "./config/dynamic:/etc/traefik/dynamic:ro"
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
| `DOCKBERT_DOMAIN` | ja | Domain für das Dashboard (Router-Regel und Zertifikat). Eigener Host ohne Apps (z. B. `traefik.example.org`): Das Dashboard belegt dort `/api` und `/dashboard`, und seine TLS-Option `pqonly` gilt per SNI für den ganzen Host — eine App auf demselben Host verlöre ihre `/api`-Pfade, und Traefik fiele wegen widersprüchlicher TLS-Optionen auf `default` zurück |
| `DOCKBERT_CONTAINER_NAME` | nein | Containername, Default `dockbert_traefik` |
| `DOCKBERT_USERS_FILE` | ja | Pfad zur `htpasswd`-Datei für das Dashboard (BasicAuth) |
| `DOCKBERT_ACME_EMAIL` | ja | E-Mail für die Let's-Encrypt-Registrierung (Ablaufhinweise) |
| `DOCKBERT_ACME_PATH` | ja | Host-Verzeichnis, in dem `acme.json` liegt (muss Rechte `600` haben) |

Details zur Einrichtung: [`docs/letsencrypt-setup.md`](letsencrypt-setup.md)

## Flag-Erläuterungen (v3-Syntax)

| Flag | Zweck |
|---|---|
| `--providers.docker.network=dockbert_net` | Docker-Provider prüft dieses Netz zuerst; nötig, wenn Ziel-Container in anderen Compose-Projekten laufen ([Docker-Provider](https://doc.traefik.io/traefik/reference/install-configuration/providers/docker/)) |
| `--providers.file.directory=/etc/traefik/dynamic` + Volume `./config/dynamic` | Liest die dynamische Konfiguration aus [`config/dynamic/`](../config/dynamic/) (schreibgeschützt eingebunden), derzeit die TLS-Optionen `default` und `pqonly`; siehe Abschnitt [Post-Quanten-TLS](#post-quanten-tls). Ohne das Verzeichnis meldet der Dashboard-Router `unknown TLS options: pqonly@file` |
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

## Post-Quanten-TLS

Die TLS-Optionen stehen in [`config/dynamic/tls.yml`](../config/dynamic/tls.yml). Traefik liest sie über den File-Provider (`--providers.file.directory`), das Verzeichnis ist schreibgeschützt eingebunden. Über Docker-Labels lassen sich TLS-Optionen nicht definieren: Ein Router mit `tls.options=…@docker` meldet `unknown TLS options` und ist nicht erreichbar.

| TLS-Option | Gilt für | Schlüsselaustausch |
|---|---|---|
| `default` | alle Router ohne eigene Option (Apps) | bevorzugt `X25519MLKEM768` (hybrid, post-quanten-sicher), Rückfall auf `X25519`, `CurveP256`, `CurveP384` und `CurveP521`; TLS 1.2 bleibt erlaubt |
| `pqonly` | Dashboard; Apps per Label `traefik.http.routers.<name>.tls.options=pqonly@file` | nur TLS 1.3 mit `X25519MLKEM768`, `SecP256r1MLKEM768` oder `SecP384r1MLKEM1024` |

Hintergrund: Ein klassischer Schlüsselaustausch kann heute aufgezeichnet und später mit einem Quantencomputer entschlüsselt werden („harvest now, decrypt later“). Die hybriden Verfahren kombinieren X25519 bzw. ECDH mit ML-KEM und bleiben sicher, solange einer der beiden Teile hält.

- Die Warnung `TLS options "default" … not post-quantum` bleibt absichtlich bestehen, weil `default` ältere Clients zulässt. Clients mit ML-KEM-Unterstützung (aktuelle Browser, OpenSSL ≥ 3.5) handeln trotzdem `X25519MLKEM768` aus.
- Die Warnung `Servers transport "default@internal"` betrifft nur Verbindungen von Traefik zu Backends über HTTPS; Apps, die im Netz `dockbert_net` per HTTP angesprochen werden, sind nicht betroffen.
- Clients ohne ML-KEM-Unterstützung erreichen Router mit `pqonly` nicht (Handshake-Fehler).
- Die Option wird per SNI gewählt: Teilen sich mehrere Router einen Host, müssen sie dieselbe TLS-Option verwenden.

Prüfen (OpenSSL ≥ 3.5, z. B. Image `alpine/openssl`):

```shell
$ openssl s_client -connect ${DOCKBERT_DOMAIN}:443 -servername ${DOCKBERT_DOMAIN} </dev/null 2>&1 | grep -i 'group'
# Erwartung: Negotiated TLS1.3 group: X25519MLKEM768
$ openssl s_client -connect ${DOCKBERT_DOMAIN}:443 -servername ${DOCKBERT_DOMAIN} -groups X25519 </dev/null
# Dashboard-Host: muss mit "handshake failure" scheitern
```

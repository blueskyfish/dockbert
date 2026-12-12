![Dockbert](logo.png)

# Dockbert

> A simple [Traefik][traefik] Setup (Traefik **v3.8.2**, gepinnt).

## Table of Content

- [Requirement](#requirement)
- [Configuration](#configuration)
- [Setup](#setup)
- [Start and Stop](#start-and-stop)
- [Basic Auth User](#basic-auth-user)
- [Let's Encrypt](#lets-encrypt)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [Copyright](#copyright)
- [License](#license)

## Requirement

- A linux server (e.g Debian or Ubuntu)
- [Docker CE][docker] with the Compose plugin (`docker compose`) installed in the server
- User are able to run docker commands
- The Apache utils and program `htpasswd` for generates the basic auth

## Configuration

The docker compose files is required some environment variables for start the Traefik service.

- `DOCKBERT_DOMAIN` The domain for the dashboard. Use a dedicated host (e.g. `traefik.example.org`) that no app uses:
  the dashboard takes over `/api` and `/dashboard` there, and its post-quantum-only TLS option applies to the whole host.
- `DOCKBERT_CONTAINER_NAME` The container name. This is optional, default `dockbert_traefik`.
- `DOCKBERT_USERS_FILE` The file with the user authorization (see section [Basic Auth User](#basic-auth-user))
- `DOCKBERT_ACME_EMAIL` The email address for [Let's Encrypt][letsencrypt]
- `DOCKBERT_ACME_PATH` The directory where saving the [Let's Encrypt][letsencrypt] the data

> The environment variables are setting in different kind:
>
> - Add a file `dockbert.env` in the user home directory
> - Set the environment variables in the bash or other initial RC files

## Setup

- Create network **dockbert_net**. `docker network create dockbert_net`
  (Upgrading from the old `dockbert-net` network? See [Migration Notes](docs/migration-notes.md#umbenennung-von-netzwerk-und-container).)
- Define the Environment variables
- Add bash script `dockbert` to the **PATH** for simplify start and stop the **dockbert traefik**,
  e.g. `ln -s "$(pwd)/dockbert" ~/.local/bin/dockbert` in the project folder.
  The script always switches into its project folder (also through a symlink), so it works from any directory.

## Start and Stop

The bash script `dockbert` is help to start and / or stop the **dockbert traefik**

**Show the help / usage**

```shell
$ dockbert help
```

**Start the service**

```shell
$ dockbert start
```

**Stop the service**

```shell
$ dockbert stop
```

## Basic Auth User

> The dashboard is secured with BasicAuth. See [Traefik BasicAuth](https://doc.traefik.io/traefik/middlewares/http/basicauth/).
> To do this, create a file on the Docker host with apache `htpasswd`.
>
> The environment `DOCKBERT_USERS_FILE` is linked with this file

**Example**

The user file `${HOME}/etc/users.passwd`.

```shell
$ htpasswd -cB ${HOME}/etc/users.passwd sarah   # prompts for the password (bcrypt)
```

## Let's Encrypt

> The configuration of the certificate directory is defined via the environment `DOCKBERT_ACME_PATH`.
> An email address is also required for this purpose via environment `DOCKBERT_ACME_EMAIL`.
>
> Since Traefik v3 is used a permanent HTTP→HTTPS redirect is configured globally
> ([Entrypoints Redirections](https://doc.traefik.io/traefik/routing/entrypoints/)).

**Example**

The directory `${HOME}/etc/traefik/acme` contains the acme.json file

```shell
$ mkdir -p ${HOME}/etc/traefik/acme
$ touch ${HOME}/etc/traefik/acme/acme.json
$ chmod 600 ${HOME}/etc/traefik/acme/acme.json
```

> **Note**: The file `acme.json` must have the rights `600` (contains the private certificate keys).
> `dockbert start` and `dockbert debug` refuse to start if the users file or the acme directory is missing, or if `acme.json` has other rights.
> See [Traefik ACME](https://doc.traefik.io/traefik/https/acme/).

## Documentation

Detailed documentation is located in the [docs](docs/) folder:

- [Umsetzungsplan Migration Traefik v3](docs/umstellungsplan-traefik-v3.md)
- [Traefik v3 Compose-Referenz](docs/traefik-v3-compose-reference.md)
- [Let's Encrypt Einrichtung](docs/letsencrypt-setup.md)
- [Migration Notes v2 → v3](docs/migration-notes.md)

## Contributing

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/) and are checked by a
[commitlint](https://commitlint.js.org/) `commit-msg` hook. Enable it once per clone (requires Node.js, only for development):

```shell
$ npm install
```

## Copyright

- Docker & Docker Compose: <https://www.docker.com/>
- Traefik: <https://doc.traefik.io/traefik/v3.8/>
- Logo: <a href="https://www.flaticon.com/free-icons/duck" title="duck icons" target="_blank">Duck icons created by Pixel perfect - Flaticon</a>

## License

```text
Copyright 2022 - 2026 Blueskyfish

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

[docker]: https://www.docker.com/
[traefik]: https://doc.traefik.io/traefik/v3.8/
[letsencrypt]: https://letsencrypt.org/

# Moontower Hub MCP Auth Server

Self-hosted [Keycloak](https://www.keycloak.org/) identity server for  
`Moontower Hub MCP AUTH.` Keycloak provides single sign-on (OpenID Connect, OAuth 2.0, SAML), user  
management and login pages for the applications that are registered with it as  
clients.

## Architecture

```
Browser / client app
        |
        |  HTTPS :443
        v
nginx web server
        |
        |  HTTP  127.0.0.1:8180
        v
keycloak container (listens on :8080)
        |
        |  JDBC  db:5432 (Compose network only)
        v
db container (PostgreSQL 16)  -->  volume "kc_data"
```

- Keycloak is published on the loopback interface only, so it is reachable from
the internet solely through nginx.
- PostgreSQL is not published at all; only the Keycloak container can reach it.
- All persistent state (realms, users, clients, sessions) is in the `kc_data`
volume. On the host, Docker names it `authmoontowercloud_kc_data`.

## Files

| Path                 | Purpose                                                          |
| -------------------- | ---------------------------------------------------------------- |
| `docker-compose.yml` | Defines the `keycloak` and `db` services and the `kc_data` volume |
| `.env`               | Secrets read by Compose. Never commit or share this file          |
| `.env.example`       | Template listing the variables `.env` must define                 |
| `public/`            | Empty web root directory; not used (nginx proxies everything)     |

## Configuration

### Secrets (`.env`)

| Variable         | Used for                                                        |
| ---------------- | --------------------------------------------------------------- |
| `ADMIN_PASSWORD` | Password of the bootstrap admin user `admin`                    |
| `DB_PASSWORD`    | Password of the PostgreSQL user `keycloak` (used by both services) |

`ADMIN_PASSWORD` is only applied when Keycloak starts against a database that has
no admin user yet. Changing it later does not change an existing admin's password.

`DB_PASSWORD` is only applied when the database volume is first initialised.
Changing it later in `.env` without also changing it inside PostgreSQL will stop
Keycloak from connecting.

### Fixed settings (`docker-compose.yml`)

| Setting                        | Value                                | Meaning                                                  |
| ------------------------------ | ------------------------------------ | -------------------------------------------------------- |
| `command`                      | `start`                              | Production mode (not `start-dev`)                        |
| `KC_HOSTNAME`                  | The Moontower Hub MCP Auth server's public hostname | Public hostname used in redirects and token issuer URLs  |
| `KC_PROXY_HEADERS`             | `xforwarded`                         | Trust the `X-Forwarded-*` headers set by nginx           |
| `KC_HTTP_ENABLED`              | `true`                               | Serve plain HTTP, because nginx terminates TLS           |
| `KC_DB` / `KC_DB_URL`          | `postgres` / `jdbc:postgresql://db:5432/keycloak` | Database connection                         |
| `KC_DB_USERNAME`               | `keycloak`                           | Database user                                            |
| `KC_BOOTSTRAP_ADMIN_USERNAME`  | `admin`                              | Name of the initial admin user                           |
| Published port                 | `127.0.0.1:8180` -> `8080`           | Loopback only; nginx proxies to it                       |

## Running

Requirements: Docker with the Compose plugin, and nginx configured as described
under [Reverse proxy](#reverse-proxy).

First-time setup:

```bash
cd /home/user/moontower-hub-mcp-auth
cp .env.example .env      # then fill in both passwords
docker compose up -d
```

Day-to-day commands:

```bash
docker compose ps                  # status of both services
docker compose logs -f keycloak    # follow Keycloak logs
docker compose restart keycloak    # restart Keycloak only
docker compose down                # stop and remove containers (data is kept)
```

`docker compose down -v` also deletes the `kc_data` volume, which destroys every
realm and user. Do not use `-v` unless that is the intent.

After the first start, sign in at the admin console as `admin`, create a
permanent admin account, and delete the bootstrap one.

## Reverse proxy

nginx terminates TLS and forwards requests to Keycloak. On a standard nginx
install (Debian/Ubuntu layout), put the site's `server` block in
`/etc/nginx/sites-available/<site>` and enable it with a symlink in
`/etc/nginx/sites-enabled/`. On layouts without those directories, use
`/etc/nginx/conf.d/<site>.conf` instead.

After any change, test and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

What Keycloak needs from the proxy, inside the HTTPS `server` block:

```nginx
location / {
    proxy_pass http://127.0.0.1:8180;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Port 443;
    proxy_buffer_size 32k;
    proxy_buffers 8 32k;
}
```

The enlarged buffers are needed because Keycloak sends large response headers
(cookies and tokens); with nginx defaults, logins can fail with a 502.

The admin console path, `/admin`, has its own `location` block with an IP
allow-list (`allow <ip>; deny all;`). Requests from any other address get a 403.
To administer Keycloak from a new address, update that allow-list in the nginx
config.

## Useful URLs

Paths are relative to the Moontower Hub MCP Auth server's public address.

| What                         | Path                                                                             |
| ---------------------------- | -------------------------------------------------------------------------------- |
| Admin console (IP-restricted) | `/admin/`                                           |
| Account console for a realm  | `/realms/<realm>/account/`                           |
| OIDC discovery for a realm   | `/realms/<realm>/.well-known/openid-configuration`   |
| Issuer for a realm           | `/realms/<realm>`                                    |

## Backup and restore

Back up the database:

```bash
docker compose exec -T db pg_dump -U keycloak keycloak > keycloak-$(date +%F).sql
```

Restore into an empty database (stop Keycloak first so nothing writes during the
restore):

```bash
docker compose stop keycloak
docker compose exec -T db psql -U keycloak keycloak < keycloak-YYYY-MM-DD.sql
docker compose start keycloak
```

Keep a copy of `.env` with the backups; a dump is of little use without the
matching setup.

## Upgrading

```bash
docker compose exec -T db pg_dump -U keycloak keycloak > before-upgrade.sql
docker compose pull
docker compose up -d
docker compose logs -f keycloak   # watch the database migration finish
```

Keycloak migrates its database schema on start, and that is not reversible
without a backup. Take the dump first.

## Known limitations

- **Unpinned image.** `quay.io/keycloak/keycloak:latest` means any `pull` can
jump a major version. Pinning a specific tag (for example `26.x`) makes
upgrades deliberate.
- **No restart policy.** Neither service sets `restart:`, so the containers stay
down after a host reboot or a Docker restart until `docker compose up -d` is
run again.
- **No health checks.** `depends_on` only orders start-up; Keycloak may start
before PostgreSQL accepts connections.
- **No automated backups.** The dump commands above have to be run or scheduled
manually.

## Troubleshooting

| Symptom                                   | Likely cause and check                                                                 |
| ----------------------------------------- | -------------------------------------------------------------------------------------- |
| 502 Bad Gateway on every page             | Containers are not running. `docker compose ps -a`, then `docker compose up -d`        |
| 403 on `/admin`                           | Your IP is not in the nginx allow-list for `/admin`                                    |
| Redirect loops, `http://` links, "HTTPS required" | `X-Forwarded-*` headers are missing in nginx, or `KC_PROXY_HEADERS` was changed |
| 502 only during login                     | nginx proxy buffers too small; see [Reverse proxy](#reverse-proxy)                     |
| Keycloak exits with a database error      | `DB_PASSWORD` in `.env` no longer matches the one stored in the volume, or `db` is down. `docker compose logs db` |
| Cannot sign in as `admin`                 | The bootstrap password only applies on first start; reset the user from another admin account |

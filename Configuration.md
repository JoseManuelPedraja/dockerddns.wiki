# Configuration

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `DDNS_PORT` | `3000` | Web server port |
| `DDNS_DATA_DIR` | `/app/data` | Data directory |
| `DDNS_SESSION_SECRET` | auto-generated | Session secret (**set this in production**) |
| `DDNS_TRUST_PROXY` | `false` | Enable if behind a reverse proxy |
| `DDNS_DB_TYPE` | `sqlite` | `sqlite`, `mariadb`, `mysql`, or `postgres` |
| `DDNS_DB_HOST` | `localhost` | Database host |
| `DDNS_DB_PORT` | `3306`/`5432` | Database port |
| `DDNS_DB_USER` | `ddns` | Database user |
| `DDNS_DB_PASS` | - | Database password |
| `DDNS_DB_NAME` | `ddns_panel` | Database name |
| `DDNS_DB_URL` | - | Full connection URL (overrides host/port/user/pass/name) |
| `DDNS_ENCRYPTION_KEY` | auto-generated | AES-256 key in hex (64 chars) for encrypting provider credentials |
| `DDNS_METRICS_TOKEN` | - | Bearer token to protect the `/metrics` endpoint |
| `DDNS_DETECTION_TIMEOUT` | `8000` | IP detection timeout in milliseconds |

## Database Options

### SQLite (default)

No configuration needed. Data is stored in `DDNS_DATA_DIR/ddns.db`. Best for single-device deployments (routers, SBCs, home servers).

### MariaDB / MySQL

Set `DDNS_DB_TYPE=mariadb` (or `mysql`) and provide the host, port, user, password, and database name. See [Installation](Installation#docker-compose-with-mariadb) for a full compose example.

### PostgreSQL

Set `DDNS_DB_TYPE=postgres` and provide the connection details. See [Installation](Installation#docker-compose-with-postgresql) for a full compose example.

## Docker Secrets

All environment variables support the `_FILE` suffix pattern for Docker Secrets. Instead of passing the value directly, point to a file containing the secret:

```yaml
services:
  ddns:
    environment:
      - DDNS_SESSION_SECRET_FILE=/run/secrets/session_secret
      - DDNS_DB_PASS_FILE=/run/secrets/db_password
      - DDNS_ENCRYPTION_KEY_FILE=/run/secrets/enc_key
    secrets:
      - session_secret
      - db_password
      - enc_key

secrets:
  session_secret:
    file: ./secrets/session_secret.txt
  db_password:
    file: ./secrets/db_password.txt
  enc_key:
    file: ./secrets/enc_key.txt
```

The `_FILE` variant takes precedence over the plain variable when both are set.

## IP Detection

IP detection is configured globally in **Settings → IP Detection** (the first card on the Settings page). Choose from 5 detection providers:

1. Cloudflare (`cloudflare.com/cdn-cgi/trace`) — default
2. ipify (`api.ipify.org`)
3. icanhazip (`icanhazip.com`)
4. ifconfig (`ifconfig.me`)
5. seeip (`api.seeip.org`)

Use the **Test** button to verify the selected provider returns a valid IP before saving. The setting applies globally to all DDNS updates and dashboard IP display.

Both IPv4 and IPv6 are detected simultaneously for dual-stack (A+AAAA) configurations. Providers that share a single URL for IPv4 and IPv6 (ifconfig, seeip) are forced to resolve via the correct address family using dedicated HTTPS agents, and all results are validated to prevent cross-family contamination.

If detection fails, the system automatically tries the remaining providers in order.

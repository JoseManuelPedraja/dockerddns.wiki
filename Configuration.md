# Configuration

> **[Ver en Español](#español)**

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `DDNS_PORT` | `3000` | Web server port |
| `DDNS_DATA_DIR` | `/app/data` | Data directory |
| `DDNS_SESSION_SECRET` | auto-generated | Session secret (change it in production!) |
| `DDNS_TRUST_PROXY` | `false` | Enable if behind a reverse proxy |
| `DDNS_DB_TYPE` | `sqlite` | `sqlite`, `mariadb`, `mysql`, or `postgres` |
| `DDNS_DB_HOST` | `localhost` | Database host |
| `DDNS_DB_PORT` | `3306`/`5432` | Database port |
| `DDNS_DB_USER` | `ddns` | Database user |
| `DDNS_DB_PASS` | - | Database password |
| `DDNS_DB_NAME` | `ddns_panel` | Database name |
| `DDNS_ENCRYPTION_KEY` | auto-generated | AES-256 key in hex (64 chars) for encrypting provider credentials |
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

DockerDDNS detects your public IP using 5 providers with automatic fallback:

1. Cloudflare (`cloudflare.com/cdn-cgi/trace`)
2. ipify (`api.ipify.org`)
3. icanhazip (`icanhazip.com`)
4. ifconfig (`ifconfig.me`)
5. seeip (`api.seeip.org`)

Both IPv4 and IPv6 are detected simultaneously for dual-stack (A+AAAA) configurations.

---

## Español

# Configuración

## Variables de Entorno

| Variable | Por defecto | Descripción |
|---|---|---|
| `DDNS_PORT` | `3000` | Puerto del servidor web |
| `DDNS_DATA_DIR` | `/app/data` | Directorio de datos |
| `DDNS_SESSION_SECRET` | auto-generado | Secreto de sesión (¡cámbialo en producción!) |
| `DDNS_TRUST_PROXY` | `false` | Activar si usas reverse proxy |
| `DDNS_DB_TYPE` | `sqlite` | `sqlite`, `mariadb`, `mysql` o `postgres` |
| `DDNS_DB_HOST` | `localhost` | Host de la base de datos |
| `DDNS_DB_PORT` | `3306`/`5432` | Puerto de la base de datos |
| `DDNS_DB_USER` | `ddns` | Usuario de la base de datos |
| `DDNS_DB_PASS` | - | Contraseña de la base de datos |
| `DDNS_DB_NAME` | `ddns_panel` | Nombre de la base de datos |
| `DDNS_ENCRYPTION_KEY` | auto-generado | Clave AES-256 en hex (64 chars) para cifrar credenciales |
| `DDNS_DETECTION_TIMEOUT` | `8000` | Timeout de detección de IP en milisegundos |

## Docker Secrets

Todas las variables de entorno soportan el patrón de sufijo `_FILE` para Docker Secrets. En lugar de pasar el valor directamente, apunta a un archivo que contenga el secreto:

```yaml
services:
  ddns:
    environment:
      - DDNS_SESSION_SECRET_FILE=/run/secrets/session_secret
      - DDNS_DB_PASS_FILE=/run/secrets/db_password
    secrets:
      - session_secret
      - db_password

secrets:
  session_secret:
    file: ./secrets/session_secret.txt
  db_password:
    file: ./secrets/db_password.txt
```

La variante `_FILE` tiene prioridad sobre la variable normal cuando ambas están definidas.

## Detección de IP

DockerDDNS detecta tu IP pública usando 5 proveedores con fallback automático: Cloudflare, ipify, icanhazip, ifconfig y seeip. IPv4 e IPv6 se detectan simultáneamente para configuraciones dual-stack (A+AAAA).

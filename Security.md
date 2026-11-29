# Security

> **DockerDDNS is designed for private/internal network use.** Do not expose the panel directly to the public internet without a reverse proxy with HTTPS.

---

## Authentication

- **bcrypt** password hashing (bcryptjs, pure JavaScript — no native dependencies)
- Session-based authentication with configurable secret (`DDNS_SESSION_SECRET`)
- Rate limiting: 20 attempts per 15 minutes on login, 120 requests per minute on API

## Two-Factor Authentication (2FA)

Optional TOTP-based 2FA. Enable it in **Settings → Security** after logging in. Compatible with:
- Google Authenticator
- Authy
- Any TOTP app

## Credential Encryption

All provider credentials (API keys, tokens, passwords) are encrypted at rest using **AES-256-GCM**.

The encryption key is auto-generated on first run and stored in the data directory (`.enc_key`). You can set a custom key with `DDNS_ENCRYPTION_KEY` (64 hex characters) or use Docker Secrets with `DDNS_ENCRYPTION_KEY_FILE`.

## Session Security

- Set `DDNS_SESSION_SECRET` to a random 32+ character string — without it, sessions reset on every container restart
- When `DDNS_TRUST_PROXY=true`, cookies are sent with the `Secure` flag (HTTPS only)
- Cookies use `HttpOnly` and `SameSite=Lax` by default
- Session lifetime: 7 days

## Container Hardening

The Docker image follows security best practices:

- **Non-root user**: Runs as `ddns` (UID 1001)
- **Read-only filesystem**: The container filesystem is read-only (data volume is writable)
- **No new privileges**: `security_opt: no-new-privileges:true`
- **Drop all capabilities**: `cap_drop: ALL`
- **Helmet CSP**: Content Security Policy headers
- **Rate limiting**: Protects against brute-force attacks

Recommended `docker-compose.yml` security settings:

```yaml
security_opt:
  - no-new-privileges:true
cap_drop:
  - ALL
```

## API Tokens

Create API tokens in **Settings → API Tokens** for headless access (scripts, Home Assistant, monitoring tools). Tokens use the format `ddns_<random>` and are hashed with SHA-256 before storage — the plain token is shown only once at creation.

Usage with Bearer authentication:

```bash
curl -H "Authorization: Bearer ddns_your_token_here" \
     http://localhost:3000/api/status
```

Each token records its last usage timestamp. Revoke any token instantly from the Settings page.

## Prometheus Metrics Protection

The `/metrics` endpoint is unauthenticated by default. To restrict access, set `DDNS_METRICS_TOKEN` — Prometheus must then send a Bearer token:

```yaml
scrape_configs:
  - job_name: 'ddns'
    authorization:
      credentials: 'your-metrics-token'
    static_configs:
      - targets: ['ddns:3000']
```

## Deployment Recommendations

1. **Always use a reverse proxy** (Nginx, Traefik, Caddy) with TLS termination — see [Reverse Proxy](Reverse-Proxy)
2. **Bind to localhost or Docker network** — never expose port `3000` directly on a public server (`127.0.0.1:3000` or Docker internal networking)
3. **Set `DDNS_SESSION_SECRET`** — a random string; without it, all sessions are invalidated on restart
4. **Set `DDNS_TRUST_PROXY=true`** — required for correct IP detection and secure cookies behind a proxy
5. **Enable 2FA** — protects against credential stuffing
6. **Use Docker Secrets** for sensitive values (`DDNS_SESSION_SECRET_FILE`, `DDNS_DB_PASS_FILE`)

## Audit Log

All actions are logged: login attempts, provider changes, domain updates, token creation/deletion, and configuration changes. View the audit log in **Settings → Logs**.

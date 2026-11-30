# Security

> **DockerDDNS is designed for private/internal network use only.** Do not expose the panel to the public internet. Access it only from your local network or through a VPN.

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

1. **Keep it on your local network** — DockerDDNS manages DNS credentials; it should never be reachable from the public internet. Use a VPN if you need remote access
2. **Bind to localhost or Docker network** — never expose port `3000` on a public interface (`127.0.0.1:3000` or Docker internal networking only)
3. **Set `DDNS_SESSION_SECRET`** — a random string; without it, all sessions are invalidated on restart
4. **Enable 2FA** — protects against credential stuffing even on a local network
5. **Use Docker Secrets** for sensitive values (`DDNS_SESSION_SECRET_FILE`, `DDNS_DB_PASS_FILE`)

## XSS Protection

All user-provided data (domain names, provider names, tags, IPs, error messages, log entries) is escaped before rendering in the web interface. The `esc()` function sanitizes every dynamic value inserted into HTML via template literals, preventing stored and reflected XSS attacks.

## Settings Whitelist

The `PUT /api/settings` endpoint only accepts keys from a predefined whitelist (`status_page_enabled`, `status_page_title`, `ip_provider`). Any key not in the whitelist is silently ignored, preventing attackers from injecting arbitrary settings. Values are also truncated to 500 characters.

## Prometheus Label Escaping

Domain names used as Prometheus metric labels are escaped (backslashes, double quotes, newlines) to prevent metric injection attacks via crafted domain names.

## Gotify Notification Security

The Gotify integration sends the application token via the `X-Gotify-Key` HTTP header instead of as a URL query parameter, preventing token exposure in server access logs and proxy logs.

## Audit Log

All actions are logged: login attempts, provider changes, domain updates, token creation/deletion, and configuration changes. View the audit log in **Settings → Logs**.

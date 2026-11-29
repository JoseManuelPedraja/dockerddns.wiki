# Security

> **[Ver en Español](#español)**

---

## Authentication

- **bcrypt** password hashing (bcryptjs, pure JavaScript — no native dependencies)
- Session-based authentication with configurable secret (`DDNS_SESSION_SECRET`)
- Rate limiting on login endpoints

## Two-Factor Authentication (2FA)

Optional TOTP-based 2FA. Enable it in **Settings → Security** after logging in. Compatible with:
- Google Authenticator
- Authy
- Any TOTP app

## Credential Encryption

All provider credentials (API keys, tokens, passwords) are encrypted at rest using **AES-256-GCM**.

The encryption key is auto-generated on first run and stored in the data directory. You can set a custom key with `DDNS_ENCRYPTION_KEY` (64 hex characters).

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

## Audit Log

All actions are logged: login attempts, provider changes, domain updates, token creation/deletion, and configuration changes. View the audit log in **Settings → Logs**.

---

## Español

# Seguridad

## Autenticación

- Hash de contraseñas con **bcrypt** (bcryptjs, JavaScript puro)
- Autenticación basada en sesiones con secreto configurable (`DDNS_SESSION_SECRET`)
- Rate limiting en endpoints de login

## Autenticación de Dos Factores (2FA)

2FA opcional basado en TOTP. Actívalo en **Ajustes → Seguridad**. Compatible con Google Authenticator, Authy y cualquier app TOTP.

## Cifrado de Credenciales

Todas las credenciales de proveedores (claves API, tokens, contraseñas) se cifran en reposo con **AES-256-GCM**.

## Hardening del Contenedor

- **Usuario no-root**: Se ejecuta como `ddns` (UID 1001)
- **Sistema de archivos de solo lectura**
- **Sin nuevos privilegios**: `no-new-privileges:true`
- **Sin capabilities**: `cap_drop: ALL`
- **Helmet CSP**: Headers de Content Security Policy
- **Rate limiting**: Protección contra fuerza bruta

## Tokens de API

Crea tokens en **Ajustes → API Tokens** para acceso sin interfaz (scripts, Home Assistant, herramientas de monitoreo). Los tokens usan el formato `ddns_<aleatorio>` y se hashean con SHA-256. El token completo solo se muestra una vez al crearlo.

```bash
curl -H "Authorization: Bearer ddns_tu_token" \
     http://localhost:3000/api/status
```

## Registro de Auditoría

Todas las acciones se registran: intentos de login, cambios en proveedores, actualizaciones de dominios, creación/eliminación de tokens y cambios de configuración.

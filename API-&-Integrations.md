# API & Integrations

> **[Ver en Español](#español)**

---

## REST API

All endpoints require authentication — either a session cookie (web UI) or a Bearer token (see [Security → API Tokens](Security#api-tokens)).

### Status & Health

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/health` | No | Health check — returns `{ status, uptime, db }` |
| `GET` | `/metrics` | No | Prometheus metrics (text format) |
| `GET` | `/api/status` | Yes | Full dashboard status (providers, domains, IPs, version, update info) |
| `GET` | `/api/public/status` | No | Public status page data (must be enabled in Settings) |

### Providers

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/providers` | List configured providers |
| `POST` | `/api/providers` | Add a new provider |
| `PUT` | `/api/providers/:id` | Update a provider |
| `DELETE` | `/api/providers/:id` | Delete a provider |
| `POST` | `/api/providers/:id/update` | Force update all domains of a provider |
| `GET` | `/api/providers/:id/import-domains` | List domains available at provider |

### Domains

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/domains` | List all domains (optional `?provider_id=`) |
| `POST` | `/api/domains` | Add a domain |
| `POST` | `/api/domains/bulk` | Bulk-import domains |
| `PUT` | `/api/domains/:id` | Update a domain (enable/disable, tags, record type) |
| `DELETE` | `/api/domains/:id` | Delete a domain |
| `POST` | `/api/domains/:id/update` | Force update a single domain |
| `GET` | `/api/domains/:id/propagation` | Check DNS propagation via DoH |
| `GET` | `/api/domains/:id/ssl` | Check SSL certificate expiry |

### Notifications, Settings & Tokens

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/notifications` | List notification channels |
| `POST` | `/api/notifications` | Create a notification channel |
| `POST` | `/api/notifications/:id/test` | Send a test notification |
| `GET` | `/api/settings` | Get all settings |
| `PUT` | `/api/settings` | Update settings |
| `GET` | `/api/api-tokens` | List your API tokens |
| `POST` | `/api/api-tokens` | Create a token (returns plain token once) |
| `DELETE` | `/api/api-tokens/:id` | Revoke a token |
| `GET` | `/api/backup` | Export configuration as JSON |
| `POST` | `/api/restore` | Import configuration from JSON |
| `GET` | `/api/ip-history` | IP change history (optional `?days=30&domain_id=`) |
| `GET` | `/api/audit-log` | Audit log entries |

## Prometheus Metrics

The `/metrics` endpoint exposes metrics in Prometheus text format, without authentication:

```
ddns_providers_total 3
ddns_providers_enabled 2
ddns_domains_total 15
ddns_domains_enabled 12
ddns_domains_status{status="ok"} 10
ddns_domains_status{status="error"} 1
ddns_domains_status{status="pending"} 1
ddns_updates_total 547
ddns_updates_success 540
ddns_updates_error 7
ddns_ip_changes_total 23
ddns_domain_last_updated{domain="home.example.com"} 1732876800000
```

### Prometheus Configuration

```yaml
scrape_configs:
  - job_name: 'ddns'
    scrape_interval: 60s
    static_configs:
      - targets: ['ddns:3000']
```

## Home Assistant Integration

Use API tokens with Home Assistant's REST integration:

```yaml
rest:
  - resource: http://ddns:3000/api/status
    headers:
      Authorization: "Bearer ddns_your_token_here"
    scan_interval: 300
    sensor:
      - name: "DDNS Public IP"
        value_template: "{{ value_json.current_ipv4 }}"
      - name: "DDNS Domains OK"
        value_template: "{{ value_json.ok_domains }}"
      - name: "DDNS Errors"
        value_template: "{{ value_json.error_domains }}"
```

---

## Español

# API e Integraciones

## API REST

Todos los endpoints requieren autenticación — cookie de sesión (web UI) o Bearer token (ver [Seguridad → Tokens de API](Security#tokens-de-api)).

### Estado y Salud

| Método | Endpoint | Auth | Descripción |
|--------|----------|------|-------------|
| `GET` | `/health` | No | Health check — devuelve `{ status, uptime, db }` |
| `GET` | `/metrics` | No | Métricas Prometheus (formato texto) |
| `GET` | `/api/status` | Sí | Estado completo del dashboard |
| `GET` | `/api/public/status` | No | Datos de la página de estado pública (debe estar activada) |

### Proveedores

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/api/providers` | Listar proveedores configurados |
| `POST` | `/api/providers` | Añadir proveedor |
| `PUT` | `/api/providers/:id` | Actualizar proveedor |
| `DELETE` | `/api/providers/:id` | Eliminar proveedor |
| `POST` | `/api/providers/:id/update` | Forzar actualización de todos los dominios |

### Dominios

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/api/domains` | Listar dominios |
| `POST` | `/api/domains` | Añadir dominio |
| `PUT` | `/api/domains/:id` | Actualizar dominio (habilitar/deshabilitar, tags, tipo) |
| `DELETE` | `/api/domains/:id` | Eliminar dominio |
| `POST` | `/api/domains/:id/update` | Forzar actualización |
| `GET` | `/api/domains/:id/propagation` | Verificar propagación DNS vía DoH |
| `GET` | `/api/domains/:id/ssl` | Comprobar certificado SSL |

### Tokens, Configuración y Backup

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET/POST/DELETE` | `/api/api-tokens` | Gestión de tokens de API |
| `GET/PUT` | `/api/settings` | Configuración del panel |
| `GET` | `/api/backup` | Exportar configuración |
| `POST` | `/api/restore` | Importar configuración |
| `GET` | `/api/ip-history` | Historial de cambios de IP |

## Métricas Prometheus

El endpoint `/metrics` expone métricas en formato texto de Prometheus, sin autenticación. Configuración de ejemplo para Prometheus:

```yaml
scrape_configs:
  - job_name: 'ddns'
    scrape_interval: 60s
    static_configs:
      - targets: ['ddns:3000']
```

## Integración con Home Assistant

Usa tokens de API con la integración REST de Home Assistant:

```yaml
rest:
  - resource: http://ddns:3000/api/status
    headers:
      Authorization: "Bearer ddns_tu_token"
    scan_interval: 300
    sensor:
      - name: "DDNS IP Pública"
        value_template: "{{ value_json.current_ipv4 }}"
```

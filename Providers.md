# Supported Providers

DockerDDNS supports **30 DDNS providers** out of the box, plus a custom URL option for any compatible provider.

> **[Ver en Español](#español)**

---

## Provider List

| Provider | Type | Auth Method | Auto-Import |
|---|---|---|---|
| ☁️ **Cloudflare** | Full API | API Token | Yes |
| 🦆 **DuckDNS** | Token API | Token | No |
| 🚫 **No-IP** | DynDNS2 | Username/Password | No |
| 🔄 **Dynu** | DynDNS2 | Username/Password | No |
| 🆓 **FreeDNS** | Token API | Update Token | No |
| 🔒 **deSEC.io** | REST API | API Token | Yes |
| 🏢 **GoDaddy** | REST API | API Key + Secret | Yes |
| 💲 **Namecheap** | DynDNS2 | Dynamic DNS Password | No |
| 🇪🇺 **OVH** | DynHost | Username/Password | No |
| 🇪🇸 **DonDNS** | JSON API | Username/API Key | No |
| 🇩🇪 **Strato** | DynDNS2 | Username/Password | No |
| 🇩🇪 **INWX** | DynDNS2 | Username/Password | No |
| 🇨🇭 **Infomaniak** | DynDNS2 | Username/Password | No |
| 🐷 **Porkbun** | REST API | API Key + Secret | No |
| 🇩🇪 **Selfhost.de** | DynDNS2 | Username/Password | No |
| 🔄 **ChangeIP** | DynDNS2 | Username/Password | No |
| 🌐 **Hurricane Electric** | Query String | Password | No |
| 🇫🇷 **Gandi** | LiveDNS v5 | Personal Access Token | No |
| 🟠 **AWS Route 53** | REST API | Access Key + Secret + Hosted Zone | No |
| 🌊 **DigitalOcean** | REST API | Bearer Token | No |
| 🇩🇪 **Hetzner** | REST API | API Token | No |
| 🇩🇪 **Netcup** | JSON-RPC | Customer ID + API Key + Password | No |
| 🇳🇱 **TransIP** | REST API v6 | Login + Bearer Token | No |
| 📡 **nsupdate** | RFC 2136 | TSIG Key File | No |
| ⚡ **PowerDNS** | REST API | X-API-Key | No |
| 🇫🇷 **Scaleway** | REST API | X-Auth-Token | No |
| ☁️ **Google Cloud DNS** | REST API | Service Account (JWT/OAuth2) | No |
| 🔷 **NS1** | REST API | X-NSONE-Key | No |
| 🌙 **LuaDNS** | REST API | Email + API Key (Basic Auth) | No |
| 🔧 **Custom URL** | HTTP GET/POST | Configurable | No |

---

## Provider Details

### Cloudflare

The most feature-rich integration. Uses the Cloudflare API v4 to manage zones and DNS records.

**Fields:**
- `API Token` — Cloudflare API token with DNS edit permissions

**Features:**
- Automatic zone/record import
- Proxy toggle support
- Full CRUD on DNS records

---

### DuckDNS

Free DDNS service providing subdomains under `duckdns.org`.

**Fields:**
- `Token` — Your DuckDNS account token
- `Domains` — Comma-separated list of subdomains

---

### No-IP

Classic DDNS service using the DynDNS2 protocol.

**Fields:**
- `Username` — No-IP account email
- `Password` — No-IP account password

---

### AWS Route 53

Amazon's DNS service with full SigV4 authentication (no AWS SDK dependency).

**Fields:**
- `Access Key ID` — AWS IAM access key
- `Secret Access Key` — AWS IAM secret key
- `Hosted Zone ID` — Route 53 hosted zone identifier
- `Region` — AWS region (default: `us-east-1`)

---

### Google Cloud DNS

GCP Cloud DNS with JWT/OAuth2 service account authentication.

**Fields:**
- `Project ID` — GCP project ID
- `Managed Zone Name` — Cloud DNS managed zone name
- `Service Account Email` — From the service account JSON key
- `Private Key (PEM)` — RSA private key from the service account JSON

---

### nsupdate (RFC 2136)

For self-hosted DNS servers (BIND, PowerDNS, Knot DNS) using the `nsupdate` command-line tool with TSIG authentication.

**Fields:**
- `DNS Server` — IP or hostname of the DNS server
- `TSIG Key File` — Path to the TSIG key file (inside the container)
- `Zone` — DNS zone name
- `TTL` — Record TTL (default: 300)

**Note:** Mount the TSIG key file into the container:
```bash
docker run -d \
  -v /path/to/tsig.key:/app/data/tsig.key:ro \
  ...
```

---

### Custom URL

For any DDNS provider that supports HTTP-based updates.

**Fields:**
- `Update URL` — The full update URL (use `{{ip}}` and `{{domain}}` placeholders)
- `Method` — HTTP method (GET or POST)
- `Headers` — Optional HTTP headers (JSON format)
- `Body` — Optional request body (for POST)
- `Success Pattern` — Regex pattern to match a successful response

---

## Español

# Proveedores Soportados

DockerDDNS soporta **30 proveedores DDNS** de serie, más una opción de URL personalizada para cualquier proveedor compatible.

| Proveedor | Tipo | Autenticación | Auto-importar |
|---|---|---|---|
| ☁️ **Cloudflare** | API completa | Token API | Sí |
| 🦆 **DuckDNS** | Token API | Token | No |
| 🚫 **No-IP** | DynDNS2 | Usuario/Contraseña | No |
| 🔄 **Dynu** | DynDNS2 | Usuario/Contraseña | No |
| 🆓 **FreeDNS** | Token API | Token de actualización | No |
| 🔒 **deSEC.io** | REST API | Token API | Sí |
| 🏢 **GoDaddy** | REST API | API Key + Secret | Sí |
| 💲 **Namecheap** | DynDNS2 | Contraseña Dynamic DNS | No |
| 🇪🇺 **OVH** | DynHost | Usuario/Contraseña | No |
| 🇪🇸 **DonDNS** | JSON API | Usuario/Clave API | No |
| 🇩🇪 **Strato** | DynDNS2 | Usuario/Contraseña | No |
| 🇩🇪 **INWX** | DynDNS2 | Usuario/Contraseña | No |
| 🇨🇭 **Infomaniak** | DynDNS2 | Usuario/Contraseña | No |
| 🐷 **Porkbun** | REST API | API Key + Secret | No |
| 🇩🇪 **Selfhost.de** | DynDNS2 | Usuario/Contraseña | No |
| 🔄 **ChangeIP** | DynDNS2 | Usuario/Contraseña | No |
| 🌐 **Hurricane Electric** | Query String | Contraseña | No |
| 🇫🇷 **Gandi** | LiveDNS v5 | Personal Access Token | No |
| 🟠 **AWS Route 53** | REST API | Access Key + Secret + Hosted Zone | No |
| 🌊 **DigitalOcean** | REST API | Bearer Token | No |
| 🇩🇪 **Hetzner** | REST API | Token API | No |
| 🇩🇪 **Netcup** | JSON-RPC | Customer ID + API Key + Password | No |
| 🇳🇱 **TransIP** | REST API v6 | Login + Bearer Token | No |
| 📡 **nsupdate** | RFC 2136 | TSIG Key File | No |
| ⚡ **PowerDNS** | REST API | X-API-Key | No |
| 🇫🇷 **Scaleway** | REST API | X-Auth-Token | No |
| ☁️ **Google Cloud DNS** | REST API | Cuenta de servicio (JWT/OAuth2) | No |
| 🔷 **NS1** | REST API | X-NSONE-Key | No |
| 🌙 **LuaDNS** | REST API | Email + API Key (Basic Auth) | No |
| 🔧 **Custom URL** | HTTP GET/POST | Configurable | No |

# Development

> **[Ver en Español](#español)**

---

## Local Setup

```bash
git clone https://github.com/JoseManuelPedraja/dockerddns.git
cd dockerddns
npm install
DDNS_DATA_DIR=./data npm run dev
```

Requires **Node.js 20+**.

## Project Structure

```
dockerddns/
├── server/
│   ├── index.js          # Express app entry point
│   ├── auth.js           # Authentication & session management
│   ├── routes/           # API routes
│   ├── providers/        # DDNS provider implementations
│   │   ├── base.js       # DDNSProvider base class
│   │   ├── index.js      # Provider registry & metadata
│   │   ├── cloudflare.js # One file per provider
│   │   └── ...
│   └── services/         # IP detection, scheduler, notifications
├── public/
│   ├── css/app.css       # Styles (dark/light theme)
│   ├── js/app.js         # Single-page app frontend
│   ├── js/i18n.js        # Internationalization (8 languages)
│   └── img/              # Logo and provider icons
├── Dockerfile            # Multi-stage build (amd64 + arm64)
├── docker-compose.yml
└── package.json
```

## Adding a Provider

1. Create `server/providers/yourprovider.js` extending `DDNSProvider`
2. Implement `name`, `label`, `fields`, `update()`, `verify()`, and optionally `listDomains()`
3. Register it in `server/providers/index.js` (import + PROVIDERS + PROVIDER_META)
4. Add a logo to `public/img/providers/yourprovider.png`

## Architecture

- **Backend**: Express.js (ESM modules)
- **Frontend**: Vanilla JS single-page app (no framework)
- **Database**: Knex.js query builder (SQLite/MariaDB/PostgreSQL)
- **Real-time**: WebSocket for live updates
- **Auth**: bcryptjs + express-session + TOTP
- **Build**: Multi-stage Docker (Node.js 20 Alpine)

---

## Español

# Desarrollo

## Configuración Local

```bash
git clone https://github.com/JoseManuelPedraja/dockerddns.git
cd dockerddns
npm install
DDNS_DATA_DIR=./data npm run dev
```

Requiere **Node.js 20+**.

## Añadir un Proveedor

1. Crea `server/providers/tuproveedor.js` extendiendo `DDNSProvider`
2. Implementa `name`, `label`, `fields`, `update()`, `verify()`, y opcionalmente `listDomains()`
3. Regístralo en `server/providers/index.js` (import + PROVIDERS + PROVIDER_META)
4. Añade un logo en `public/img/providers/tuproveedor.png`

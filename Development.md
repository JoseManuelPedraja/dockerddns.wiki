# Development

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
│   ├── server.js         # Express app entry point
│   ├── auth.js           # Authentication & session management
│   ├── config.js         # Environment & Docker Secrets config
│   ├── database.js       # Knex DB, encryption, migrations
│   ├── ddns.js           # DDNS update scheduler
│   ├── metrics.js        # Prometheus metrics
│   ├── sslcheck.js       # SSL certificate checker
│   ├── routes/           # API routes
│   └── providers/        # DDNS provider implementations
│       ├── base.js       # DDNSProvider base class
│       ├── index.js      # Provider registry & metadata
│       ├── cloudflare.js # One file per provider
│       └── ...
├── public/
│   ├── css/app.css       # Styles (dark/light theme)
│   ├── js/app.js         # Single-page app frontend
│   ├── status.html       # Public status page
│   ├── manifest.json     # PWA manifest
│   ├── sw.js             # Service worker
│   └── img/              # Logo and provider icons
├── locales/              # i18n (en, es, fr, de, pt, it, zh, ja)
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
- **Real-time**: WebSocket via Socket.IO
- **Auth**: bcryptjs + express-session + TOTP
- **Build**: Multi-stage Docker (Node.js 20 Alpine)

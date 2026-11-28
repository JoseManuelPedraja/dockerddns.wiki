# Installation

> **[Ver en Español](#español)**

---

## Docker Run

```bash
docker run -d \
  --name ddns-panel \
  -p 3000:3000 \
  -v ddns-data:/app/data \
  ghcr.io/josemanuelpedraja/dockerddns:latest
```

Open `http://your-ip:3000` and complete the setup wizard.

## Docker Compose

```bash
curl -O https://raw.githubusercontent.com/JoseManuelPedraja/dockerddns/main/docker-compose.yml
docker compose up -d
```

## Docker Compose with MariaDB

```yaml
services:
  ddns-panel:
    image: ghcr.io/josemanuelpedraja/dockerddns:latest
    container_name: ddns-panel
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - ddns-data:/app/data
    environment:
      - DDNS_SESSION_SECRET=your-secret-here
      - DDNS_DB_TYPE=mariadb
      - DDNS_DB_HOST=ddns-db
      - DDNS_DB_PORT=3306
      - DDNS_DB_USER=ddns
      - DDNS_DB_PASS=ddns_password
      - DDNS_DB_NAME=ddns_panel
    depends_on:
      ddns-db:
        condition: service_healthy
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL

  ddns-db:
    image: mariadb:11
    container_name: ddns-db
    restart: unless-stopped
    volumes:
      - ddns-db-data:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=root_password
      - MYSQL_DATABASE=ddns_panel
      - MYSQL_USER=ddns
      - MYSQL_PASSWORD=ddns_password
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  ddns-data:
  ddns-db-data:
```

## Docker Compose with PostgreSQL

```yaml
services:
  ddns-panel:
    image: ghcr.io/josemanuelpedraja/dockerddns:latest
    container_name: ddns-panel
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - ddns-data:/app/data
    environment:
      - DDNS_SESSION_SECRET=your-secret-here
      - DDNS_DB_TYPE=postgres
      - DDNS_DB_HOST=ddns-db
      - DDNS_DB_PORT=5432
      - DDNS_DB_USER=ddns
      - DDNS_DB_PASS=ddns_password
      - DDNS_DB_NAME=ddns_panel
    depends_on:
      ddns-db:
        condition: service_healthy
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL

  ddns-db:
    image: postgres:16-alpine
    container_name: ddns-db
    restart: unless-stopped
    volumes:
      - ddns-db-data:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=ddns_panel
      - POSTGRES_USER=ddns
      - POSTGRES_PASSWORD=ddns_password
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ddns -d ddns_panel"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  ddns-data:
  ddns-db-data:
```

---

## Deployment on OpenWrt

DockerDDNS runs perfectly on OpenWrt devices with Docker support (Dockerman), such as NanoPi R5C, NanoPi R6S, and similar ARM64 routers.

### Option 1: Host network mode (recommended)

Host mode avoids DNS resolution issues inside the container and gives direct access to the host network:

```bash
docker run -d \
  --name ddns-panel \
  --network host \
  -v /opt/ddns-data:/app/data \
  ghcr.io/josemanuelpedraja/dockerddns:latest
```

The panel will be accessible on port `3000` of the router's IP (e.g., `http://192.168.1.1:3000`).

### Option 2: Bridge mode with explicit DNS

If you prefer bridge mode with port mapping, you must specify DNS servers because OpenWrt's local resolver (`127.0.0.1:53`) is not reachable from inside Docker containers:

```bash
docker run -d \
  --name ddns-panel \
  --dns 8.8.8.8 \
  --dns 1.1.1.1 \
  -p 3000:3000 \
  -v /opt/ddns-data:/app/data \
  ghcr.io/josemanuelpedraja/dockerddns:latest
```

### File permissions

The container runs as a non-root user (`ddns`, UID 1001). Set the correct ownership on the data directory:

```bash
mkdir -p /opt/ddns-data
chown -R 1001:1001 /opt/ddns-data
```

### Auto-start on boot

If using Dockerman (LuCI → Docker), the container will restart automatically with the `--restart unless-stopped` flag:

```bash
docker update --restart unless-stopped ddns-panel
```

### Resource usage

| Resource | Usage |
|---|---|
| **CPU** | ~0.04% |
| **RAM** | ~37 MB |
| **Disk** | ~180 MB (image) |

---

## Español

# Instalación

## Docker Run

```bash
docker run -d \
  --name ddns-panel \
  -p 3000:3000 \
  -v ddns-data:/app/data \
  ghcr.io/josemanuelpedraja/dockerddns:latest
```

Abre `http://tu-ip:3000` y completa el asistente de configuración.

## Docker Compose

```bash
curl -O https://raw.githubusercontent.com/JoseManuelPedraja/dockerddns/main/docker-compose.yml
docker compose up -d
```

## Despliegue en OpenWrt

DockerDDNS funciona perfectamente en dispositivos OpenWrt con soporte Docker (Dockerman), como NanoPi R5C, NanoPi R6S y routers ARM64 similares.

### Opción 1: Modo host (recomendado)

```bash
docker run -d \
  --name ddns-panel \
  --network host \
  -v /opt/ddns-data:/app/data \
  ghcr.io/josemanuelpedraja/dockerddns:latest
```

### Opción 2: Modo bridge con DNS explícito

```bash
docker run -d \
  --name ddns-panel \
  --dns 8.8.8.8 \
  --dns 1.1.1.1 \
  -p 3000:3000 \
  -v /opt/ddns-data:/app/data \
  ghcr.io/josemanuelpedraja/dockerddns:latest
```

### Permisos de archivos

El contenedor se ejecuta como usuario no-root (`ddns`, UID 1001):

```bash
mkdir -p /opt/ddns-data
chown -R 1001:1001 /opt/ddns-data
```

### Consumo de recursos

| Recurso | Consumo |
|---|---|
| **CPU** | ~0.04% |
| **RAM** | ~37 MB |
| **Disco** | ~180 MB (imagen) |

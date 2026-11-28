# Reverse Proxy

> **[Ver en Español](#español)**

When running DockerDDNS behind a reverse proxy, set `DDNS_TRUST_PROXY=true` to correctly detect client IPs.

---

## Nginx

```nginx
server {
    listen 80;
    server_name ddns.yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

The `Upgrade` and `Connection` headers are required for WebSocket support (real-time updates).

## Traefik

```yaml
# docker-compose.yml labels
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.ddns.rule=Host(`ddns.yourdomain.com`)"
  - "traefik.http.services.ddns.loadbalancer.server.port=3000"
  - "traefik.http.routers.ddns.entrypoints=websecure"
  - "traefik.http.routers.ddns.tls.certresolver=letsencrypt"
```

## Caddy

```
ddns.yourdomain.com {
    reverse_proxy localhost:3000
}
```

Caddy automatically provisions TLS certificates.

## Cloudflare Tunnel

If you use Cloudflare Tunnel (`cloudflared`), point the tunnel to the container:

```bash
cloudflared tunnel --url http://localhost:3000
```

Or in the Cloudflare Zero Trust dashboard, create a tunnel with the public hostname pointing to `http://ddns-panel:3000` (if using the same Docker network).

No special configuration is needed in DockerDDNS — just set `DDNS_TRUST_PROXY=true`.

---

## Español

# Reverse Proxy

Al ejecutar DockerDDNS detrás de un reverse proxy, activa `DDNS_TRUST_PROXY=true` para detectar correctamente las IPs de los clientes.

## Nginx

```nginx
server {
    listen 80;
    server_name ddns.tudominio.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

Los headers `Upgrade` y `Connection` son necesarios para WebSocket (actualizaciones en tiempo real).

## Cloudflare Tunnel

Si usas Cloudflare Tunnel (`cloudflared`), apunta el tunnel al contenedor:

```bash
cloudflared tunnel --url http://localhost:3000
```

No necesitas configuración especial en DockerDDNS — solo activa `DDNS_TRUST_PROXY=true`.

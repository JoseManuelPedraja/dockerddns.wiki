# Features

> **[Ver en Español](#español)**

---

## Update Notifications

The dashboard automatically checks for new releases on GitHub (cached for 6 hours). When a newer version is available, a banner appears at the top of the dashboard with a link to the release page.

## DNS Propagation Check

Click the 🌐 button on any domain to verify DNS propagation across three public resolvers:

- **Cloudflare** (1.1.1.1)
- **Google** (8.8.8.8)
- **Quad9** (9.9.9.9)

Uses DNS-over-HTTPS (DoH) — works inside containers without `dig` or `nslookup`.

## SSL Certificate Monitoring

Click the 🔒 button on any domain to check its SSL certificate:

- Days until expiry (green/yellow/red indicator)
- Issuer and validity dates
- Works with wildcard certificates

## IP History

The dashboard shows a timeline of all IP address changes, filterable by time range (7, 30, or 90 days). Each entry shows the domain, new IP, IP type (v4/v6), provider, and when the change occurred.

## Backup & Restore

Export your entire configuration (providers, domains, notifications, settings) as a JSON file from **Settings → Backup**. Restore it on the same or a different instance — existing items with the same name are skipped to avoid duplicates. Encrypted credentials are preserved as-is (requires the same encryption key to decrypt on restore).

## Domain Tags

Assign comma-separated tags to any domain (e.g., `production, web, internal`). Tags appear as badges in the domains table and can be used to filter the domain list.

## Wildcard DNS

Add wildcard domains like `*.example.com`. They are displayed with a purple "wildcard" badge and work with any provider that supports wildcard records (e.g., Cloudflare, Route53).

## Public Status Page

Enable a public (no authentication) status page at `/status` from **Settings → Public Status Page**. It shows all your domains with their current status in a clean, dark-themed layout. Customizable page title.

## PWA Support

DockerDDNS is installable as a Progressive Web App on mobile and desktop. It includes:

- Web app manifest with icons
- Service worker with network-first caching (offline fallback for static assets)
- Standalone display mode

## Health Check

`GET /health` returns the application status and database connectivity without authentication. Use it for Docker health checks or load balancer probes:

```yaml
healthcheck:
  test: ["CMD", "wget", "-qO-", "http://localhost:3000/health"]
  interval: 30s
  timeout: 5s
  retries: 3
```

---

## Español

# Características

## Notificaciones de Actualización

El dashboard comprueba automáticamente nuevas versiones en GitHub (caché de 6 horas). Cuando hay una versión más reciente, aparece un banner con enlace a la release.

## Verificación de Propagación DNS

Pulsa el botón 🌐 en cualquier dominio para verificar la propagación DNS en tres resolvers públicos: Cloudflare, Google y Quad9. Usa DNS-over-HTTPS (DoH) — funciona dentro de contenedores sin necesidad de `dig`.

## Monitoreo de Certificados SSL

Pulsa el botón 🔒 en cualquier dominio para comprobar su certificado SSL: días hasta el vencimiento, emisor y fechas de validez.

## Historial de IP

El dashboard muestra una línea temporal de todos los cambios de IP, filtrable por rango de tiempo (7, 30 o 90 días).

## Backup y Restauración

Exporta toda tu configuración (proveedores, dominios, notificaciones, ajustes) como JSON desde **Ajustes → Backup**. Restáuralo en la misma o diferente instancia.

## Tags de Dominio

Asigna etiquetas separadas por comas a cualquier dominio (ej: `produccion, web, interno`). Los tags aparecen como badges y permiten filtrar la lista de dominios.

## DNS Wildcard

Añade dominios wildcard como `*.example.com`. Se muestran con un badge "wildcard" y funcionan con cualquier proveedor que soporte registros wildcard.

## Página de Estado Pública

Activa una página de estado pública (sin autenticación) en `/status` desde **Ajustes → Página de Estado Pública**. Muestra todos tus dominios con su estado actual.

## Soporte PWA

DockerDDNS es instalable como Progressive Web App en móvil y escritorio. Incluye manifest, service worker con caché network-first y modo standalone.

## Health Check

`GET /health` devuelve el estado de la aplicación y conectividad de la base de datos sin autenticación. Úsalo para health checks de Docker o balanceadores de carga.

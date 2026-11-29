# Features

---

## Update Notifications

The dashboard automatically checks for new releases on GitHub (cached for 6 hours). When a newer version is available, a banner appears at the top of the dashboard with a link to the release page.

## DNS Propagation Check

Click the globe button on any domain to verify DNS propagation across three public resolvers:

- **Cloudflare** (1.1.1.1)
- **Google** (8.8.8.8)
- **Quad9** (9.9.9.9)

Uses DNS-over-HTTPS (DoH) directly from the browser — works without `dig` or `nslookup` and avoids container networking issues.

## SSL Certificate Monitoring

Click the lock button on any domain to check its SSL certificate:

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

## Status Page

Enable a status page at `/status` from **Settings → Public Status Page**. It shows all your domains with their current status in a clean, dark-themed layout. Customizable page title. This page does not require authentication, so it should only be used on internal networks.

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

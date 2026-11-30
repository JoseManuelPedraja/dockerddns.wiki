# Features

---

## Update Notifications

The dashboard automatically checks for new releases on GitHub (cached for 6 hours). When a newer version is available, a banner appears at the top of the dashboard with a link to the release page.

## DNS Propagation Check

Click the globe button on any domain to verify DNS propagation across three public resolvers:

- **Cloudflare** (1.1.1.1)
- **Google** (8.8.8.8)
- **Quad9** (9.9.9.9)

Results are shown in a styled modal with match/mismatch/timeout status for each resolver, the expected IP, and the IPs actually returned. Queries run server-side using DNS-over-HTTPS (DoH), avoiding CORS issues and working reliably behind firewalls.

## SSL Certificate Monitoring

Click the lock button on any domain to check its SSL certificate:

- Days until expiry (green/yellow/red indicator)
- Issuer, validity dates, serial number, and fingerprint
- Subject Alternative Names (SANs) display
- Works with wildcard certificates

Results are shown in a styled modal with clear visual indicators.

## Domain Editing

Click the edit button on any domain to modify its settings inline — change the domain name, provider, record type, TTL, proxy status, or tags without deleting and recreating.

## Colored Domain Tags

Assign comma-separated tags to any domain (e.g., `production, web, internal`). Each tag gets a consistent color based on its name (from a palette of 10 colors). Tags appear as colored badges in the domains table and can be used to filter the domain list. A live preview of tag colors appears in the domain modal as you type.

## Provider Account Name

The domains table shows the provider account name below the provider badge, making it easy to distinguish between multiple accounts on the same provider (e.g., two Cloudflare accounts).

## Global IP Detection Settings

IP detection is configured globally in **Settings → IP Detection** (the first card on the page), not per-provider. Choose from 5 detection providers (Cloudflare, ipify, icanhazip, ifconfig, seeip) with a **Test** button to verify detection works. The setting applies to all DDNS updates and dashboard IP display.

On dual-stack networks, providers that share a single URL for IPv4 and IPv6 (ifconfig, seeip) are forced to resolve via the correct address family using dedicated HTTPS agents, preventing incorrect IP detection. Additionally, all detection results are validated — an IPv4 address returned for an IPv6 request (and vice versa) is rejected and the next provider in the fallback chain is tried.

## IPv6 Display

The dashboard IPv6 card shows "IPv6 not available" (dimmed) when no IPv6 address is detected, instead of incorrectly displaying the IPv4 address.

## IP History

The dashboard shows a timeline of all IP address changes, filterable by time range (7, 30, or 90 days). Each entry shows the domain, new IP, IP type (v4/v6), provider, and when the change occurred.

## Wildcard DNS

Add wildcard domains like `*.example.com`. They are displayed with a purple "wildcard" badge and work with any provider that supports wildcard records (e.g., Cloudflare, Route53).

## Backup & Restore

Export your entire configuration (providers, domains, notifications, settings) as a JSON file from **Settings → Backup**. Restore it on the same or a different instance — existing items with the same name are skipped to avoid duplicates. Encrypted credentials are preserved as-is (requires the same encryption key to decrypt on restore).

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

# Notifications

DockerDDNS supports **9 notification channels** to alert you when your IP changes, an update fails, or other events occur.

---

## Supported Channels

| Channel | Configuration |
|---|---|
| **Telegram** | Bot Token + Chat ID |
| **Discord** | Webhook URL |
| **Slack** | Webhook URL |
| **Email (SMTP)** | SMTP host, port, user, password, from/to addresses |
| **ntfy** | Server URL + Topic |
| **Webhook** | Custom URL + method + headers |
| **Gotify** | Server URL + App Token |
| **Pushover** | User Key + App Token |
| **Matrix** | Homeserver URL + Access Token + Room ID |

## Setup

1. Go to **Notifications** in the web panel
2. Click **+ Add Channel**
3. Select the channel type and fill in the credentials
4. Use **Test** to verify the configuration
5. Enable/disable channels individually

## Events

Notifications are sent for:
- IP address changes (IPv4 and/or IPv6)
- DNS update failures
- Provider connectivity issues

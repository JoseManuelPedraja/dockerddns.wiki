# Notifications

> **[Ver en Español](#español)**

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

---

## Español

# Notificaciones

DockerDDNS soporta **9 canales de notificación** para alertarte cuando tu IP cambia, una actualización falla u otros eventos ocurren.

## Canales Soportados

| Canal | Configuración |
|---|---|
| **Telegram** | Bot Token + Chat ID |
| **Discord** | URL de Webhook |
| **Slack** | URL de Webhook |
| **Email (SMTP)** | Host SMTP, puerto, usuario, contraseña, direcciones de/para |
| **ntfy** | URL del servidor + Topic |
| **Webhook** | URL + método + headers |
| **Gotify** | URL del servidor + Token de app |
| **Pushover** | User Key + App Token |
| **Matrix** | URL del homeserver + Access Token + Room ID |

## Configuración

1. Ve a **Notificaciones** en el panel web
2. Haz clic en **+ Añadir Canal**
3. Selecciona el tipo de canal y rellena las credenciales
4. Usa **Test** para verificar la configuración
5. Activa/desactiva canales individualmente

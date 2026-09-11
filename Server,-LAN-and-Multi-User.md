# Server, LAN and Multi-User

MooshieUI can run as a headless web server that serves the same Svelte UI over your network, including a dedicated mobile layout for phones and tablets.

## Running the server

See [[Installation]] for Docker and remote-ComfyUI setup. The desktop app's browser server binds `127.0.0.1` when LAN access is off and `0.0.0.0` when it is on. The headless server always enables LAN access and binds all interfaces. The default internal port is `3200`; the supplied Compose file's `MOOSHIEUI_PORT` sets the published host port. Outside Compose, the internal port comes from `ui_server_port` in the app config.

The desktop browser-mode heartbeat watchdog can shut down the app after its browser closes; LAN mode disables that idle shutdown. The headless server runs independently of any browser tab.

## Roles and permissions

Four roles control what each user can do:

| Role | Capabilities |
|------|--------------|
| **Admin** | Full control. Localhost is always admin; a LAN account can also be promoted. Admins use the shared root gallery. |
| **Moderator** | Full settings except generation mode, LAN toggle, and paths. |
| **User** | Generate and use their own gallery. |
| **Anonymous** | Unauthenticated remote visitor; must sign in to use protected commands and gallery resources. |

Other multi-user behavior:

- Per-user gallery isolation. Each user and moderator account gets its own gallery folder; only admins see the shared root gallery.
- To reach the desktop gallery from a phone, promote that login: open the account's gear menu in Settings > LAN and press **Make Admin** (**Revoke Admin** undoes it). The user refreshes the page afterwards. Images already generated under the account stay in its own folder. An admin cannot change its own role.
- Regular users and moderators each manage their own encrypted NovelAI key in Settings > NovelAI. Admins use the instance owner's key. See [[NovelAI Backend]] for key storage and account promotion behavior.
- Per-user storage limit (default 1 GB).
- User/moderator gallery images and videos expire after 7 days by default; an admin can disable this with **Never auto-delete gallery images** in Settings > Gallery. The shared root gallery is exempt from automatic expiry.
- Non-admin users can submit model-download requests for admin/moderator approval (see [[Models and the Model Hub]]).

## Authentication

- Bearer-token auth for API requests.
- Passwords hashed with Argon2id, with an upgrade path from legacy SHA-256 hashes.
- Account lockout after 15 failed logins (15-minute lockout).
- Sessions last 7 days.
- Bootstrap the first admin with `MOOSHIEUI_ADMIN_USER` / `MOOSHIEUI_ADMIN_PASS` before the first server launch. Empty or short passwords and `changeme` are not accepted. Existing accounts keep their stored password when these environment variables change; there is no public self-registration.

Role resolution trusts the connection's socket address: direct loopback connections are admin even without a token. If a reverse proxy connects over loopback, that also reaches this trusted path. A deployment that needs per-account isolation must preserve the remote-authenticated path; do not assume forwarded headers change the role calculation.

Personal NovelAI credentials are encrypted in the data directory. Preserve the generated `secrets.key`, or supply a persistent `MOOSHIEUI_SECRET_KEY` (base64-encoded 32 bytes) to the server process. In Docker, setting an extra value in `.env` alone does not pass it into the container: add it to the service's `environment` or your deployment's secret configuration. See [[NovelAI Backend]].

## Auto-update

- **Desktop** - the updater checks GitHub releases, shows a dismissable banner, downloads with a progress bar, and offers "Restart Now."
- **Browser/LAN** - the client polls the server for a newer build; admins and moderators see a banner when a server update is available.

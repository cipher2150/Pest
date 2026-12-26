<p align="center">
  <img src="assets/butterfly-banner.svg" width="100%" alt="pest: butterflies drifting across a pastel sky">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/node-%E2%89%A518-8fbf7f?style=flat-square" alt="Node 18 or newer">
  <img src="https://img.shields.io/badge/dependencies-express_only-7fb8e0?style=flat-square" alt="Express is the only dependency">
  <img src="https://img.shields.io/badge/ping-every_10_min-e8742c?style=flat-square" alt="Pings every 10 minutes">
  <img src="https://img.shields.io/badge/deploy-Render-b89ad9?style=flat-square" alt="Deploys to Render">
</p>

<p align="center">
  <em>A tiny keepalive pinger. Give it a link and it keeps it fluttering,<br>so your Render free-tier app doesn't doze off.</em>
</p>

<p align="center">
  <a href="#-why-it-exists">Why</a> ·
  <a href="#-what-it-does">Features</a> ·
  <a href="#-take-flight">Quickstart</a> ·
  <a href="#-the-life-cycle-of-a-ping">How it works</a> ·
  <a href="#-api">API</a> ·
  <a href="#-leave-the-cocoon-deploy">Deploy</a> ·
  <a href="#-fragile-wings">Limitations</a>
</p>

<p align="center"><img src="assets/butterfly-divider.svg" width="100%" alt=""></p>

## 🦋 Why it exists

Render's free tier spins down a web service after 15 minutes without traffic, and the next visitor waits while it wakes up. **pest** pings itself, and any other URLs you give it, every 10 minutes.

## 🌸 What it does

| | |
|---|---|
| 🦋 **Self-ping** | Hits its own `/healthz` on a timer (when `RENDER_EXTERNAL_URL` is set) |
| 🌼 **Link pinger** | Add URLs in the web UI and see each one's last status and latency |
| 🛡️ **SSRF checks** | Rejects URLs that resolve to localhost, private ranges or the cloud metadata address (`169.254.169.254`) |
| 🍃 **No database** | Links are saved to a flat JSON file |
| 🪶 **Featherweight** | One dependency: Express |
| ✨ **A sky full of wings** | 14 butterflies drift across the web UI, and hold still if you prefer reduced motion |

## 🌷 Take flight

```bash
npm install
npm start        # listens on $PORT, default 3000
```

Open <http://localhost:3000>, add a URL, and it gets its first ping within 10 minutes. The page refreshes the list every 30 seconds.

Run the self-checks (each file in `lib/` doubles as its own test; the SSRF check needs network access):

```bash
npm test
```

## 🐛 The life cycle of a ping

```mermaid
flowchart LR
    A([🥚 You add a URL]) --> B{🐛 Safe to visit?}
    B -- no --> C([🍂 Rejected])
    B -- yes --> D([🫘 Saved to links.json])
    D --> E([🦋 Pinged every 10 min])
    E --> F([🌸 Status and latency shown])
```

- The first cycle runs 5 seconds after startup, then every 10 minutes.
- Each ping times out after 10 seconds.
- Redirects are not followed. Any status below 400 counts as `ok`.

## 🌿 The garden map

```text
server.js            Express app and routes
lib/scheduler.js     the 10-minute ping cycle
lib/ssrf.js          URL validation
lib/store.js         JSON-file link storage
public/index.html    the web UI
public/butterflies/  the 14 residents
render.yaml          Render deploy config
```

## 🌼 API

| Method | Path | Description |
|---|---|---|
| `GET` | `/healthz` | Liveness check, also the self-ping target |
| `GET` | `/api/links` | Tracked links with last ping status, plus `selfUrl` |
| `POST` | `/api/links` | Add a URL: `{ "url": "https://..." }` |

`POST` returns `201` when added, `400` for a missing or rejected URL, and `409` for a duplicate.

```bash
curl -X POST http://localhost:3000/api/links \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://your-app.onrender.com"}'
```

## 🏵️ Leave the cocoon (deploy)

Push the repo to GitHub and create a Blueprint on Render. [`render.yaml`](render.yaml) builds with `npm install`, starts with `node server.js` and health-checks `/healthz`.

## 🥀 Fragile wings

- **No login.** Anyone who can open the page can see the links and add more.
- **No delete button.** To remove a link, edit `data/links.json` and restart.
- **The list is temporary on Render.** It lives on ephemeral disk, so a redeploy, restart or spin-down can reset it.
- **URLs are checked once,** when added, so DNS rebinding isn't caught. The blocklist covers common private ranges, not every reserved one.
- **It can't wake itself.** If the service is already asleep, it needs an outside visit to start pinging again.
- **Free hours are limited.** Staying awake uses up Render's monthly free instance hours.

<p align="center"><img src="assets/butterfly-divider.svg" width="100%" alt=""></p>

<p align="center"><sub>Made for small apps that deserve to stay awake. 🦋</sub></p>

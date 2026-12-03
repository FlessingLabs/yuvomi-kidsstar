# KidsStar for Yuvomi – Kids & Stars

A [Yuvomi](https://github.com/FlessingLabs/yuvomi) module in which children earn stars for everyday actions and redeem them in a star shop:

**do an action → parents confirm (optional) → earn stars → save for a wish → redeem in the star shop → parents hand over the gift.**

* Actions with symbol, stars, weekdays, times per day, once or repeating, with or without approval; six editable templates.
* Per-child balance and history (available, reserved, every booking with reason and time). Bonus stars and visible corrections; never a negative balance, no penalties.
* Star shop with pictures, price, availability and per-child visibility; children's wishes priced or declined by parents; savings goal ("You have 24 of 40 stars. 16 more to go.").
* Redeeming reserves the stars atomically; parents approve or decline and mark the gift as handed over. Price and title are snapshotted.
* **Hallway tablet "Who are you?"** for children who cannot read yet: picture tiles, optional four-symbol picture code, profile switch and idle timeout, with its own KidsStar-only device pairing (no Yuvomi login on the tablet).
* Uses Yuvomi's login, family roles, permissions (`ext:kidsstar`), page layout, light/dark mode, German and English, dashboard tile. Self-hosted, no tracking, no cloud, no CDN.

Two parts: `module/` (installed into Yuvomi) and `sidecar/` (a small service with its own SQLite database, running beside Yuvomi). **Yuvomi's module installer installs only `module/`; it does not deploy the service.** Yuvomi itself stays unchanged.

## Setup

You need both parts: the **service** (a Docker container next to Yuvomi) and the **module** (installed in Yuvomi). Without the service the KidsStar page shows "KidsStar service not reachable".

### 1. Run the service

**Docker Compose** – [deploy/docker-compose.yml](deploy/docker-compose.yml):

```sh
cd deploy && mkdir -p secrets && touch secrets/kidsstar_api_token
YUVOMI_URL=http://yuvomi:3000 docker compose up -d
curl http://localhost:8089/api/extensions/kidsstar/health   # {"data":{"ok":true,...}}
```

**Unraid** – Docker → Add Container → Template URL `https://raw.githubusercontent.com/FlessingLabs/yuvomi-kidsstar/main/deploy/unraid/kidsstar.xml`.

**Without a container** – Node ≥ 22.13, no npm install needed: `PORT=8089 DATA_DIR=/var/lib/kidsstar YUVOMI_URL=http://127.0.0.1:3000 node sidecar/src/main.js`

| Variable | Default | Meaning |
|---|---|---|
| `YUVOMI_URL` | `http://yuvomi:3000` | how the service reaches Yuvomi (same Docker network: `http://yuvomi:3000`, otherwise e.g. `http://192.168.1.10:3000`) |
| `PROXY_YUVOMI` | `true` | `true` = mode A, `false` = mode B (see step 2) |
| `DATA_DIR` | `/data` | database and pictures – include it in your backups |
| `YUVOMI_API_TOKEN` / `_FILE` | empty | only for the hallway tablet (step 4) |
| `PUBLIC_ORIGIN` | empty | your public Yuvomi address, only if saving fails with `origin_mismatch` |
| `TZ` | `Europe/Berlin` | fallback time zone until Yuvomi's household time zone is known |

### 2. Put Yuvomi and KidsStar on one address

The browser must reach Yuvomi and `/api/extensions/kidsstar/` under the **same address**, so Yuvomi's login cookie reaches the service. Pick one:

* **Mode A – no reverse proxy of your own:** keep `PROXY_YUVOMI=true` and open Yuvomi through the KidsStar port from now on (`http://<server>:8089`). KidsStar answers `/api/extensions/kidsstar/` itself and forwards everything else unchanged to Yuvomi.
* **Mode B – you already have a reverse proxy** (Caddy, nginx, Traefik, Nginx Proxy Manager): set `PROXY_YUVOMI=false` and route **only** `/api/extensions/kidsstar/` to the service; everything else stays on Yuvomi. Examples: [deploy/proxy/](deploy/proxy/). In Nginx Proxy Manager add a *Custom location* `/api/extensions/kidsstar/` → `http://<server>:8089` on Yuvomi's proxy host, with these lines in its advanced field, and leave "Cache Assets" off:
  ```
  proxy_set_header X-Forwarded-Host $host;
  proxy_set_header X-Forwarded-Proto $scheme;
  client_max_body_size 4m;
  add_header Cache-Control "no-store" always;
  ```

Check: `https://<your-yuvomi>/api/extensions/kidsstar/health` must show `{"data":{"ok":true,...}}`. If it shows Yuvomi's `{"error":"Not found."}`, the request does not reach the service yet.

### 3. Install and enable the module

1. As admin: **Settings → Modules → Add custom module** → `FlessingLabs/yuvomi-kidsstar` (Yuvomi needs `MODULES_ALLOW_WEB_INSTALL=true`; alternatively copy the `module/` folder to `<Yuvomi modules dir>/kidsstar` and restart Yuvomi).
2. **Settings → Modules** → switch KidsStar on in the household's modules. A module installed from the web starts switched off.
3. **Family roles** (Settings → Family): children need the role **Child**, parents **Dad/Mom/Parent** (admins always count as parents).
4. Open **Kids & Stars** in the menu: create actions from the templates and add rewards to the shop. Optional: dashboard tile "Stars", permissions under Settings → Household → Roles & permissions.

### 4. Hallway tablet (optional)

For a shared tablet where children pick their picture instead of logging in: create a Yuvomi API token (Settings → Household → API access) with exactly the scopes `ext:kidsstar:read` and `family:read`, give it to the service as `YUVOMI_API_TOKEN` and restart it. Then KidsStar → tab *Tablet* → *Pair tablet*, and enter the code shown on the tablet at `https://<your-yuvomi>/api/extensions/kidsstar/tablet/`.

### Update and backup

Update the module by installing it again from GitHub (switch it on again afterwards) and the service by pulling the new image; migrations run on start. Back up with `docker exec -u node kidsstar node src/backup.js backup` (writes to `/data/backups/`) or by copying the stopped data directory.

## Documentation

German: [docs/BETRIEB.md](docs/BETRIEB.md) – setup, reverse proxy, activation, updates, hallway tablet, backup and restore · [docs/ARCHITEKTUR.md](docs/ARCHITEKTUR.md) – architecture, and why KidsStar keeps its own ledger instead of Yuvomi's rewards · [docs/TESTS.md](docs/TESTS.md) – what was tested and known limitations.

Tested with **Yuvomi 2.86.0 and 2.98.0**. `npm test` runs 75 tests without dependencies; `tools/e2e/run.sh` runs an acceptance pass against a real Yuvomi.

License: MIT

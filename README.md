# Uptime Kuma + AutoKuma — Monitoring Project

Automated monitoring system (Monitoring as Code): monitors are added via code files instead of the UI.

## Structure

```
/opt/uptime-kuma/
├── docker-compose.yml   ← two services: uptime-kuma, autokuma
├── .env                 ← login credentials (excluded from Git)
├── data/                ← account + monitors data (auto-created on first run)
└── monitors.config/     ← JSON files: Tags + Groups + Monitors
```

`data/` is a plain Bind Mount folder (not a Docker Volume) — protected from `docker compose down -v`, and Docker creates it automatically if it doesn't exist, with no manual setup needed.

---

## Password — The Golden Rule

There are two separate sources, each with its own role:

| Source | Who uses it |
|---|---|
| `data/uptime-kuma/kuma.db` | Uptime Kuma itself (login from the browser) |
| `.env` | autokuma only (so it can connect using the same account) |

⚠️ Do not edit `kuma.db` directly — the UI does the same thing with one click, safely.

## Password Scenarios — How It's Stored in Each Case

### Scenario 1: A brand new server (without transferring `data/`)
1. `docker compose up -d` → Docker automatically creates an empty `data/`
2. Open the browser for the first time → set a Username/Password of your choice
3. Uptime Kuma automatically saves them (hashed) in `data/uptime-kuma/kuma.db`
4. Copy the same two values manually into `.env`
5. `docker compose up -d` again → autokuma reads from `.env` and connects successfully

### Scenario 2: Moving an existing server (with `data/`)
1. Transfer the whole `data/` folder (it already contains `kuma.db` with the account and password)
2. Transfer `.env` with the same old values
3. `docker compose up -d` → works immediately with the same account, no extra steps

### Scenario 3: Changing the password on a server that's already running
1. From the UI: your account icon ← Settings ← Security ← enter the new password
2. Uptime Kuma automatically updates `kuma.db` with the new value
3. Go back and manually update the same value in `.env`
4. `docker compose up -d` → so autokuma picks up the new value and connects

⚠️ If you skip steps 3-4, the UI keeps working fine with the new password, but **autokuma breaks** (`authIncorrectCreds` error) because it's still trying to connect with the old value written in `.env`.

---

## Monitor Files Structure

Each file under `monitors.config/` is a list (Array); each item gets its index based on its position (`filename[0]`, `[1]`...).

- Tags must be defined as a standalone item first, before any monitor uses them
- Any new addition goes **at the end of the list only** (adding in the middle breaks the links)

## Note on Logs

`autokuma` only prints a message the first time it makes an actual change — its silence afterward means everything is in sync, not a malfunction.

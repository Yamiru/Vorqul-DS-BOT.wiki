# Vorqul DS BOT: install guide

**Web:** [vorqul.com](https://vorqul.com)

**Version:** 1.0.0

**Author:** Yamiru


This guide walks through the install in order: Get a Discord bot token, pick
a database, install the runtime on your platform of choice, configure `.env`
Once you start it, turn on the dashboard if you want one. Do the steps in
order - later steps assume the earlier ones are done.

## Contents

1. [Requirements](#requirements)
2. [Step 1: Create the Discord application.](#step-1-create-the-discord-application)
3. [Step 2: Pick a database](#step-2-pick-a-database)
4. [Step 3: Install the bot.](#step-3-install-the-bot)
- [3A. Pterodactyl](#3a-pterodactyl)
- [3B. VPS / Linux](#3b-vps--linux)
- [3C. Windows](#3c-windows)
5. [Step 4: Configure .env](#step-4-configure-env)
6. [Step 5: First run](#step-5-first-run)
7. [Step 6: Turn on the web dashboard (optional)](#step-6-turn-on-the-web-dashboard-optional)
8. [Troubleshooting](#troubleshooting)
9. [Support](#support)

## Requirements

| Component | Minimum | Recommended |
|-----------|-----------|------------|
| RAM | 512 MB | 1 GB |
| CPU | 1 core | 2 cores |
| Disc | 500 MB | 1 GB |
| Node.js | 18.x | 20.x LTS |
| npm | 9.x | 10.x |

- **Node.js 18+**: [nodejs.org](https://nodejs.org/) - not needed on Pterodactyl; the egg brings its own
- **A database**: optional, JSON (nothing to install) or MySQL/MariaDB – decided in Step 2
- **Git** (optional), only useful if you want to pull updates instead of re-uploading a zip

## Step 1: Create the Discord application

### 1.1 Create the application

1. Go to the [Discord Developer Portal.](https://discord.com/developers/applications)
2. Click **"New Application"**, give it a name (for example, "Vorqul DS BOT"), click **"Create"**

### 1.2 Create the bot and get its token

1. In the left menu, click **"Bot".**
2. Click **"Add Bot"**, then **"Yes, do it!"**
3. Under **TOKEN**, click **"Reset Token"** and copy it somewhere safe.
 > Treat this token like a password. Never share it or commit it anywhere public.

### 1.3 Turn on the privileged intents

Still on the **Bot** page, under **Privileged Gateway Intents**, turn on all three:
- **PRESENCE INTENT**
- **SERVER MEMBERS INTEND**
- **MESSAGE CONTENT INTENT** (needed for the `!` prefix commands and automod)

### 1.4 Invite the bot to your server

1. In the left menu, click **"OAuth2"** then **"URL Generator".**
2. Under **SCOPES**, check `bot` and `applications.commands`
3. Under **BOT PERMISSIONS**, check **Administrator** (or pick specific permissions if you'd rather scope it down).
4. Copy the generated URL, open it, pick your server, and click **"Authorise".**

### 1.5 (Optional) Get the client ID and secret for the dashboard.

Only needed if you plan to run the web dashboard.

1. In the left menu, click **"OAuth2"** then **"General".**
2. Copy the **CLIENT ID.**
3. Click **"Reset Secret"** and copy the **CLIENT SECRET.**
4. Under **Redirects**, add every address you'll actually use, for example:
 ```
 http://localhost:3000/api/auth/callback/discord
 https://your-domain.example/api/auth/callback/discord
 ```

You now have Discord-side: a bot token and, optionally, a client ID/secret. Keep them for Step 4.

## Step 2: Pick a database

The bot supports two working backends. Decide now - it's one line in `.env`.

| Type | Setup | Best for |
|-----|-------|----------|
| **JSON** (`DATABASE_TYPE=json`) | None – the bot creates its own files in `./data/json` | Default, small or medium servers |
| **MySQL / MariaDB** (`DATABASE_TYPE=mysql`) | A running MySQL/MariaDB instance | Larger, production servers |


> **MySQL doesn't cover everything.** It only stores runtime data - economy,
> moderation logs, tickets, giveaways, and so on. Per-server settings
> (prefix, language, modules, automod, welcome messages - everything
> configured through `/settings` or the dashboard) always live in
> `<DATA_PATH>/json/guild_settings.json`, no matter which database you pick.

If you picked **JSON**, skip ahead - there's nothing to install. If you picked **MySQL**, do this now:

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y mariadb-server
sudo systemctl start mariadb
sudo mysql_secure_installation
```

```sql
-- Log in, then create the database and a dedicated user
sudo mysql -u root -p

CREATE DATABASE vorqul CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'vorqul'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON vorqul.* TO 'vorqul'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

You'll plug `DB_HOST` / `DB_USER` / `DB_PASSWORD` / `DB_NAME` into `.env` in Step 4.

> **Running on Pterodactyl with the MySQL add-on?** The panel creates the
> database and user for you - use the host/user/password/database it gives
> you (usually `DB_HOST=mysql`, and a `u123_...` / `s123_...` style
> user/database name) instead of the values above.

## Step 3: Install the bot

Pick **one** of the three sections below, depending on where you're running this.

### 3A. Pterodactyl

The project ships its own egg. Use that instead of
a generic Node.js egg - it already has the right Docker image (Node.js 20,
falling back to 18) and the correct startup command and variable list built in.

1. In the Pterodactyl **admin panel**, go to **Nests** and import `egg-vorqul-d-s-bot.json`
2. Create a new server on that egg.
3. Download `Vorqul DS BOT.zip`, upload it via **File Manager**, extract it, then move everything out of the extracted folder into the server root, so it looks like:
 ```
 /home/container/
 ├── bot.py
 ├── start.js
 ├── package.json
 ├── src/
 └── ...
 ```
4. The **Startup Command** is already set to `npm start` by the egg – leave it.
5. In the **Startup** tab, the egg pre-lists its variables (`DISCORD_TOKEN`, `DATABASE_TYPE`, `DASHBOARD_ENABLED`, ...) – you'll fill these in during Step 4; they map directly to ``.
6. Click **Start**. First boot installs dependencies and compiles the TypeScript on its own – that takes a minute or two.

That's the whole install. Go to Step 4 to fill in the values.

### 3B. VPS / Linux

```bash
# Install Node.js 20
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
node --version # v20.x.x
```

```bash
mkdir -p /opt/vorqul
cd /opt/vorqul
# upload Vorqul DS BOT.zip over SFTP/SCP first, then:
unzip "Vorqul DS BOT.zip"
mv "Vorqul DS BOT"/* .
rm -rf "Vorqul DS BOT" "Vorqul DS BOT.zip"

npm install
```

Go to Step 4 to write `.env`, then come back here to start it:

```bash
# A single run, in the foreground
npm start
```

For anything long-running, use PM2 instead of a bare `npm start`:

```bash
sudo npm install -g pm2

pm2 start start.js --name vorqul
pm2 startup # start automatically after a reboot
pm2 save

pm2 logs vorqul # show logs
pm2 restart vorqul # restart
pm2 stop vorqul # stop
pm2 status # status of every process
```

If you're also running the dashboard as its own process (see Step 6), start it as a second PM2 process:

```bash
pm2 start npm --name vorqul-dashboard -- run start:dashboard
```

### 3C. Windows

1. Download and install Node.js from [nodejs.org], and restart your computer.
2. Extract `Vorqul DS BOT.zip` into a folder, for example, `C:\Vorqul DS BOT`
3. Open **Command Prompt** or **PowerShell** in that folder:
 ```cmd
 cd "C:\Vorqul DS BOT"
 npm install
 ```

Go to Step 4 to write `.env`, then:

```cmd
npm start
```

**Tip:** save this as `start.bat` in the same folder for a one-click start:
```batch
@echo off
cd /d "C:\Vorqul DS BOT"
npm start
pause
```

## Step 4: Configure .env

This step is the same regardless of which platform you picked in Step 3 - on
Pterodactyl: these become startup variables in the panel instead of a file.
but they're the same names and values.

If you're not on Pterodactyl:
```bash
cp .env.example .env
nano .env # or notepad .env on Windows
```

Fill in what you collected in Steps 1 and 2:

```env
# ---- Required ----
DISCORD_TOKEN=your_bot_token_here # from Step 1.2

# ---- Database (from Step 2) ----
DATABASE_TYPE=json # or "mysql"
DATA_PATH=./data # per-server settings, logs and secrets always live under here too - not just JSON storage

# Only if DATABASE_TYPE=mysql:
# DB_HOST=localhost
# DB_PORT=3306
# DB_USER=vorqul
# DB_PASSWORD=your_password
# DB_NAME=vorqul

# ---- Bot behaviour ----
BOT_PREFIX=!
BOT_OWNER_ID=your_discord_user_id # comma-separate for more than one owner
NODE_ENV=production
```

Only set the rest if you want the dashboard (Step 6) or an optional
integration:

```env
# ---- Web dashboard (leave DASHBOARD_ENABLED as-is if you don't want one) ----
DASHBOARD_ENABLED=true # defaults to false
DISCORD_CLIENT_ID=your_client_id # from Step 1.5
DISCORD_CLIENT_SECRET=your_client_secret # from Step 1.5
NEXTAUTH_SECRET= # generate with: openssl rand -hex 32
NEXTAUTH_URL= # leave empty, it auto-detects http/https, IP and domain

# Optional: lock dashboard sign-in to specific accounts (comma-separated,
# either or both - they combine). Leave both empty and anyone can sign in.
ALLOWED_EMAILS=
ALLOWED_IDS=

# Optional: shared password screen in front of the whole dashboard
DASHBOARD_PASSWORD=

# ---- Optional integrations ----
TWITCH_CLIENT_ID= # for /feed twitch
TWITCH_CLIENT_SECRET=
```

The full, always-current list with inline comments lives in ``-
This is just the part you actually need to touch for a normal install.

### The other config file: src/config/config.json

Module defaults, automod thresholds, and the embed colour live here instead
of `.env`, and can also be changed per-server from the dashboard later:

```json
{
 "bot": {
 "prefix": "!",
 "defaultLanguage": "en",
 "embedColor": "#5865F2"
 }
}
```

> Supported languages are listed in `src/shared/languages.ts`, not here -
> `config.json`'s own language list is metadata only and isn't read by the
> running bot.

## Step 5: First run

Start the bot the way your platform's Step 3 section showed. On the first
run in order:

1. **Install dependencies** (`npm install`, if it hasn't run yat) - about 1-2 minutes
2. **Compile TypeScript** into JavaScript - about 30 seconds
3. **Initialize the database** - creates the JSON files or MySQL tables
4. **Register slash commands** with Discord
5. Come online

Check it worked:
1. The bot shows as **online** in your Discord server
2. `/ping` replies
3. `/help` lists every command
4. `/info health` shows your server's health score (this needs a few days of activity data to mean much on a brand-new server)

## Step 6: Turn on the web dashboard (optional)

Skip this if you didn't set `DASHBOARD_ENABLED=true` and `DISCORD_CLIENT_ID`/`DISCORD_CLIENT_SECRET` in Step 4.

On Pterodactyl and with plain `npm start`, the dashboard starts together
with the bot automatically once `DASHBOARD_ENABLED=true` is set - nothing
else to do. It listens on `DASHBOARD_PORT` (default `3000`).

Running it by hand (development, or a separate process outside `start.js`):
```bash
npm run dev:dashboard # development, with hot reload
# or
npm run build:dashboard
npm run start:dashboard # production
```

Open it at `http://localhost:3000` (or `http://your-ip:3000` remotely).


## Troubleshooting

### The bot won't start

**"Cannot find module"**
```bash
rm -rf node_modules
npm install
```

**"Invalid token"** - re-check `DISCORD_TOKEN` in `.env`, or generate a fresh one in the Developer Portal (Step 1.2).

**"Missing Intents"** - go back to Step 1.3 and confirm all three privileged intents are on.

### Database problems

**MySQL "Access denied"** - check `DB_USER`/`DB_PASSWORD` in `.env`, and that the grant from Step 2 actually ran:
```sql
GRANT ALL PRIVILEGES ON vorqul.* TO 'vorqul'@'localhost';
```

**MySQL "Connection refused"** - check the service is up (`sudo systemctl status mariadb`) and that `DB_HOST`/`DB_PORT` match.

**JSON "Permission denied"**
```bash
chmod -R 755 ./data/json
```

### Slash commands don't show up

They register automatically on every startup - restart the bot first. If
they're still missing, wait up to an hour; Discord caches the command list
on its side.

### Dashboard problems

**Doesn't start at all** - `DASHBOARD_ENABLED` defaults to `false`; confirm it's set to `true`.

**"NEXTAUTH_SECRET missing"**
```bash
openssl rand -base64 32
```

**OAuth2 doesn't work** - the redirect URI registered in the Developer Portal (Step 1.5) must match exactly, including the path: `.../api/auth/callback/discord`.

**"Your account is not authorized to access this dashboard"** - `ALLOWED_EMAILS`/`ALLOWED_IDS` is set and your account isn't on either list, and you don't already manage a server the bot is in. Add your email or Discord ID to one of them.

### High RAM usage

```bash
NODE_OPTIONS="--max-old-space-size=512" npm start
```

## Support

- **Web:** [vorqul.com](https://vorqul.com)
- **Discord:** [Support Server](https://discord.gg/jNVwwcQ)
- **GitHub Issues:** [github.com/Yamiru/Vorqul-DS-BOT/issues](https://github.com/Yamiru/Vorqul-DS-BOT/issues)
- **Email:** support@your-domain.example

**Logs:**
```bash
pm2 logs vorqul # if running under PM2
journalctl -u vorqul -f # if running as a systemd service
```
On Pterodactyl, use the panel's console tab, or the bot's own log files
under `<DATA_PATH>/logs` (`data/logs` by default, if `LOG_TO_FILE=true`).
There's also a separate `logs/*.tar.gz` archive at the project root - that's
the launcher's own rotated startup logs, not the bot's.



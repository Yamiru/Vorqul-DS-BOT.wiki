# Vorqul DS BOT: install guide

**Web:** vorqul.com  
**Version:** 1.0.0  
**Author:** Yamiru

To install the bot, you'll get a Discord bot token, pick a database, install it on your platform, fill in `.env` and start it. The web dashboard is optional and comes last. Follow the steps in order, because each one builds on the ones before it.

## Contents

- [Requirements](#requirements)
- [Step 1: Create the Discord application](#step-1-create-the-discord-application)
- [Step 2: Pick a database](#step-2-pick-a-database)
- [Step 3: Install the bot](#step-3-install-the-bot)
  - [3A. Pterodactyl](#3a-pterodactyl)
  - [3B. VPS / Linux](#3b-vps--linux)
  - [3C. Windows](#3c-windows)
- [Step 4: Configure .env](#step-4-configure-env)
- [Step 5: First run](#step-5-first-run)
- [Step 6: Turn on the web dashboard (optional)](#step-6-turn-on-the-web-dashboard-optional)
- [Troubleshooting](#troubleshooting)
- [Support](#support)

## Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM       | 512 MB  | 1 GB        |
| CPU       | 1 core  | 2 cores     |
| Disk      | 500 MB  | 1 GB        |
| Node.js   | 18.x    | 20.x LTS    |
| npm       | 9.x     | 10.x        |

- Node.js 18 or newer from nodejs.org. Pterodactyl users can skip this, since the egg brings its own.
- A database. JSON needs nothing installed, and MySQL/MariaDB is the other option. You'll choose in Step 2.
- Git, if you'd like to pull updates instead of uploading a new zip each time.

## Step 1: Create the Discord application

### 1.1 Create the application

1. Go to the Discord Developer Portal (discord.com/developers/applications).
2. Click **New Application**, give it a name (for example, "Vorqul DS BOT") and click **Create**.

### 1.2 Create the bot and get its token

1. In the left menu, click **Bot**.
2. Click **Add Bot**, then **Yes, do it!**
3. Under **TOKEN**, click **Reset Token** and copy the token somewhere safe.

> Treat this token like a password. Never share it or commit it anywhere public.

### 1.3 Turn on the privileged intents

On the same **Bot** page, turn on all three under **Privileged Gateway Intents**:

- PRESENCE INTENT
- SERVER MEMBERS INTENT
- MESSAGE CONTENT INTENT (the `!` prefix commands and automod need it)

### 1.4 Invite the bot to your server

1. In the left menu, click **OAuth2**, then **URL Generator**.
2. Under **SCOPES**, check `bot` and `applications.commands`.
3. Under **BOT PERMISSIONS**, check **Administrator**, or pick individual permissions if you want to limit the bot.
4. Copy the generated URL, open it, pick your server and click **Authorise**.

### 1.5 Get the client ID and secret (dashboard only)

Skip this if you won't run the web dashboard.

1. In the left menu, click **OAuth2**, then **General**.
2. Copy the **CLIENT ID**.
3. Click **Reset Secret** and copy the **CLIENT SECRET**.
4. Under **Redirects**, add every address you'll use, for example:

```
http://localhost:3000/api/auth/callback/discord
https://your-domain.example/api/auth/callback/discord
```

Keep the bot token (and the client ID and secret, if you got them) for Step 4.

## Step 2: Pick a database

The bot works with two backends. Your choice is one line in `.env`.

| Type | Setup | Best for |
|------|-------|----------|
| JSON (`DATABASE_TYPE=json`) | None. The bot creates its own files in `./data/json`. | Default, small or medium servers |
| MySQL / MariaDB (`DATABASE_TYPE=mysql`) | A running MySQL or MariaDB instance | Larger production servers |

> MySQL only stores runtime data such as the economy, moderation logs, tickets and giveaways. Server settings (prefix, language, modules, automod, welcome messages and anything else you set through `/settings` or the dashboard) always stay in `<DATA_PATH>/json/guild_settings.json`, whichever database you pick.

With JSON, go straight to Step 3. With MySQL, create the database and user now:

[MISSING: SQL commands]

You'll enter `DB_HOST`, `DB_USER`, `DB_PASSWORD` and `DB_NAME` in `.env` in Step 4.

> On Pterodactyl with the MySQL add-on, the panel creates the database and user for you. Use the values it gives you (usually `DB_HOST=mysql`, with user and database names like `u123_...` or `s123_...`).

## Step 3: Install the bot

Follow the one section that matches where you're running the bot.

### 3A. Pterodactyl

The project ships with its own egg. Use it instead of a generic Node.js egg, because it already has the right Docker image (Node.js 20, falling back to 18), startup command and variable list.

1. In the Pterodactyl admin panel, go to **Nests** and import `egg-vorqul-d-s-bot.json`.
2. Create a new server with that egg.
3. Download `Vorqul DS BOT.zip`, upload it in **File Manager** and extract it. Move everything from the extracted folder into the server root, so it looks like this:

```
/home/container/
├── bot.py
├── start.js
├── package.json
├── src/
└── ...
```

4. Leave the **Startup Command** as it is. The egg sets it to `npm start`.
5. The **Startup** tab already lists the variables (`DISCORD_TOKEN`, `DATABASE_TYPE`, `DASHBOARD_ENABLED` and so on). They use the same names as `.env`, and you'll fill them in during Step 4.
6. Click **Start**. The first boot installs dependencies and compiles the TypeScript, which takes a minute or two.

### 3B. VPS / Linux

Write your `.env` first (Step 4), then come back and start the bot:

[MISSING: install and start commands]

To keep it running long term, use PM2 instead of plain `npm start`:

[MISSING: PM2 commands]

If you run the dashboard as a separate process (see Step 6), start it as a second PM2 process:

[MISSING: PM2 dashboard command]

### 3C. Windows

1. Download and install Node.js from nodejs.org, then restart your computer.
2. Extract `Vorqul DS BOT.zip` into a folder, for example `C:\Vorqul DS BOT`.
3. Open Command Prompt or PowerShell and run:

```cmd
cd "C:\Vorqul DS BOT"
npm install
```

4. Write your `.env` (Step 4), then start the bot:

[MISSING: start command]

For a one-click start, save this as `start.bat` in the same folder:

[MISSING: start.bat contents]

## Step 4: Configure .env

The names and values are the same on every platform. On Pterodactyl, you enter them as startup variables in the panel. Everywhere else, create the `.env` file:

[MISSING: command to create .env]

Fill in what you collected in Steps 1 and 2:

[MISSING: required variables]

Set the rest only if you want the dashboard (Step 6) or an optional integration:

[MISSING: optional variables]

For the full, current list with comments, see [MISSING: file name]. A normal install only needs the values above.

### The other config file: src/config/config.json

Module defaults, automod thresholds and the embed colour are set here instead of in `.env`. You can also change them per server from the dashboard later.

[MISSING: config.json example]

> The supported languages are defined in `src/shared/languages.ts`. The language list in `config.json` is only metadata, and the running bot doesn't read it.

## Step 5: First run

Start the bot as described for your platform in Step 3. On the first run, it will:

1. Install dependencies with `npm install`, if that hasn't happened yet (about 1 to 2 minutes)
2. Compile TypeScript into JavaScript (about 30 seconds)
3. Create the JSON files or MySQL tables
4. Register slash commands with Discord
5. Come online

Then check that it works:

1. The bot shows as online in your Discord server.
2. `/ping` replies.
3. `/help` lists every command.
4. `/info health` shows your server's health score. On a brand-new server, it needs a few days of activity before the score means much.

## Step 6: Turn on the web dashboard (optional)

This step needs `DASHBOARD_ENABLED=true`, `DISCORD_CLIENT_ID` and `DISCORD_CLIENT_SECRET` from Step 4.

On Pterodactyl or with plain `npm start`, the dashboard starts along with the bot once `DASHBOARD_ENABLED=true` is set. It listens on `DASHBOARD_PORT` (default 3000).

To run it by hand (for development, or as a process outside `start.js`):

[MISSING: dashboard commands]

Open `http://localhost:3000`, or `http://your-ip:3000` from another machine.

## Troubleshooting

### The bot won't start

**"Cannot find module"**

[MISSING: fix]

**"Invalid token":** check `DISCORD_TOKEN` in `.env`, or generate a new token in the Developer Portal (Step 1.2).

**"Missing Intents":** go back to Step 1.3 and make sure all three privileged intents are on.

### Database problems

**MySQL "Access denied":** check `DB_USER` and `DB_PASSWORD` in `.env`, and make sure the grant from Step 2 ran:

[MISSING: command to check the grant]

**MySQL "Connection refused":** check that the service is running (`sudo systemctl status mariadb`) and that `DB_HOST` and `DB_PORT` are correct.

**JSON "Permission denied"**

[MISSING: fix]

### Slash commands don't show up

The bot registers them on every startup, so restart it first. If they're still missing, wait up to an hour. Discord caches the command list on its side.

### Dashboard problems

**It doesn't start at all:** `DASHBOARD_ENABLED` is `false` by default. Set it to `true`.

**"NEXTAUTH_SECRET missing"**

[MISSING: fix]

**OAuth2 doesn't work:** the redirect URI in the Developer Portal (Step 1.5) must match exactly, including the path `.../api/auth/callback/discord`.

**"Your account is not authorized to access this dashboard":** this appears when `ALLOWED_EMAILS` or `ALLOWED_IDS` is set, your account is on neither list, and you don't manage a server the bot is in. Add your email or Discord ID to one of the lists.

### High RAM usage

[MISSING: advice]

## Support

- **Web:** vorqul.com
- **Discord:** Support Server (discord.gg)
- **GitHub Issues:** github.com/Yamiru/Vorqul-DS-BOT/issues
- **Email:** soulstrikedevs@gmail.com

**Logs:**

[MISSING: log commands]

On Pterodactyl, check the console tab in the panel. The bot also writes log files to `<DATA_PATH>/logs` (`data/logs` by default) if `LOG_TO_FILE=true`. The `logs/*.tar.gz` archive in the project root is something else: it holds the launcher's rotated startup logs.
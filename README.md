<div align="center">

<img src="art/snugglefang-banner.png" alt="snugglefang banner" width="100%" />

# 🧸🔥 snugglefang

**A cozy-looking, sharp-toothed security bot for Discord: vanity anti-snipe, anti-nuke, anti-raid, server backups and a live web dashboard.**

[![version](https://img.shields.io/badge/version-2.1.0-facc15?style=for-the-badge&labelColor=0b0b0f)](#-roadmap)
[![discord.js](https://img.shields.io/badge/discord.js-v14-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=0b0b0f)](https://discord.js.org)
[![node](https://img.shields.io/badge/node-18%2B-3c873a?style=for-the-badge&logo=node.js&logoColor=white&labelColor=0b0b0f)](https://nodejs.org)
[![dashboard](https://img.shields.io/badge/dashboard-live-22c55e?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0b0b0f)](https://snugglefang.vercel.app)
[![license](https://img.shields.io/badge/license-all%20rights%20reserved-ef4444?style=for-the-badge&labelColor=0b0b0f)](#-license)

[**Dashboard**](https://snugglefang.vercel.app) · [**Screenshots**](#-screenshots) · [**Commands**](#-commands) · [**Credits**](#-credits)

</div>

---

## ✨ Highlights

| | |
|---|---|
| 🛡️ **Vanity shield** | Restores a stolen vanity URL *first*, then works out who did it. Retries with backoff and logs how many ms the restore took. |
| 👑 **Role-gated vanity** | Only the owner, trusted users and the roles you pick (for example `@OG`) may change the vanity. Allowed changes are adopted; everything else is reverted and punished. |
| 🎯 **Anti-sniper** | Auto-lock after repeated attempts, a boost-level watchdog (vanity needs Level 3) and a self-scheduling poll as a backup to gateway events. |
| 💣 **Anti-nuke** | Rate limits on bans, kicks, channel and role deletes, webhook spam and bot adds, with configurable punishment. |
| 🚨 **Anti-raid** | Join-burst and account-age detection, one-command `panic` lockdown, auto-unlock timer. |
| 💾 **Backups** | Snapshot roles, channels and permissions; restore on demand or on a schedule. |
| 🧾 **Audit tooling** | Tail the audit log, scan for dangerous permissions, inspect any user or role. |
| 🖥️ **Dev-style UX** | VS Code-themed `help` rendered in ANSI, live `ping` / `stats` with CPU, memory, disk and network latency. |
| 🌐 **Web dashboard** | Discord OAuth sign-in, live log tail, audit table, role matrix and vanity timeline at [snugglefang.vercel.app](https://snugglefang.vercel.app). |

<div align="center">
<img src="art/teddy-dev.gif" alt="teddy dev" width="320" />
</div>

---

## 🧠 How the vanity guard works

```mermaid
flowchart LR
    A[guildUpdate event] --> S
    B[audit-log entry] --> S
    P[poll every 15–300s] --> S
    S{vanity changed?} -- no --> OK([idle])
    S -- yes --> R[🛡️ shield: restore code now]
    R --> L[look up who changed it]
    L --> M{mayChange?}
    M -- owner / trusted / vanity role --> AD[adopt new code + log]
    M -- anyone else --> PU[punish: strip / kick / ban]
    PU --> AL[alert with timestamps]
    AL --> X{3 tries in 10 min?}
    X -- yes --> LK[🔒 auto-lock vanity]
    BW[boost watchdog] -. below 14 + buffer .-> AL
```

1. **Restore first, ask later.** The shield puts the code back before any lookup, so the window for a sniper is as short as Discord allows.
2. **Who's allowed?** `mayChange` checks, in order: lock on → nobody; owner → yes; trusted users (if `allowTrusted`) → yes; holders of a vanity role → yes.
3. **Everything is recorded.** Each change lands in `data/vanity.json` with who, from, to, action and an exact timestamp, viewable with `snug!vanityhistory` or on the dashboard.

---

## 📜 Commands

Default prefix is **`snug!`**. Users on the no-prefix list can drop it (full command names only; destructive commands always need the prefix).

> Access: 🟢 everyone · 🟡 trusted · 🔴 owner (server owner or bot owner)

<details open>
<summary><b>about & general</b></summary>

| Command | Access | Usage | What it does |
|---|:-:|---|---|
| `help` | 🟢 | `[section\|command]` | VS Code-style index, sections and usage |
| `about` | 🟢 | | Bot card: version, owner, links |
| `owner` | 🟢 | | Profile cards for the bot owner and server owner, with their roles here |
| `invite` | 🟢 | | Link to add the bot |
| `setgif` | 🔴 | `<.gif link\|clear>` | GIF shown at the end of `help` |
| `serverinfo` | 🟢 | | Guild info |
| `userinfo` | 🟢 | `[@user]` | Member info |
| `avatar` | 🟢 | `[@user]` | Show avatar |

</details>

<details open>
<summary><b>system</b></summary>

| Command | Access | What it does |
|---|:-:|---|
| `ping` | 🟢 | Gateway, REST and round-trip latency, plus network ping to Discord, Cloudflare and Google DNS |
| `stats` | 🟢 | Servers, ping, vanity guard state, CPU, memory, storage, network and host info |

</details>

<details open>
<summary><b>vanity</b></summary>

| Command | Access | What it does |
|---|:-:|---|
| `vanity` | 🔴 | Guard status and mode |
| `vanity set <code>` | 🔴 | Set the code to guard |
| `vanity lock on/off` | 🔴 | Freeze the vanity: nobody can change it |
| `vanity role add/remove/list @role` | 🔴 | Roles allowed to change the vanity |
| `vanity trusted on/off` | 🔴 | Let trusted users change it too |
| `vanity shield on/off` | 🔴 | Restore before the audit lookup |
| `vanity autolock on/off` | 🔴 | Lock after 3 attempts in 10 minutes |
| `vanity boosts` | 🔴 | Boost-level watchdog (Level 3 = 14 boosts) |
| `vanity poll <sec>` · `vanity retries <n>` | 🔴 | Tune the backup poll and restore retries |
| `vanity harden [apply]` | 🔴 | Find (and fix) who can edit the server |
| `vanity test` · `vanity stats` · `vanity history` | 🔴 | Self-test, counters, timeline |
| `status` | 🟢 | Guard status |
| `restore` | 🟡 | Force-restore the vanity |
| `vanityhistory` | 🟡 | Timeline of vanity changes with timestamps |
| `punishment` | 🔴 | `ban` · `kick` · `strip` · `none` |

</details>

<details>
<summary><b>access</b></summary>

| Command | Access | Usage | What it does |
|---|:-:|---|---|
| `whitelist` | 🔴 | `add/remove/list/clear [@user]` · `role add/remove/list [@role]` | Trusted users and trusted roles |
| `trusted` | 🟢 | | Who is trusted, and why |
| `npusers` | 🟢 | | Who can use the bot without the prefix |
| `noprefix` | 🔴 | `add/remove/list/clear [@user]` | Manage the no-prefix list |

</details>

<details>
<summary><b>audit</b></summary>

| Command | Access | Usage | What it does |
|---|:-:|---|---|
| `audit` | 🟡 | `[1-25] [@user]` | Tail the server audit log |
| `scan` | 🟡 | | Roles, bots and members with dangerous perms |
| `perms` | 🟡 | `<@user\|@role>` | Dangerous perms of a user or role |

</details>

<details>
<summary><b>protection</b></summary>

| Command | Access | Usage | What it does |
|---|:-:|---|---|
| `antinuke` | 🔴 | `[on\|off\|punish\|limit\|window\|bots\|perms]` | Anti-nuke config |
| `antiraid` | 🔴 | `[on\|off\|joins <n> <sec>\|age <days>\|action <x>]` | Raid detection config |
| `panic` | 🟡 | `[on\|off\|onnuke\|unlock <min>\|verify]` | Emergency lockdown |
| `guard` | 🔴 | `[on\|off\|name\|icon\|banner\|roles]` | Revert untrusted server edits |
| `backup` | 🔴 | `<create\|list\|info\|load\|delete\|auto> [id]` | Snapshot and restore the server |

</details>

<details>
<summary><b>moderation & setup</b></summary>

| Command | Access | Usage | What it does |
|---|:-:|---|---|
| `lockdown` / `unlock` | 🟡 | | Deny / restore `@everyone` Send Messages everywhere |
| `quarantine` | 🟡 | `<@user>` | Strip roles and isolate a user |
| `alerts` | 🔴 | `dm <on\|off>` | DM the owner on security events |
| `setlog` | 🔴 | `#channel` | Alert channel |
| `prefix` | 🔴 | `<new>` | Change the prefix |

</details>

**Aliases:** `h` `?` → help · `v` `vg` → vanity · `vh` → vanityhistory · `wl` → whitelist · `tr` → trusted · `np` → noprefix · `npu` `nplist` → npusers · `st` `sys` `botstats` → stats · `bi` `info` `botinfo` → about · `gif` → setgif · `an` → antinuke · `ar` → antiraid · `bk` → backup · `lock` → lockdown · `logs` `al` → audit · `si` → serverinfo · `ui` → userinfo · `av` → avatar

---

## 📸 Screenshots

<img src="screenshots/dashboard.png" alt="snugglefang dashboard sign-in" width="100%" />

> 🔒 **This is a showcase repo.** The bot's source code is private; this page documents what it does and how it's built.
> Want it in your server? Message [`@romeo.btw`](https://discord.com/users/1564259806339141679) on Discord.

---

## 🗂️ Project structure

```text
snugglefang-bot/
├── index.js            # client, intents, event wiring, boot
├── package.json
├── .env.example
├── art/                # banner, avatar, teddy-dev gif
└── src/
    ├── commands.js     # every command, help renderer, router, aliases
    ├── vanity.js       # shield, mayChange, auto-lock, boost watchdog, history
    ├── antinuke.js     # destructive-action rate limits
    ├── antiraid.js     # join bursts, account age, panic
    ├── guard.js        # revert untrusted server edits
    ├── backup.js       # snapshots and restore
    ├── lockdown.js     # lockdown / unlock / quarantine
    ├── profile.js      # owner profile cards
    ├── config.js       # defaults + persisted config
    └── util.js         # embeds, trust checks, punish(), bot-owner lookup
```

## 🧰 Tech stack

**Runtime:** Node.js · **Library:** discord.js v14 · **Storage:** JSON on disk (`data/`) · **Dashboard:** static site + serverless API on Vercel with Discord OAuth · **Hosting:** bot-hosting.net

## 🗺️ Roadmap

- [x] Vanity shield, role-gated changes, auto-lock, boost watchdog
- [x] VS Code-style help, live system stats and network ping
- [x] Web dashboard with logs, audit, roles and vanity timeline
- [ ] Slash commands alongside the prefix
- [ ] Multi-server support from one instance
- [ ] Database storage instead of JSON files

---

## 👤 Author

<table>
<tr>
<td><img src="art/snugglefang-avatar.png" width="96" alt="snugglefang avatar" /></td>
<td>

**romeo** · Discord [`@romeo.btw`](https://discord.com/users/1564259806339141679)
Built and maintained snugglefang end to end: bot, dashboard and hosting.
🌐 [snugglefang.vercel.app](https://snugglefang.vercel.app)

</td>
</tr>
</table>

## 🤝 Credits

| | |
|---|---|
| **romeo** ([`@romeo.btw`](https://discord.com/users/1564259806339141679)) | Creator: idea, design, testing, running it in production |
| **Claude** ([Anthropic](https://www.anthropic.com/claude)) | AI pair programmer: helped write the bot, the dashboard and these docs |

## 📄 License

The snugglefang source code is **private**. All rights reserved © 2026 snugglefang. Images and text in this repo may not be reused without permission.

<div align="center">
<sub>snugglefang is not affiliated with or endorsed by Discord Inc.</sub>
</div>

# vouch bot

A multi-server Discord vouch tracking bot built with Python (`discord.py`) and SQLite. It monitors designated vouch channels, maintains per-server leaderboards and stats, and automatically updates member nicknames with vouch tags.

## Features

- **Automatic Vouch Tracking:** Detects vouches by user mention or User ID in configured vouch channels.
- **Multi-Server Isolation:** Stores data in per-guild SQLite databases so vouch counts and settings never clash across servers.
- **Auto Nickname Tags:** Appends a member's vouch count to their server nickname, automatically respecting Discord's 32-character limit.
- **History Syncing:** Scans past messages in vouch channels to build or recount totals on demand.

## Commands

| Command | Description |
| :--- | :--- |
| `/vouches` | Check the vouch count for a specific user. |
| `/vouchleaderboard` | Display the top vouched members in the server. |
| `/vouchstats` | View overall server vouch statistics. |
| `/addvouchchannel` | Add a channel to track vouches automatically. |
| `/removevouchchannel` | Stop tracking vouches in a channel. |
| `/vouchchannels` | List all currently configured vouch channels. |
| `/syncvouches` | Scan configured vouch channels to sync or recount vouches. |
| `/removevouch` | Remove a vouch from a user. |

## Invite

Add **vouch bot** to your server: [https://discord.com/oauth2/authorize?client_id=1572299185334784121]

### Required Permissions
- Read Messages / View Channels
- Read Message History
- Send Messages
- Manage Nicknames *(required for auto vouch tags; the bot's role must be above the target member's highest role)*

## Self-Hosting

1. Clone the repository:
   ```bash
   git clone [https://github.com/paradox8239-k2/](https://github.com/paradox8239-k2/)[repo-name].git
   cd []
# vouch bot

A multi-server Discord vouch tracking bot built with Python (`discord.py`) and SQLite. It monitors designated vouch channels, maintains per-server leaderboards and stats, and automatically updates member nicknames with vouch tags.

## Features

- **Automatic Vouch Tracking:** Detects vouches by user mention or User ID in configured vouch channels.
- **Multi-Server Isolation:** Stores data in per-guild SQLite databases so vouch counts and settings never clash across servers.
- **Auto Nickname Tags:** Appends a member's vouch count to their server nickname, automatically respecting Discord's 32-character limit.
- **History Syncing:** Scans past messages in vouch channels to build or recount totals on demand.

## Commands

| Command | Description |
| :--- | :--- |
| `/vouches` | Check the vouch count for a specific user. |
| `/vouchleaderboard` | Display the top vouched members in the server. |
| `/vouchstats` | View overall server vouch statistics. |
| `/addvouchchannel` | Add a channel to track vouches automatically. |
| `/removevouchchannel` | Stop tracking vouches in a channel. |
| `/vouchchannels` | List all currently configured vouch channels. |
| `/syncvouches` | Scan configured vouch channels to sync or recount vouches. |
| `/removevouch` | Remove a vouch from a user. |

## Invite

Add **vouch bot** to your server: [Invite Link]

### Required Permissions
- Read Messages / View Channels
- Read Message History
- Send Messages
- Manage Nicknames *(required for auto vouch tags; the bot's role must be above the target member's highest role)*

## Self-Hosting

1. Clone the repository:
   ```bash
   git clone [https://github.com/paradox8239-k2/](https://github.com/paradox8239-k2/)[repo-name].git
   cd [repo-name]

# mem0 Integration Setup

## Overview

Your workspace is now synced with mem0, a cloud-based memory platform. This gives you:

- ☁️ **Cloud backup** of long-term memories
- 🔄 **Cross-system access** (use memories in other AI tools)
- 📚 **Persistent context** across sessions
- ⏰ **Automatic syncing** via cron

## Architecture

```
MEMORY.md (local, primary)
    ↓ [automatic sync via cron]
    ↓
mem0 Cloud (backup & sharing)
```

- **Local**: `/Users/bruce/.openclaw/workspace/MEMORY.md` is your primary memory store
- **Cloud**: mem0 keeps a synchronized copy for redundancy and cross-system access
- **Daily logs**: `memory/YYYY-MM-DD.md` stay local (not synced to mem0)

## Files

- **`.env.local`** — Stores MEM0_API_KEY (gitignored, never commit this)
- **`scripts/sync-mem0.js`** — Sync script that pushes MEMORY.md to mem0
- **`MEMORY.md`** — Your primary long-term memory

## Manual Sync

Run anytime to sync MEMORY.md to mem0:

```bash
node /Users/bruce/.openclaw/workspace/scripts/sync-mem0.js
```

## Automatic Sync (Cron)

To sync MEMORY.md to mem0 automatically (e.g., every hour), set up a cron job:

### On macOS/Linux:

```bash
crontab -e
```

Add this line (runs every hour):

```
0 * * * * /usr/local/bin/node /Users/bruce/.openclaw/workspace/scripts/sync-mem0.js >> /Users/bruce/.openclaw/workspace/logs/mem0-sync.log 2>&1
```

Or every 30 minutes:

```
*/30 * * * * /usr/local/bin/node /Users/bruce/.openclaw/workspace/scripts/sync-mem0.js >> /Users/bruce/.openclaw/workspace/logs/mem0-sync.log 2>&1
```

To verify:

```bash
crontab -l
```

## What Gets Synced?

Only `MEMORY.md` is synced. Everything is parsed as sections (## headings) and sent to mem0 as individual memories.

Example:

```markdown
## Integration Status
mem0 is active. Syncing works great.
```

↓ Becomes a mem0 memory: `[Integration Status] mem0 is active. Syncing works great.`

### What Does NOT Sync?

- Daily logs (`memory/YYYY-MM-DD.md`)
- Workspace files (AGENTS.md, SOUL.md, etc.)
- Other files in the workspace

This keeps mem0 focused on curated long-term memories, not raw logs.

## Troubleshooting

### "MEM0_API_KEY not found"

Check `.env.local` exists and contains your API key:

```bash
cat /Users/bruce/.openclaw/workspace/.env.local
```

### Sync not running in cron?

1. Verify cron is active: `sudo log stream --predicate 'eventMessage contains "cron"' --level debug`
2. Check log file: `tail -f /Users/bruce/.openclaw/workspace/logs/mem0-sync.log`
3. Verify Node path: `which node` (use full path in crontab)

### API errors?

- Check your API key is correct
- Verify mem0 account is active at https://app.mem0.ai
- Run manual sync to see detailed error: `node scripts/sync-mem0.js`

## Accessing Memories in mem0

Visit https://app.mem0.ai to:
- View all synced memories
- Search across memories
- Edit or delete memories
- Integrate with other AI tools

---

**Note:** If you stop using mem0, memories in the cloud remain. To delete, visit mem0 dashboard directly.

# Sessions & state management

## Contents
- Named sessions
- Session persistence
- State encryption
- Auth vault
- Environment variables

---

## Named sessions

Each session maintains isolated: browser instance, cookies, storage, history, auth state.

```bash
# Concurrent isolated sessions
agent-browser --session agent1 open site-a.com
agent-browser --session agent2 open site-b.com
agent-browser session list

# Via environment variable
AGENT_BROWSER_SESSION=agent1 agent-browser click "#btn"
```

Session names: alphanumeric, hyphens, underscores only. No spaces, slashes, or path traversal.

## Session persistence

**Persistent profiles** (full browser state across restarts):
```bash
agent-browser --profile ~/.myapp-profile open myapp.com
```

**Named sessions** (auto-save/load cookies + localStorage):
```bash
agent-browser --session-name twitter open twitter.com
# Or: AGENT_BROWSER_SESSION_NAME=twitter
```

State files stored in `~/.agent-browser/sessions/`

## State management commands

```bash
state save ./auth.json       # Export state
state load ./auth.json       # Import state
state list                   # List saved states
state show file.json         # Show summary
state rename old new         # Rename
state clear [name]           # Clear specific
state clear --all            # Clear all
state clean --older-than 7   # Delete old states
```

## State encryption

AES-256-GCM encryption for stored cookies and localStorage:

```bash
openssl rand -hex 32    # Generate 64-char hex key
export AGENT_BROWSER_ENCRYPTION_KEY=<64-char-hex-key>
agent-browser --session-name secure open example.com
```

## Auth vault

Encrypted credential storage. Passwords never appear in LLM context.

```bash
# Save credentials (--password-stdin recommended)
echo "MyPass" | agent-browser auth save myapp \
  --url https://app.com/login \
  --username user@example.com --password-stdin

# Custom selectors
agent-browser auth save myapp \
  --url https://app.com/login \
  --username user@example.com --password "pass" \
  --username-selector "#email" \
  --password-selector "#password" \
  --submit-selector "button[type=submit]"

# Use
agent-browser auth login myapp
agent-browser auth list
agent-browser auth show myapp    # Metadata only
agent-browser auth delete myapp
```

## Origin-scoped headers

Headers apply only to the specified origin:

```bash
agent-browser open api.example.com \
  --headers '{"Authorization": "Bearer <token>"}'
```

## Environment variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `AGENT_BROWSER_SESSION` | Session ID | "default" |
| `AGENT_BROWSER_SESSION_NAME` | Auto-persist name | - |
| `AGENT_BROWSER_ENCRYPTION_KEY` | AES-256-GCM key (64 hex chars) | - |
| `AGENT_BROWSER_STATE_EXPIRE_DAYS` | Auto-delete threshold (days) | 30 |

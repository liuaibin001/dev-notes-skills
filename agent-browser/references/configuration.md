# Configuration

## Contents
- Config file hierarchy
- Config file example
- Environment variables
- Installation methods

---

## Config file hierarchy (priority low → high)

1. `~/.agent-browser/config.json` — User global
2. `./agent-browser.json` — Project level
3. Environment variables `AGENT_BROWSER_*`
4. CLI flags (highest priority)

Custom config: `--config <path>` or `AGENT_BROWSER_CONFIG`

## Config file example

```json
{
  "headed": true,
  "profile": "./browser-data",
  "proxy": "http://proxy:8080",
  "proxyBypass": "localhost,127.0.0.1",
  "ignoreHttpsErrors": true,
  "userAgent": "Custom UA",
  "colorScheme": "dark",
  "session": "myapp",
  "downloadPath": "./downloads",
  "maxOutput": 50000,
  "allowedDomains": ["*.example.com"],
  "contentBoundaries": true,
  "actionPolicy": "./policy.json",
  "engine": "chrome",
  "native": false,
  "extensions": ["./ext1", "./ext2"]
}
```

`extensions` values are **concatenated** across config levels, not replaced.

All CLI flags map to camelCase config keys.

## Environment variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `AGENT_BROWSER_DEFAULT_TIMEOUT` | Command timeout (ms) | 25000 |
| `AGENT_BROWSER_HEADED` | Show browser (set to 1) | - |
| `AGENT_BROWSER_COLOR_SCHEME` | dark/light | - |
| `AGENT_BROWSER_AUTO_CONNECT` | Auto-discover Chrome (set to 1) | - |
| `AGENT_BROWSER_PROVIDER` | Cloud provider | - |
| `AGENT_BROWSER_STREAM_PORT` | WebSocket streaming port | - |
| `AGENT_BROWSER_DOWNLOAD_PATH` | Default download dir | - |
| `AGENT_BROWSER_SESSION` | Session ID | "default" |
| `AGENT_BROWSER_SESSION_NAME` | Auto-persist session name | - |
| `AGENT_BROWSER_ENCRYPTION_KEY` | AES-256-GCM key (64 hex) | - |
| `AGENT_BROWSER_STATE_EXPIRE_DAYS` | State auto-delete (days) | 30 |
| `AGENT_BROWSER_EXECUTABLE_PATH` | Custom browser path | - |
| `AGENT_BROWSER_NATIVE` | Use Rust daemon (set to 1) | - |
| `AGENT_BROWSER_CONFIG` | Custom config path | - |

## Installation methods

```bash
# Global (recommended, fastest)
npm install -g agent-browser && agent-browser install

# npx (no install, slower)
npx agent-browser install && npx agent-browser open example.com

# macOS Homebrew
brew install agent-browser && agent-browser install

# Project-level (version pinning)
npm install agent-browser

# Linux system dependencies
agent-browser install --with-deps

# Custom browser path
agent-browser --executable-path /path/to/chromium open example.com

# AI coding assistant skill integration
npx skills add vercel-labs/agent-browser
```

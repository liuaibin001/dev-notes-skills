# Advanced features

## Contents
- CDP mode (Chrome DevTools Protocol)
- Cloud providers
- Diffing
- Streaming
- Performance profiler
- Native mode (experimental)
- Available skill extensions

---

## CDP mode

Connect to existing browsers instead of launching new ones.

```bash
# Local: start Chrome with debugging, then connect
google-chrome --remote-debugging-port=9222
agent-browser connect 9222
agent-browser --cdp 9222 snapshot

# Remote WebSocket
agent-browser --cdp "wss://service.com/cdp?token=..." snapshot

# Auto-discover running Chrome (reads DevToolsActivePort, probes 9222/9229)
agent-browser --auto-connect open example.com
# Or: AGENT_BROWSER_AUTO_CONNECT=1
```

Supported targets: Chrome/Chromium, Electron apps, WebView2, remote browser services.

## Cloud providers

```bash
# Browserbase
export BROWSERBASE_API_KEY="key" BROWSERBASE_PROJECT_ID="id"
agent-browser -p browserbase open example.com

# Browser Use
export BROWSER_USE_API_KEY="key"
agent-browser -p browseruse open example.com

# Kernel
export KERNEL_API_KEY="key"
agent-browser -p kernel open example.com
```

## Diffing

### Snapshot diff (structural)
```bash
agent-browser diff snapshot                              # vs last snapshot
agent-browser diff snapshot --baseline before.txt        # vs saved file
agent-browser diff snapshot --selector "#main" --compact # scoped + compact
```

### Screenshot diff (pixel-level)
```bash
agent-browser diff screenshot --baseline before.png
agent-browser diff screenshot --baseline b.png -o diff.png -t 0.2
```
Options: `--baseline` (required), `--output`, `--threshold <0-1>` (default 0.1), `--selector`, `--full`

### URL diff (compare two URLs)
```bash
agent-browser diff url https://staging.com https://prod.com
agent-browser diff url https://v1.com https://v2.com --screenshot --full
agent-browser diff url https://v1.com https://v2.com --wait-until networkidle
```

Output uses `+`/`-` like unified diff format.

## Streaming

WebSocket-based viewport streaming for live preview / pair browsing:

```bash
AGENT_BROWSER_STREAM_PORT=9223 agent-browser open example.com
```

Connect to `ws://localhost:9223`. Server sends base64-encoded viewport frames with metadata (deviceWidth, deviceHeight, pageScaleFactor, scrollOffsets).

**Input injection via WebSocket:**
- Mouse: mousePressed, mouseReleased, mouseMoved, mouseWheel (x, y, button)
- Keyboard: keyDown, keyUp, char (modifiers: Alt=1, Ctrl=2, Meta=4, Shift=8)
- Touch: touchStart, touchMove, touchEnd (multi-touch supported)

**Screencast options:** format (jpeg/png), quality (0-100), maxWidth, maxHeight, everyNthFrame

## Performance profiler

Captures Chrome DevTools performance profiles:

```bash
agent-browser profiler start
agent-browser open example.com && agent-browser click "#btn"
agent-browser profiler stop ./trace.json

# Custom trace categories
agent-browser profiler start --categories "devtools.timeline,v8.execute,blink.user_timing"
```

Output: Chrome Trace Event JSON. View in Chrome DevTools (Performance panel), Perfetto (ui.perfetto.dev), or chrome://tracing.

Limitations: Chromium only, 5M event cap, 30s stop timeout.

## Native mode (experimental)

Pure Rust daemon using direct CDP, no Node.js dependency:

```bash
agent-browser --native open example.com
# Or: AGENT_BROWSER_NATIVE=1
# Or config: { "native": true }
```

Supports Chromium and Safari (WebDriver). Close daemon before switching modes.

## Available skill extensions

```bash
npx skills add vercel-labs/agent-browser                          # General browser automation
npx skills add vercel-labs/agent-browser --skill dogfood          # Exploratory testing
npx skills add vercel-labs/agent-browser --skill electron         # Electron app automation
npx skills add vercel-labs/agent-browser --skill slack            # Slack browser automation
npx skills add vercel-labs/agent-browser --skill vercel-sandbox   # Vercel Sandbox (Next.js, etc.)
```

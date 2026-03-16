---
name: automating-browsers
description: Automates browser interactions for AI agents using agent-browser CLI. Navigates pages, captures accessibility snapshots with refs, fills forms, clicks elements, extracts data, takes screenshots, manages sessions, and handles authentication. Use when the user mentions browser automation, web scraping, form filling, screenshot capture, visual testing, login automation, or agent-browser.
---

# agent-browser

Browser automation CLI for AI agents. Uses compact accessibility tree snapshots with ref-based element targeting.

**Install:** `npm install -g agent-browser && agent-browser install`

## Core workflow

```bash
agent-browser open <url>           # Navigate
agent-browser snapshot -i          # Get interactive elements with refs
agent-browser click @e2            # Interact using refs
agent-browser fill @e3 "text"      # Fill input
agent-browser snapshot -i          # MUST re-snapshot after page changes
```

Refs (`@e1`, `@e2`) become invalid after navigation or DOM changes. Always re-snapshot.

## Snapshot options

| Flag | Purpose |
|------|---------|
| `-i` | Interactive elements only (recommended) |
| `-C` | Include cursor-interactive elements (cursor:pointer, onclick) |
| `-c` | Compact format (remove empty structural elements) |
| `-d <n>` | Limit tree depth |
| `-s "<css>"` | Scope to CSS selector |

## Selectors

**Refs (recommended):** `@e1`, `@e2` — deterministic, fast, AI-friendly

**CSS:** `"#id"`, `".class"`, `"[data-testid='x']"`

**Text/XPath:** `"text=Submit"`, `"xpath=//button[@type='submit']"`

**Semantic locators:**
```bash
agent-browser find role button click --name "Submit"
agent-browser find label "Email" fill "user@test.com"
agent-browser find placeholder "Search" fill "query"
agent-browser find testid "submit-btn" click
```

## Essential commands

### Navigation
```bash
agent-browser open <url>     # Navigate (aliases: goto, navigate)
agent-browser back / forward / reload
agent-browser close          # Close browser (aliases: quit, exit)
```

### Interaction
```bash
agent-browser click <sel>            # Click
agent-browser click <sel> --new-tab  # Click in new tab
agent-browser dblclick <sel>         # Double-click
agent-browser fill <sel> "text"      # Clear + type
agent-browser type <sel> "text"      # Type without clearing
agent-browser press Enter            # Press key
agent-browser press Control+a        # Key combo
agent-browser check / uncheck <sel>  # Checkbox
agent-browser select <sel> "value"   # Dropdown
agent-browser scroll down 500        # Scroll (up/down/left/right)
agent-browser hover <sel>            # Hover
agent-browser drag @e1 @e2           # Drag and drop
agent-browser upload <sel> file.pdf  # Upload
```

### Information retrieval
```bash
agent-browser get text <sel>        # Text content
agent-browser get html <sel>        # innerHTML
agent-browser get value <sel>       # Input value
agent-browser get attr <sel> href   # Attribute
agent-browser get url / title       # Page URL / title
agent-browser get count <sel>       # Element count
agent-browser get box <sel>         # Bounding box
```

### Screenshots & output
```bash
agent-browser screenshot page.png          # Screenshot
agent-browser screenshot --full            # Full page
agent-browser screenshot --annotate        # With numbered labels (@eN)
agent-browser pdf report.pdf               # Save as PDF
```

### Wait
```bash
agent-browser wait "#element"              # Wait for element
agent-browser wait --load networkidle      # Wait for network idle
agent-browser wait --text "Done"           # Wait for text
agent-browser wait --url "**/dashboard"    # Wait for URL pattern
agent-browser wait --fn "document.readyState === 'complete'"
agent-browser wait 2000                    # Wait ms
```

### JavaScript
```bash
agent-browser eval "document.title"

# For complex JS (avoid shell escaping):
agent-browser eval --stdin <<'EOF'
JSON.stringify(Array.from(document.querySelectorAll("img")).map(i => i.src))
EOF
```

### Cookies & storage
```bash
agent-browser cookies                      # List cookies
agent-browser cookies set <name> <val>     # Set cookie
agent-browser cookies clear                # Clear all
agent-browser storage local               # List localStorage
agent-browser storage local set <k> <v>   # Set value
agent-browser storage local clear         # Clear
```

### Network
```bash
agent-browser network route <url> --abort      # Block requests
agent-browser network route <url> --body <json> # Mock response
agent-browser network requests --filter api    # View requests
```

### Tabs & frames
```bash
agent-browser tab new [url]    # New tab
agent-browser tab <n>          # Switch tab
agent-browser frame <sel>      # Switch to iframe
agent-browser frame main       # Back to main
```

## Command chaining

```bash
agent-browser open example.com && \
  agent-browser wait --load networkidle && \
  agent-browser snapshot -i
```

## Common global flags

| Flag | Purpose |
|------|---------|
| `--session <name>` | Isolated browser session |
| `--headed` | Show browser window |
| `--json` | JSON output |
| `--full` | Full page screenshot |
| `--cdp <port\|url>` | Connect via Chrome DevTools Protocol |
| `--auto-connect` | Auto-discover running Chrome |
| `--color-scheme dark` | Force dark mode |
| `--proxy <url>` | Proxy server |
| `--allow-file-access` | Allow file:// URLs |

## Common patterns

### Login and save state
```bash
agent-browser open https://app.com/login
agent-browser snapshot -i
agent-browser fill @e2 "user@example.com"
agent-browser fill @e3 "password"
agent-browser click @e4
agent-browser wait --url "**/dashboard"
agent-browser state save ./auth.json

# Reuse later:
agent-browser --state ./auth.json open https://app.com
```

### Auth vault (encrypted credential storage)
```bash
echo "pass" | agent-browser auth save myapp \
  --url https://app.com/login \
  --username user@example.com --password-stdin

agent-browser auth login myapp
```

### Data extraction
```bash
agent-browser open https://example.com/data
agent-browser wait --load networkidle
agent-browser get text ".price"
agent-browser eval --stdin <<'EOF'
JSON.stringify(Array.from(document.querySelectorAll(".item")).map(el => ({
  name: el.querySelector(".name").textContent,
  price: el.querySelector(".price").textContent
})))
EOF
```

### Visual regression testing
```bash
agent-browser open https://app.com
agent-browser screenshot --full baseline.png
# After changes:
agent-browser open https://app.com
agent-browser diff screenshot --baseline baseline.png --threshold 0.05
```

## Detailed references

**Sessions & state management:** See [references/sessions.md](references/sessions.md)
**Full command reference:** See [references/commands.md](references/commands.md)
**Configuration & environment:** See [references/configuration.md](references/configuration.md)
**Security features:** See [references/security.md](references/security.md)
**Advanced features (CDP, streaming, profiler, diff, native mode):** See [references/advanced.md](references/advanced.md)

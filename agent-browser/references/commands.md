# Full command reference

## Contents
- Navigation
- Interaction
- Information retrieval
- State checking
- Semantic locators (find)
- Wait commands
- Screenshots & output
- Cookies & storage
- Network control
- Tabs & frames
- Dialogs
- Browser settings
- Mouse control
- JavaScript execution
- Downloads
- Debugging & profiling
- Auth vault
- State management
- Sessions
- iOS simulator

---

## Navigation

| Command | Description |
|---------|-------------|
| `open <url>` | Navigate (aliases: goto, navigate) |
| `back` | Go back |
| `forward` | Go forward |
| `reload` | Reload page |
| `close` | Close browser (aliases: quit, exit) |
| `connect <port\|url>` | Connect via CDP |

## Interaction

| Command | Description |
|---------|-------------|
| `click <sel>` | Click (`--new-tab` opens in new tab) |
| `dblclick <sel>` | Double-click |
| `fill <sel> "text"` | Clear and type |
| `type <sel> "text"` | Type without clearing |
| `press <key>` | Press key (Enter, Tab, Control+a) |
| `keyboard type "text"` | Type at current focus |
| `keyboard inserttext "text"` | Insert without key events |
| `keydown / keyup <key>` | Hold / release key |
| `hover <sel>` | Hover |
| `focus <sel>` | Focus |
| `select <sel> "val"` | Select dropdown option |
| `check / uncheck <sel>` | Toggle checkbox |
| `scroll <dir> [px]` | Scroll (up/down/left/right) |
| `scrollintoview <sel>` | Scroll element into view |
| `drag <src> <dst>` | Drag and drop |
| `upload <sel> <files>` | Upload files |

## Information retrieval

| Command | Description |
|---------|-------------|
| `get text <sel>` | Text content |
| `get html <sel>` | innerHTML |
| `get value <sel>` | Input value |
| `get attr <sel> <attr>` | Attribute value |
| `get title` | Page title |
| `get url` | Current URL |
| `get count <sel>` | Element count |
| `get box <sel>` | Bounding box coordinates |
| `get styles <sel>` | Computed styles |

## State checking

| Command | Description |
|---------|-------------|
| `is visible <sel>` | Check visibility |
| `is enabled <sel>` | Check enabled state |
| `is checked <sel>` | Check checkbox state |

## Semantic locators (find)

Syntax: `find <type> <value> <action> [value]`

**Types:** `role`, `text`, `label`, `placeholder`, `alt`, `title`, `testid`, `first`, `last`, `nth`

**Actions:** `click`, `fill`, `type`, `hover`, `focus`, `check`, `uncheck`, `text`

**Options:** `--name` (filter by accessible name), `--exact` (exact match)

```bash
find role button click --name "Submit"
find label "Email" fill "user@test.com"
find nth 2 ".button" click
```

## Wait commands

| Command | Description |
|---------|-------------|
| `wait <selector>` | Wait for element |
| `wait <ms>` | Wait milliseconds |
| `wait --text "text"` | Wait for text |
| `wait --url "**/path"` | Wait for URL pattern |
| `wait --load networkidle` | Wait for network idle |
| `wait --load domcontentloaded` | Wait for DOMContentLoaded |
| `wait --fn "expr"` | Wait for JS condition |
| `wait --download [path]` | Wait for download |

## Screenshots & output

| Command | Description |
|---------|-------------|
| `screenshot [path]` | Screenshot (`--full` for full page) |
| `screenshot --annotate` | With numbered labels (N → @eN) |
| `pdf <path>` | Save as PDF |
| `snapshot [opts]` | Accessibility tree with refs |
| `eval <js>` | Execute JS (`--stdin` for complex code) |

## Cookies & storage

```bash
cookies                        # List all
cookies set <name> <val>       # Set
cookies clear                  # Clear

storage local                  # List all localStorage
storage local <key>            # Get key
storage local set <k> <v>      # Set
storage local clear            # Clear
# Same pattern for: storage session
```

## Network control

| Command | Description |
|---------|-------------|
| `network route <url>` | Intercept requests |
| `network route <url> --abort` | Block requests |
| `network route <url> --body <json>` | Mock response |
| `network unroute [url]` | Remove routes |
| `network requests` | View requests |
| `network requests --filter <pat>` | Filter by URL |
| `network requests --clear` | Clear log |

## Tabs & frames

| Command | Description |
|---------|-------------|
| `tab` | List tabs |
| `tab new [url]` | New tab |
| `tab <n>` | Switch to tab N |
| `tab close [n]` | Close tab |
| `window new` | New window |
| `frame <sel>` | Switch to iframe |
| `frame main` | Back to main frame |

## Dialogs

| Command | Description |
|---------|-------------|
| `dialog accept [text]` | Accept (optional prompt text) |
| `dialog dismiss` | Dismiss |

## Browser settings

| Command | Description |
|---------|-------------|
| `set viewport <w> <h> [scale]` | Viewport size |
| `set device "iPhone 14"` | Device emulation |
| `set geo <lat> <lng>` | Geolocation |
| `set offline on/off` | Offline mode |
| `set headers <json>` | HTTP headers |
| `set credentials <u> <p>` | HTTP basic auth |
| `set media dark/light` | Color scheme |

## Mouse control

| Command | Description |
|---------|-------------|
| `mouse move <x> <y>` | Move cursor |
| `mouse down [button]` | Press button |
| `mouse up [button]` | Release button |
| `mouse wheel <dy> [dx]` | Scroll wheel |

## Downloads

```bash
download <sel> <path>          # Click to trigger download
wait --download [path]         # Await completion
```

Set default directory: `--download-path <dir>` or `AGENT_BROWSER_DOWNLOAD_PATH`

## Debugging & profiling

| Command | Description |
|---------|-------------|
| `console` | View console messages (`--clear`) |
| `errors` | View page errors (`--clear`) |
| `highlight <sel>` | Highlight element |
| `trace start [path]` | Start trace recording |
| `trace stop [path]` | Stop and save trace (.zip) |
| `profiler start` | Start Chrome DevTools profiling |
| `profiler stop [path]` | Stop and save (.json) |
| `record start <path>` | Record video (WebM) |
| `record stop` | Stop recording |
| `record restart <path>` | Restart recording |

## Auth vault

```bash
# Save (use --password-stdin for security)
echo "pass" | auth save myapp \
  --url https://app.com/login \
  --username user@example.com --password-stdin \
  --username-selector "#email" \
  --password-selector "#password" \
  --submit-selector "button[type=submit]"

auth login myapp               # Login with saved profile
auth list                      # List profiles
auth show myapp                # Show metadata (no passwords)
auth delete myapp              # Delete profile
```

## State management

| Command | Description |
|---------|-------------|
| `state save <path>` | Save cookies + storage |
| `state load <path>` | Load saved state |
| `state list` | List saved states |
| `state show <file>` | Show state summary |
| `state rename <old> <new>` | Rename state |
| `state clear [name]` | Clear specific state |
| `state clear --all` | Clear all states |
| `state clean --older-than <days>` | Delete old states |

## Sessions

| Command | Description |
|---------|-------------|
| `session` | Show current session |
| `session list` | List active sessions |

## iOS simulator

```bash
device list                                    # List simulators
-p ios --device "iPhone 16 Pro" open <url>     # Open on iOS
-p ios snapshot -i                             # Snapshot
-p ios tap @e1                                 # Tap
-p ios swipe up / down 500                     # Swipe
-p ios close                                   # Close
```

## Global flags

| Flag | Purpose |
|------|---------|
| `--session <name>` | Isolated session |
| `--session-name <name>` | Auto-persist session |
| `--profile <path>` | Persistent browser profile |
| `--state <path>` | Load storage state JSON |
| `--headers <json>` | Origin-scoped HTTP headers |
| `--executable-path <path>` | Custom browser path |
| `--extension <path>` | Load browser extension |
| `--args <args>` | Browser launch args |
| `--user-agent <ua>` | Custom User-Agent |
| `--proxy <url>` | Proxy server |
| `--proxy-bypass <hosts>` | Proxy bypass hosts |
| `--ignore-https-errors` | Skip HTTPS validation |
| `--allow-file-access` | Allow file:// URLs |
| `-p <provider>` | Provider (ios/browserbase/kernel/browseruse) |
| `--json` | JSON output |
| `--full, -f` | Full page screenshot |
| `--annotate` | Annotated screenshot |
| `--headed` | Show browser window |
| `--cdp <port\|url>` | CDP connection |
| `--auto-connect` | Auto-discover Chrome |
| `--color-scheme <scheme>` | dark/light/no-preference |
| `--download-path <path>` | Download directory |
| `--content-boundaries` | LLM safety markers |
| `--max-output <chars>` | Truncate output |
| `--allowed-domains <list>` | Domain allowlist |
| `--action-policy <path>` | Action policy JSON |
| `--confirm-actions <list>` | Require confirmation |
| `--config <path>` | Custom config file |
| `--debug` | Debug output |
| `--native` | Experimental Rust daemon |

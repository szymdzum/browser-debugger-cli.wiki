# Getting Started

## Installation

### Requirements

- **Node.js**: 22.12 or higher
- **Chrome/Chromium**: Latest stable version recommended

```bash
npm install -g browser-debugger-cli
bdg --version
```

### Platform Support

| Platform | Status | Notes |
|----------|--------|-------|
| macOS | Native | Full support |
| Linux | Native | Full support |
| Windows WSL | Supported | Run inside WSL |
| Docker | Supported | See `docs/DOCKER.md` in the repository |
| PowerShell | Not yet | Use WSL instead |
| Git Bash | Not yet | Use WSL instead |

The CLI talks to its session over a Unix domain socket. Windows users should run bdg inside WSL.

## Your First Session

### 1. Start a Session

```bash
bdg example.com
```

This:
- Launches Chrome with the DevTools Protocol enabled (headless unless `DISPLAY`/`WAYLAND_DISPLAY` is set; force with `--headless` / `--no-headless`)
- Starts the background session that keeps the connection open
- Opens the URL and waits until the page has loaded

A URL that cannot be loaded at all (DNS failure, connection refused) fails with exit code 80. A page that answers with an HTTP error still starts the session and warns, e.g. `⚠ The page responded with HTTP 500`.

Useful start options:

```bash
bdg localhost:3000 --port 9223                      # Chrome debugging port
bdg localhost:3000 --timeout 600                    # Stop 600 s after the page has loaded
bdg https://localhost:5173 --chrome-flags="--ignore-certificate-errors"
bdg localhost:3000 --user-data-dir ~/.bdg-profile   # Keep cookies/storage between sessions
bdg localhost:3000 --all                            # Record tracking domains and all bodies
```

### 2. Look Around and Interact

```bash
bdg dom query "button"                          # Find elements: [0], [1], ...
bdg dom get 0                                   # Semantic summary of match 0
bdg dom fill 'input[name="q"]' "shoes"          # Fill a field
bdg dom click 'button:has-text("Search")'       # Click by visible text
bdg page navigate example.com/about             # Load another URL and wait
bdg eval "document.title"                       # Run JavaScript in the page
bdg dom screenshot page.png                     # Screenshot (sized for vision models)
```

### 3. See What the Page Did

```bash
bdg peek                       # Last network requests and console messages
bdg network list               # All captured requests (filters, presets)
bdg console                    # Errors and warnings of the current page
bdg tail                       # Live view (Ctrl-C to quit)
```

### 4. Use Raw CDP When You Need It

```bash
bdg cdp --list                             # All domains
bdg cdp Network --list                     # Methods in a domain
bdg cdp --search cookie                    # Search methods by keyword
bdg cdp Network.getCookies --describe      # Parameters and return types
bdg cdp Runtime.evaluate --params '{"expression":"document.title","returnByValue":true}'
```

### 5. Stop the Session

```bash
bdg stop
```

Telemetry lives in the session only: export what you need (e.g. `bdg network har capture.har`) **before** `bdg stop`.

## Session Management

### Check Status

```bash
bdg status                    # Page, PIDs, port, activity
bdg status --verbose          # Also Chrome executable, mode and profile
bdg status --json             # JSON envelope
```

Without a session, `bdg status` says so (exit 0) and, if the last session ended on its own, why: `The last session ended at 7:37:41 PM: the --timeout was reached`.

All other commands need a running session and exit with code **83** ("No active session") otherwise. Only `bdg <url>` starts one.

### Clean Up

```bash
bdg cleanup                   # Remove files left by a crashed session, close its orphaned Chrome
bdg cleanup --force           # Kill a stuck session (daemon + its Chrome), then clean up
```

`cleanup` only touches bdg's own daemon and the Chrome it launched; it never kills other Chrome processes.

## Page Readiness

`bdg <url>` and `bdg page navigate/reload/back/forward` wait for the page to be ready:

1. The browser's `load` event fires
2. The network is quiet (200 ms without requests) **and** the DOM is quiet (300 ms without mutations)

`page ...` commands accept `--no-wait` to return at once. Interaction commands (`dom click`, `fill`, `hover`, `pressKey`, `scroll`) wait for network stability after the action; they accept `--no-wait` too.

## Session Files

bdg stores session data in `~/.bdg/` (override with `BDG_SESSION_DIR`):

| File | Purpose |
|------|---------|
| `daemon.sock` | Unix socket; a session is running if it accepts connections |
| `daemon.pid` | Daemon process ID (informational) |
| `session.meta.json` | Session metadata (Chrome PID, port, target) |
| `chrome.pid` | Chrome launched by bdg, kept until it is confirmed gone |
| `daemon.log` | Daemon output (rotated above 5 MB) |
| `last-session.json` | Why the last session ended (shown by `bdg status`) |
| `query-cache.json` | Element indices from the last `dom query` / `dom form` |
| `port.txt` | CDP port reused by the next session |
| `chrome-profile/` | Chrome user data (unless `--user-data-dir`) |

## Next Steps

- **[Commands](Commands)** - Full command reference
- **[For AI Agents](For-AI-Agents)** - Agent integration patterns
- **[Recipes](Recipes)** - Common workflows

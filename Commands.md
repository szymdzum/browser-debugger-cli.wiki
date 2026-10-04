# Commands Reference

Complete command reference for bdg v0.8.0. The authoritative, machine-readable version is `bdg --help --json`; every command also has `bdg <command> --help`.

## Session Lifecycle

### Start Session

```bash
bdg <url>                           # Start session with URL
bdg localhost:3000                  # Local development (http:// is added)
bdg https://example.com             # Full URL
```

**Options:**
| Flag | Description |
|------|-------------|
| `-p, --port <number>` | Chrome debugging port (default 9222; the last port is remembered per session directory) |
| `-t, --timeout <seconds>` | Stop the session this many seconds after the page has loaded |
| `--headless` / `--no-headless` | Run Chrome without / with a window (default: headless unless `DISPLAY` or `WAYLAND_DISPLAY` is set) |
| `-u, --user-data-dir <path>` | Chrome profile directory (default: `~/.bdg/chrome-profile`) |
| `--chrome-flags <flags>` | Extra Chrome flags, space-separated (or `BDG_CHROME_FLAGS`) |
| `--chrome-ws-url <url>` | Attach to an existing Chrome (browser or page DevTools WebSocket URL) |
| `-a, --all` | Record tracking/analytics domains and capture every response body (incl. binary) |
| `-m, --max-body-size <megabytes>` | Maximum response body size (default 5) |
| `-q, --quiet` | Minimal output |
| `-j, --json` | JSON envelope with `targetUrl`, `port`, `chromePid`, `documentStatus`, ... |

Only one session runs per session directory. A second `bdg <url>` exits 84 and reports the running session. An unreachable URL exits 80.

### Check Status

```bash
bdg status                          # Page, PIDs, port, activity, auto-stop time
bdg status --verbose                # Also Chrome executable, mode and profile
bdg status --json                   # { active, pageState, activity, autoStopAt?, ... }
```

Without a session: `{ "active": false }`, plus `lastSession` (`reason`, `endedAt`) when the last session ended on its own (Chrome crashed, page closed, `--timeout` reached). Exit code 0 either way.

### Stop Session

```bash
bdg stop                            # Close Chrome (if bdg launched it) and end the session
```

`--kill-chrome` is still accepted but has no extra effect. A Chrome attached with `--chrome-ws-url` keeps running.

### Cleanup

```bash
bdg cleanup                         # Remove files left by a crashed session, close its orphaned Chrome
bdg cleanup --force                 # Kill a stuck session (daemon + its Chrome), then clean up
bdg cleanup --remove-output         # Also remove a legacy session.json
```

`--aggressive` is an alias for `--force`. Neither touches Chrome processes bdg did not launch.

---

## Page Navigation

```bash
bdg page navigate https://example.com/next   # Load a URL and wait for it
bdg page reload
bdg page back                                # History back / forward
bdg page forward
bdg page navigate example.com --no-wait      # Return at once
bdg page navigate example.com --json         # { action, url, title, status }
```

- Reports the document's HTTP status and warns on 4xx/5xx (`⚠ The page responded with HTTP 404`)
- Unreachable URL: exit 80. `page back` with no history entry: exit 81

---

## DOM Commands

### Selectors

All DOM commands take CSS selectors and search the page like a user sees it: the document, **open shadow roots** and **same-origin iframes**. Three filters may be added at the **end** of a selector:

| Filter | Keeps elements whose... |
|--------|-------------------------|
| `:has-text("text")` | rendered text contains `text` (case-insensitive); also matches ancestors, so give an element selector |
| `:text-is("text")` | rendered text is exactly `text` (case-sensitive, whitespace collapsed) |
| `:visible` | box is non-empty and visible (`opacity: 0` still counts as visible) |

```bash
bdg dom click 'button:has-text("Save")'
bdg dom click 'nav a:text-is("Home")'
bdg dom query 'li:visible'
bdg dom fill 'input[name="q"]:visible' "shoes"
```

Filters elsewhere in a selector (`div:has-text("x") > button`) are rejected with exit 81. Cross-origin iframes and closed shadow roots are not searched (use `dom eval --frame` for cross-origin iframes).

### Indices

`dom query`, `dom form` and `dom a11y query` number their results from **0**. Use the number instead of a selector in later commands (`bdg dom click 0`). An index addresses that exact element; if it is gone (removed, page navigated), the command exits **87**: re-run the query.

`--index <n>` picks the n-th match (0-based) when a selector matches several elements.

### Query Elements

```bash
bdg dom query "button"              # [0] <button type="submit"> Sign in ...
bdg dom query ".error" --json       # { selector, count, nodes: [{ index, nodeId, tag, id?, preview?, ... }] }
```

- Previews are the rendered text (hidden parts left out)
- Human output lists the first 50 matches; `--json` has all
- No match: exit 83

### Get Element Details

```bash
bdg dom get "h1"                    # [Heading L1] "Login"
bdg dom get 0                       # By index
bdg dom get "h1" --raw              # <h1>Login</h1>
bdg dom get "button" --raw --all    # All matches
bdg dom get "button" --raw --nth 2  # Third match (0-based)
bdg dom get --node-id 123           # Node id from query / get --raw / a11y describe
```

`--all` and `--nth` require `--raw` (exit 81 otherwise).

### Interact

```bash
# Fill
bdg dom fill "#username" "admin"
bdg dom fill 0 "value"                          # By index
bdg dom fill "#country" "Poland"                # <select>: by value or label
bdg dom fill "#tags" "a,c"                      # <select multiple>: several options ("" = none)
bdg dom fill "#agree" true                      # Checkbox: true/false, yes/no, on/off, 1/0
bdg dom fill "#upload" "./a.png,./b.png"        # File input: one or more paths ("" clears)
bdg dom fill "#search" "q" --no-blur            # Keep focus after filling

# Click and hover
bdg dom click "#login-btn"
bdg dom click "button" --index 2                # Third match
bdg dom click ".row" --double                   # Double-click
bdg dom click ".row" --right                    # Right-click (context menu)
bdg dom hover "nav .menu"                       # Hover menus, tooltips

# Keys
bdg dom pressKey "#search" Enter
bdg dom pressKey "input" ArrowDown --times 3
bdg dom pressKey "textarea" a --modifiers ctrl  # Ctrl+A (shift, ctrl, alt, meta; aliases cmd, control, option)
bdg dom pressKey "body" Escape

# Submit
bdg dom submit "#login-form"                    # Submit with the form's default button
bdg dom submit "#login-form" --wait-navigation  # Wait for the next page
bdg dom submit "#login-form" --wait-network 2000 --timeout 10000

# Scroll
bdg dom scroll "footer"                         # Element into view
bdg dom scroll --down 500                       # Also --up, --left, --right
bdg dom scroll --bottom                         # Or --top
```

**Behavior:**
- Real mouse and keyboard input; `click`/`hover` fall back to DOM events with a warning when the element is covered or has no size
- `click`, `fill`, `hover`, `pressKey` wait for network stability afterwards (`--no-wait` to skip); `scroll` waits for lazy-loaded content
- Warnings for a selector matching several elements, a hidden/inert field, or a field behind a modal
- Disabled, read-only fields and values the browser would not accept (bad color, out-of-range range value) exit 81
- `submit` refuses a form with invalid fields or a disabled submit button (81)
- `alert`/`confirm`/`prompt` dialogs are accepted automatically and listed in the result and in `bdg console`
- Password values are masked in the output

### Forms

```bash
bdg dom form                        # Most relevant form: fields, values, validation, suggested commands
bdg dom form --brief                # Names, types, required, values
bdg dom form --all                  # Every form
bdg dom form --json                 # { formCount, selectedForm, forms: [{ fields, buttons, summary }] }
```

Field numbers are indices for `dom fill` / `dom click`. No forms: exit 88. A form inside an iframe: exit 89 with how to reach its fields.

### Event Listeners

```bash
bdg dom listeners "#save"                       # Listeners that run for the element
bdg dom listeners "#save" --type click,keydown  # Only these event types
bdg dom listeners 0 --json
```

Lists listeners on the element, its ancestors (through open shadow roots), document and window, grouped by event type, nearest first, with handler name, source preview and location:

```text
click
  ancestor  div#root  delegated  script 4:10:77  function delegated(e){ ... }
```

Delegated handlers (React, jQuery) show up on the ancestor they are attached to. No listeners is not an error (exit 0).

### Evaluate JavaScript

```bash
bdg eval "document.title"                       # Shortcut for: bdg dom eval
bdg dom eval 'document.querySelector("h1").textContent'
bdg dom eval 'await fetch("/api/me").then(r => r.status)'   # Top-level await works
bdg dom eval "location.href" --json             # { result, type }
```

- Works like the DevTools console: `const`/`let` may be re-declared in later calls
- Values JSON cannot represent are described (`NaN`, `123n`, `button#submit`, `Map(1) {...}`)
- A script that throws exits **91**; a script running over 20 s is terminated and exits **102** (the page stays usable)

### Iframes

```bash
bdg dom frames                                  # [0] http://localhost:8940/frame.html  name=widget  same-origin
                                                # [1] http://127.0.0.1:8941/frame.html  #pay  cross-origin, out-of-process
bdg eval --frame 1 'window.config'              # By index (main page is not listed)
bdg eval --frame pay 'document.title'           # By name or id of the <iframe>
bdg dom eval --frame 127.0.0.1 'location.href'  # By part of the URL
```

`--frame` works for cross-origin iframes too. Several matching frames: exit 81 (they are listed); no match: exit 83.

### Screenshots

```bash
bdg dom screenshot page.png                     # Full page, resized for vision models (1568 px max edge)
bdg dom screenshot view.jpg --no-full-page      # Viewport; .jpg/.jpeg is JPEG, else PNG
bdg dom screenshot full.png --no-resize         # Full resolution
bdg dom screenshot btn.png --selector "#save"   # One element (or --index <n>)
bdg dom screenshot foot.png --scroll "footer"   # Scroll first, capture viewport
bdg dom screenshot hq.jpg --quality 100
bdg dom screenshot frames/ --follow --interval 500 --limit 10   # Frame sequence into a directory
```

`--json` reports `path`, `width`, `height`, `finalTokens`, `resized`, ...

### Accessibility

```bash
bdg dom a11y tree                               # Indented tree (first 50 nodes; --json for all)
bdg dom a11y query role=button                  # Numbered results, usable as indices
bdg dom a11y query 'role=button name="Sign in"' # Fields separated by spaces or commas; * wildcard
bdg dom a11y describe "button[type=submit]"     # Or an index
bdg dom a11y "Sign in"                          # Quick search by accessible name
```

---

## Network Commands

### List Requests

```bash
bdg network list                                # Last 100 requests
bdg network list --last 0                       # All
bdg network list --filter "status-code:>=400"
bdg network list --filter "domain:api.* method:POST"   # AND
bdg network list --filter "!domain:cdn.*"       # Negate with !
bdg network list --preset errors
bdg network list --type XHR,Fetch
bdg network list --follow                       # Stream new requests
bdg network list --verbose                      # Full URLs
bdg network list --json                         # { requests, totalCount, filteredCount }
```

**Filters:** `status-code:`, `domain:`, `method:`, `mime-type:`, `resource-type:`, `larger-than:`, `duration:`, `has-response-header:`, `is:from-cache`, `is:running`, `is:failed`, `scheme:`. Operators for numbers: `=`, `>=`, `<=`, `>`, `<`.

**Presets:** `errors`, `api`, `large`, `cached`, `documents`, `media`, `scripts`, `failed`, `pending`, `slow` (see [Quick Reference](Quick-Reference#presets)).

### HAR Export

```bash
bdg network har                                 # ~/.bdg/capture-YYYY-MM-DD-HHMMSS.har
bdg network har capture.har                     # Custom path
bdg network har - | jq '.log.entries | length'  # To stdout
bdg network har errors.har --filter "status-code:>=400"
```

HAR 1.2 (opens in Chrome DevTools). Includes WebSocket messages. Export before `bdg stop`: data is discarded with the session.

### Headers and Cookies

```bash
bdg network headers                             # Main document request
bdg network headers <requestId>                 # A specific request
bdg network headers --header content-security-policy
bdg network document                            # Main document (same as headers without id)
bdg network getCookies                          # Cookies of the current page
bdg network getCookies --url https://api.example.com
```

---

## Console

```bash
bdg console                         # Current page: errors and warnings, deduplicated
bdg console --list                  # All messages, chronological (-l)
bdg console --history               # All page loads, not just the current one (-H)
bdg console --level error           # error, warning, info (includes log), debug
bdg console --last 50
bdg console --follow                # Stream new messages (-f)
bdg console --json                  # { errors, warnings, summary }
```

Objects are expanded, format strings (`%s`, `%d`) are applied, and browser messages (failed loads, CORS, security) and messages from iframes and workers are included.

---

## Monitoring and Details

```bash
bdg peek                            # Last 10 network requests and console messages
bdg peek --last 50                  # 0 = all
bdg peek --network                  # Network only (-n); --console (-c) for console only
bdg peek --type XHR,Fetch           # Resource types
bdg peek --verbose                  # Full URLs
bdg peek --follow                   # Refresh every second
bdg tail                            # Live view, like tail -f (--interval <ms>)
bdg details network <requestId>     # Headers, timing, body (WebSocket messages too)
bdg details console <index>         # Message with arguments and stack
```

`peek --dom` was removed in v0.8.0: use `bdg dom a11y tree` or `bdg dom query` for page structure.

---

## CDP Commands

```bash
bdg cdp --list                      # All domains
bdg cdp Network --list              # Methods in a domain
bdg cdp --search cookie             # Search all domains
bdg cdp Network --search cookie     # Search one domain
bdg cdp Network.getCookies --describe
bdg cdp Network.getCookies          # Execute (method names are case-insensitive)
bdg cdp Runtime.evaluate --params '{"expression":"document.title","returnByValue":true}'
bdg cdp Network.getCookies | jq '.data.result.cookies[] | select(.httpOnly)'
```

Results come as `{ data: { method, result } }`. A few methods that would break the session are blocked and point to the bdg command to use instead (`Page.close`, `Browser.close` → `bdg stop`; `Page.captureScreenshot` → `bdg dom screenshot`).

---

## Output Format

Every `--json` output is one envelope on stdout; logs and hints go to stderr.

```json
{ "version": "0.8.0", "success": true, "data": { } }
```

```json
{
  "version": "0.8.0",
  "success": false,
  "error": "No active session",
  "suggestion": "Start a session with: bdg <url>",
  "exitCode": 83
}
```

`exitCode` equals the process exit code. Follow modes (`-f --json`) print one envelope per update. See [For AI Agents](For-AI-Agents#json-envelope).

---

## Global Options

| Flag | Description |
|------|-------------|
| `-j, --json` | JSON envelope (before or after the subcommand) |
| `-q, --quiet` | Hide tips, "Next steps" and "Suggestions" |
| `--debug` | Debug logging |
| `--help` | Help for any command |
| `-V, --version` | Version (`--version --json` for JSON) |
| `--help --json` | Machine-readable schema: commands, options, exit codes |

## Environment Variables

| Variable | Description |
|----------|-------------|
| `BDG_SESSION_DIR` | Session directory (default `~/.bdg`) |
| `BDG_CHROME_FLAGS` | Extra Chrome flags, like `--chrome-flags` |
| `BDG_NO_SANDBOX=1` | Launch Chrome with `--no-sandbox` (set automatically in Docker or as root on Linux) |

# Recipes

Common workflows and automation patterns.

## Best Practices

**Prefer high-level commands** when available:
- `bdg eval` instead of `bdg cdp Runtime.evaluate`
- `bdg page navigate` instead of `bdg cdp Page.navigate`
- `bdg network cookies` instead of `bdg cdp Network.getCookies`
- `bdg dom ...` commands for interaction: they wait, hit-test and explain failures

**Use `--json`** when piping to `jq`. Every JSON output is an envelope, so results are under `.data`.

**Automatic waiting**: `page` commands wait for the page to load; `dom click`, `fill`, `hover` and `press-key` wait for the requests they start. For anything shown later, use `bdg dom wait` - no `sleep` needed.

**Read the action result**: actions report `Page:` (navigation), `New text:` (messages that appeared) and the requests they started, so a follow-up `eval` is rarely needed.

## Forms and Login

### Fill and Submit a Login Form

```bash
bdg https://app.example.com/login
bdg dom form --brief                                  # See fields, types, required
bdg dom fill 'input[name="email"]' "me@example.com"
bdg dom fill 'input[type="password"]' "secret"        # Shown as ******** in the output
bdg dom click 'button:has-text("Sign in")'            # Result says where we landed
```

```text
Page:          navigated to https://app.example.com/dashboard (200)
```

A wrong password shows up the same way, as `New text: "Your password is invalid!" (div#flash.flash.error)`.

Or submit the form itself and wait for the next page:

```bash
bdg dom submit "#login" --wait-navigation --json | jq '.data.navigation'
```

If the submission is refused (exit 81), the error lists the invalid fields.

### Fill by Index from `dom form`

```bash
bdg dom form                       # Fields numbered [0], [1], ... (dialog forms first)
bdg dom fill 0 "user@example.com"
bdg dom fill 1 "SecurePass123"
bdg dom fill 2 true                # Checkbox
bdg dom form                       # "READY to submit", or e.g. "2 required fields empty: Last Name, Zip"
```

If `fill` warns `The field's value is "" after filling (expected "Lovelace")`, the page rejected or moved the input; `the value appeared in input#first-name instead` says where it went.

### Fill a Field by Its Row or Label Text

```bash
bdg dom fill 'label:has-text("Customer name") input' "Ada"
bdg dom fill 'label:has-text("Customer name")' "Ada"        # A label acts as its control
bdg dom click 'li:has-text("Write report") .toggle'
```

### Accept a Consent Dialog

```bash
bdg dom a11y query 'role=button name=Accept all'   # Finds it in a same-site iframe too
bdg dom click 0
```

While such a dialog is open, `dom layout` reports content below the fold as `page scrolling is locked (…), likely by dialog …`.

### Selects, Multi-Selects and File Uploads

```bash
bdg dom fill "#country" "Poland"            # By option value or label
bdg dom fill "#tags" "news,offers"          # <select multiple>
bdg dom fill "#avatar" "./me.png"           # File input (paths relative to the current directory)
bdg dom fill "#docs" "./a.pdf,./b.pdf"      # Several files
```

### Search and Extract Results

```bash
bdg https://example.com
bdg dom fill "#search" "query"
bdg dom press-key "#search" Enter
bdg dom query ".result-item:visible" --json | jq '.data.count'
```

## Navigation

### Navigate and Check the Status

```bash
bdg page navigate https://example.com/pricing --json | jq '.data | {status, title}'
# {"status": 200, "title": "Pricing"}
```

HTTP errors don't fail the command but warn (`⚠ The page responded with HTTP 404`); an unreachable host exits 80:

```bash
if ! bdg page navigate https://example.com/next -q; then
  echo "navigation failed: $?"
fi
```

### Click a Link and Wait for the Next Page

```bash
bdg dom click 'a:text-is("About")'    # Page: navigated to https://example.com/about (200)
bdg page info                          # URL and title
bdg page back
```

### Wait for an Element (SPA routes, hydration)

```bash
bdg dom click 'a:has-text("Dashboard")'
bdg dom wait "#dashboard" --visible           # ✓ div#dashboard visible after 0.8s
bdg dom wait ".spinner" --gone                # Or wait for a spinner to go away
```

A timeout (default 10 s, `--timeout <ms>`) exits 102 with what the page showed last. When a click returns `(page still changing)` (JSON `settled: false`, with `pending` saying what: `requests`, `navigation`, `loading`, `domChanging` or `busy`), wait for the result the same way.

### Download a File

```bash
bdg dom click 'a:has-text("Export CSV")'
# Download: report.csv → /Users/me/.bdg/downloads/report.csv (completed, 15 B)
bdg dom click 'a:has-text("Export CSV")' --json | jq -r '.data.downloads[].path'
bdg status --json | jq '.data.activity.downloads'   # Every download of the session, also later ones
```

A Chrome bdg launched saves downloads into `downloads/` of the session directory, never your `~/Downloads`; a taken name gets ` (1)`, ` (2)`…. A download still running as the click returns is `inProgress` and appears at its `path` once complete. With `--chrome-ws-url` downloads go to that Chrome's own folder.

## Debugging

### "Click Does Nothing": Find the Event Listeners

```bash
bdg dom click "#save"
# ⚠ Element Clicked (nothing observed within about half a second: no DOM change, requests or navigation; later results are not watched: look with bdg dom query, bdg peek or bdg dom screenshot)
bdg dom listeners "#save"
```

```text
Event listeners for button#save (93: 3 on the element, 74 on ancestors, 16 on document and window)

click
  target    button#save  handleSave  script 12:1:2345  [React onClick] ()=>f(e)
  document  document     rowClicked  script 5:3:12     [jQuery, delegate .row] function rowClicked() { … }
```

React `on…` props and jQuery handlers are shown with their real name and source.

- No listeners at all: the handler is missing (not bound yet, wrong element) - check `bdg console` for errors
- Listener present: check whether the click reached the element. If `dom click` warns that it fell back to DOM events, the element was covered or had no size; `bdg dom layout "#save"` names what covers it
- Narrow the list: `--type click,pointerdown`

### Evaluate Inside a Cross-Origin Iframe

```bash
bdg dom frames
# [0] https://shop.example/widget  name=widget  same-origin
# [1] https://pay.example/checkout  #pay  cross-origin, out-of-process

bdg eval --frame pay 'document.title'            # By <iframe> name or id
bdg eval --frame 1 'window.config'               # By index
bdg eval --frame pay.example 'location.href'     # By part of the URL
```

Same-origin iframes need no `--frame` for DOM commands: `dom query`, `click`, `fill` search them automatically.

### Elements Inside Web Components

Open shadow roots are searched by every DOM command:

```bash
bdg dom click 'my-dialog button:has-text("Confirm")'
bdg dom query "my-component input"
```

Closed shadow roots cannot be reached.

### Watch Console Errors While You Interact

```bash
bdg console --follow --level error &     # Stream errors in the background
bdg dom click 'button:has-text("Checkout")'
kill %1
bdg console details 3                    # Full message with stack
```

## Network Analysis

### Capture a HAR to Stdout and Query It with jq

```bash
bdg network har - | jq -r '.log.entries[] | "\(.response.status) \(.request.method) \(.request.url)"'

# Slowest five requests
bdg network har - | jq -r '.log.entries | sort_by(-.time) | .[:5][] | "\(.time | floor)ms \(.request.url)"'

# Only failures, to a file
bdg network har failures.har --filter "status-code:>=400"
```

Export before `bdg stop`; the data is discarded with the session. The export is sanitized by default: credentials in headers, cookies, URLs, request and response bodies and WebSocket messages become `[redacted]` (`--include-sensitive` keeps them).

### Find Failed and Slow Requests

```bash
bdg network list --preset errors
bdg network list --preset failed            # No response at all (DNS, refused, blocked)
bdg network list --preset slow              # 1 s or more
bdg network list --preset api --filter "status-code:>=400" --json | jq -r '.data.requests[].url'
```

### Stream API Calls While Using the Page

```bash
bdg network list --follow --preset api
```

### Check Security Headers

```bash
bdg network headers --header content-security-policy
bdg network headers --header strict-transport-security
bdg network headers --header x-frame-options
```

### Inspect a Request in Detail

```bash
bdg network list --filter "method:POST"
bdg network details <requestId>             # Headers, timing, body; WebSocket messages
```

## Accessibility Testing

### Find Buttons Without a Name

```bash
bdg dom a11y tree --limit 0 --json | jq '[.data.nodes[] | select(.role == "button" and ((.name // "") == ""))]'
```

### Check Heading Structure

```bash
bdg dom a11y query role=heading
```

### Act on an Accessibility Match

```bash
bdg dom a11y query 'role=button name="Sign in"'
bdg dom click 0
```

## Screenshots and Viewports

### Fixed Viewport and Dark Mode

```bash
bdg https://example.com --viewport 1280x800 --color-scheme dark
bdg status                          # Viewport: 1265×800 (emulated 1280x800)
bdg dom screenshot dark.png
```

### Is It Visible? (without a screenshot)

```bash
bdg dom layout ".cta"
# [0] a.cta "Sign up"  420,1180 120×40  below fold (scroll down 500px to centre it)
```

### Why Does It Look Like That? (without a screenshot)

```bash
bdg dom inspect ".topbar"            # hints: justify-content has no effect: display is block → …
bdg dom inspect ".btn-primary" --why background-color
# why    background-color = #9db8ff
#          ✓ background: #9db8ff  .card .btn (app.css:18) [0,2,0]
#          ✗ background: #4f8cff  .btn-primary (app.css:17) [0,1,0]
```

### Check a Breakpoint

```bash
bdg page emulate --viewport 900x700
bdg dom inspect h1 --props font-size,line-height --rules
bdg page emulate --reset
```

### Mobile Screenshot

```bash
bdg cdp Emulation.setDeviceMetricsOverride --params '{"width":375,"height":812,"deviceScaleFactor":3,"mobile":true}'
bdg dom screenshot mobile.png
```

### Screenshot One Element

```bash
bdg dom screenshot card.png ".pricing-card:visible"
```

### Record a Short Frame Sequence

```bash
bdg dom screenshot frames/ --follow --interval 500 --limit 10
```

## Web Scraping

### Extract All Links

```bash
bdg https://example.com
bdg eval 'Array.from(document.querySelectorAll("a")).map(a => ({text: a.textContent.trim(), href: a.href}))'
bdg stop
```

### Get Page Title and Meta

```bash
bdg eval "document.title"
bdg eval 'document.querySelector("meta[name=description]")?.content'
```

## Cookies and Storage

```bash
bdg network cookies
bdg network cookies --json | jq '.data'
bdg cdp Network.getCookies --json | jq '.data.result.cookies[] | select(.httpOnly)'
bdg cdp Network.clearBrowserCookies
bdg eval 'Object.keys(localStorage)'
```

### Grab Auth Tokens

```bash
bdg network headers <id> --header authorization          # Bearer token the app sent (id from network list)
bdg eval "localStorage.getItem('access_token')"          # Token kept in localStorage
```

### Reuse a Logged-In Session from the Shell

Log in once in the browser, then call the API with its cookies (`HttpOnly` ones included):

```bash
COOKIES=$(bdg network cookies --json | jq -r '[.data[] | "\(.name)=\(.value)"] | join("; ")')
curl -H "Cookie: $COOKIES" localhost:3000/api/me
```

Keep cookies between sessions with a profile directory: `bdg <url> --user-data-dir ~/.bdg-myapp`.

## Performance Metrics

```bash
bdg cdp Performance.enable
bdg cdp Performance.getMetrics --json | jq '.data.result.metrics[] | select(.name | contains("Heap"))'
bdg cdp Performance.getMetrics --json | jq '.data.result.metrics | from_entries'    # All metrics as one object
```

Slow it down to see how the page behaves on a weak device or network:

```bash
bdg cdp Emulation.setCPUThrottlingRate --params '{"rate":4}'
bdg cdp Network.emulateNetworkConditions --params '{"offline":false,"latency":400,"downloadThroughput":50000,"uploadThroughput":20000}'
```

## Headless Automation

### CI/CD Pattern

```bash
#!/bin/bash
set -e

bdg https://example.com --headless -q
trap 'bdg stop -q' EXIT

# Fail when the page shows an error (dom query exits 83 when nothing matches)
if bdg dom query ".error:visible" -q >/dev/null 2>&1; then
  echo "Error banner visible"; exit 1
fi

# Fail on console errors
bdg console --json | jq -e '.data.errors | length == 0' >/dev/null

bdg dom screenshot evidence.png
bdg network har ci-run.har
```

### Batch Processing

```bash
for url in https://example1.com https://example2.com; do
  bdg "$url" --headless -q
  bdg dom screenshot "$(echo "$url" | sed 's/[^a-zA-Z0-9]/_/g').png" -q
  bdg stop -q
done
```

### Auto-Stop After a Time Limit

```bash
bdg https://example.com --stop-after 300  # Stops 5 minutes after the page has loaded
bdg status --json | jq -r '.data.autoStopAt'
```

## Framework-Specific Patterns

### React: Get Component State (dev builds)

```bash
bdg eval '
  const el = document.querySelector("#app");
  const key = Object.keys(el).find(k => k.startsWith("__reactFiber"));
  el[key]?.memoizedState;
'
```

### Angular: Wait for Bootstrap

```bash
bdg dom wait "app-root *"           # The root component rendered something
```

## Advanced Patterns

### Emulate a Mobile Device

```bash
bdg cdp Emulation.setDeviceMetricsOverride --params '{"width":375,"height":812,"deviceScaleFactor":3,"mobile":true}'
bdg cdp Emulation.setUserAgentOverride --params '{"userAgent":"Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) AppleWebKit/605.1.15"}'
bdg page reload
```

### Use Microsoft Edge

```bash
CHROME_PATH="/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge" bdg https://example.com   # macOS
CHROME_PATH=/usr/bin/microsoft-edge bdg https://example.com                                         # Linux
```

Every command works the same; any Chromium-based browser can be used this way.

### Attach to a Chrome You Already Run

```bash
# Chrome started with --remote-debugging-port=9222 --user-data-dir=<dir>, logged in by hand
bdg https://example.com --chrome-ws-url 9222
```

bdg uses the first open tab; that Chrome keeps running after `bdg stop`.

### Debug the Tab You Already Have Open

```bash
# Once: enable chrome://inspect/#remote-debugging in your Chrome
bdg attach                          # List the open tabs: [0] title — url
bdg attach checkout                 # Attach to the tab whose URL or title matches; no reload
bdg console                         # Includes messages from before the attach
bdg dom query "button"
bdg stop                            # Only detaches; the tab and Chrome keep running
```

### Parallel Sessions (one per agent)

```bash
bdg https://a.example --session agent-1
bdg https://b.example --session agent-2      # Picks a free port above 9222
bdg sessions
bdg dom query "h1" --session agent-2
bdg stop --session agent-1
bdg cleanup --session agent-1 --purge        # Delete its profile and logs
```

# Recipes

Common workflows and automation patterns.

## Best Practices

**Prefer high-level commands** when available:
- `bdg eval` instead of `bdg cdp Runtime.evaluate`
- `bdg page navigate` instead of `bdg cdp Page.navigate`
- `bdg network getCookies` instead of `bdg cdp Network.getCookies`
- `bdg dom ...` commands for interaction: they wait, hit-test and explain failures

**Use `--json`** when piping to `jq`. Every JSON output is an envelope, so results are under `.data`.

**Automatic waiting**: `page` commands wait for the page to load; `dom click`, `fill`, `hover` and `pressKey` wait for network stability - no `sleep` needed in most cases.

## Forms and Login

### Fill and Submit a Login Form

```bash
bdg https://app.example.com/login
bdg dom form --brief                                  # See fields, types, required
bdg dom fill 'input[name="email"]' "me@example.com"
bdg dom fill 'input[type="password"]' "secret"        # Shown as ******** in the output
bdg dom click 'button:has-text("Sign in")'            # Click by visible text
bdg status --json | jq -r '.data.pageState.url'       # Where did we land?
```

Or submit the form itself and wait for the next page:

```bash
bdg dom submit "#login" --wait-navigation --json | jq '.data.navigationOccurred'
```

If the submission is refused (exit 81), the error lists the invalid fields.

### Fill by Index from `dom form`

```bash
bdg dom form                       # Fields numbered [0], [1], ...
bdg dom fill 0 "user@example.com"
bdg dom fill 1 "SecurePass123"
bdg dom fill 2 true                # Checkbox
bdg dom form                       # Check "ready" state again
```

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
bdg dom pressKey "#search" Enter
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
bdg dom click 'a:text-is("About")'
bdg status --json | jq -r '.data.pageState | "\(.url) - \(.title)"'
bdg page back
```

### Wait for an Element (SPA routes, hydration)

`dom query` exits 83 when nothing matches, so it works directly in a loop:

```bash
bdg dom click 'a:has-text("Dashboard")'
until bdg dom query "#dashboard:visible" -q >/dev/null 2>&1; do
  sleep 0.5
done
```

## Debugging

### "Click Does Nothing": Find the Event Listeners

```bash
bdg dom click "#save"            # Succeeds, but nothing happens
bdg dom listeners "#save"
```

```text
Event listeners for button#save (1)

click
  ancestor  div#root  delegated  script 4:10:77  function delegated(e){ ... }

Note: click has no listener on the element itself; frameworks like React and jQuery delegate events to a root container, document or window, so these still run for it
```

- No listeners at all: the handler is missing (not bound yet, wrong element) - check `bdg console` for errors
- Listener present: check whether the click reached the element. If `dom click` warns that it fell back to DOM events, the element was covered or had no size; the warning names what covers it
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
bdg details console 3                    # Full message with stack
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

Export before `bdg stop`; the data is discarded with the session.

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
bdg details network <requestId>             # Headers, timing, body; WebSocket messages
```

## Accessibility Testing

### Find Buttons Without a Name

```bash
bdg dom a11y tree --json | jq '[.data.nodes[] | select(.role == "button" and ((.name // "") == ""))]'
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

### Desktop and Mobile Screenshots

```bash
bdg https://example.com
bdg cdp Emulation.setDeviceMetricsOverride --params '{"width":1920,"height":1080,"deviceScaleFactor":1,"mobile":false}'
bdg dom screenshot desktop.png
bdg cdp Emulation.setDeviceMetricsOverride --params '{"width":375,"height":812,"deviceScaleFactor":3,"mobile":true}'
bdg dom screenshot mobile.png
```

### Screenshot One Element

```bash
bdg dom screenshot card.png --selector ".pricing-card:visible"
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
bdg network getCookies
bdg network getCookies --json | jq '.data'
bdg cdp Network.getCookies | jq '.data.result.cookies[] | select(.httpOnly)'
bdg cdp Network.clearBrowserCookies
bdg eval 'Object.keys(localStorage)'
```

Keep cookies between sessions with a profile directory: `bdg <url> --user-data-dir ~/.bdg-myapp`.

## Performance Metrics

```bash
bdg cdp Performance.enable
bdg cdp Performance.getMetrics | jq '.data.result.metrics[] | select(.name | contains("Heap"))'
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
bdg https://example.com --timeout 300     # Stops 5 minutes after the page has loaded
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
until bdg eval 'typeof ng !== "undefined"' --json | jq -e '.data.result == true' >/dev/null; do
  sleep 0.5
done
```

## Advanced Patterns

### Emulate a Mobile Device

```bash
bdg cdp Emulation.setDeviceMetricsOverride --params '{"width":375,"height":812,"deviceScaleFactor":3,"mobile":true}'
bdg cdp Emulation.setUserAgentOverride --params '{"userAgent":"Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) AppleWebKit/605.1.15"}'
bdg page reload
```

### Attach to a Chrome You Already Run

```bash
# Chrome started with --remote-debugging-port=9222
bdg https://example.com --chrome-ws-url "$(curl -s http://127.0.0.1:9222/json/version | jq -r .webSocketDebuggerUrl)"
```

bdg uses the first open tab; that Chrome keeps running after `bdg stop`.

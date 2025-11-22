# Recipes

Common workflows and automation patterns.

## Web Scraping

### Extract All Links

```bash
bdg https://example.com
bdg cdp Runtime.evaluate --params '{
  "expression": "Array.from(document.querySelectorAll(\"a\")).map(a => ({text: a.textContent.trim(), href: a.href}))",
  "returnByValue": true
}' | jq '.result.value'
bdg stop
```

### Get Page Title and Meta

```bash
bdg https://example.com
bdg cdp Runtime.evaluate --params '{"expression":"document.title","returnByValue":true}'
bdg cdp Runtime.evaluate --params '{
  "expression": "document.querySelector(\"meta[name=description]\")?.content",
  "returnByValue": true
}'
```

### Screenshot with Custom Viewport

```bash
bdg https://example.com
bdg cdp Emulation.setDeviceMetricsOverride --params '{"width":1920,"height":1080,"deviceScaleFactor":1,"mobile":false}'
bdg dom screenshot desktop.png
bdg cdp Emulation.setDeviceMetricsOverride --params '{"width":375,"height":812,"deviceScaleFactor":3,"mobile":true}'
bdg dom screenshot mobile.png
```

## Form Automation

### Login Flow

```bash
bdg https://app.example.com/login
bdg dom fill "#username" "admin"
bdg dom fill "#password" "secret"
bdg dom click "#login-btn"
# Wait for redirect
sleep 2
bdg dom eval "window.location.href"
```

### Search and Extract Results

```bash
bdg https://example.com
bdg dom fill "#search" "query"
bdg dom pressKey "#search" Enter
sleep 1
bdg dom query ".result-item" --json | jq '.count'
```

## Network Analysis

### Find Failed Requests

```bash
bdg https://example.com
bdg peek --network --json | jq '.data.network[] | select(.status >= 400)'
```

### Export HAR for Analysis

```bash
bdg https://example.com
# Browse around...
bdg network har session.har
bdg stop
# Open session.har in Chrome DevTools or HAR Viewer
```

### Check Security Headers

```bash
bdg https://example.com
bdg network headers --header content-security-policy
bdg network headers --header strict-transport-security
bdg network headers --header x-frame-options
```

### Monitor XHR/Fetch Requests

```bash
bdg https://app.example.com
bdg tail --network
# Or filter to API calls only
bdg peek --type XHR,Fetch --json
```

## Accessibility Testing

### Find Unlabeled Buttons

```bash
bdg https://example.com
bdg dom a11y query role=button --json | jq '.nodes[] | select(.name == null or .name == "")'
```

### Verify Form Labels

```bash
bdg dom a11y query role=textbox --json | jq '.nodes[] | {id: .nodeId, label: .name}'
```

### Check Heading Structure

```bash
bdg dom a11y query role=heading --json | jq '.nodes[] | {level: .properties.level, name: .name}'
```

## Performance

### Get Performance Metrics

```bash
bdg https://example.com
bdg cdp Performance.enable
bdg cdp Performance.getMetrics | jq '.metrics[] | select(.name | contains("Heap"))'
```

### Trace Page Load

```bash
bdg cdp Tracing.start --params '{"categories":"devtools.timeline"}'
# Load page or perform actions
bdg cdp Tracing.end
```

## Polling Patterns

### Wait for Element

```bash
while ! bdg dom query "#loaded" --json | jq -e '.count > 0'; do
  sleep 0.5
done
echo "Element appeared"
```

### Wait for Network Idle

```bash
bdg https://example.com
# Network idle is automatic, but for manual control:
while bdg peek --network --json | jq -e '[.data.network[] | select(.status == null)] | length > 0'; do
  sleep 0.5
done
```

## Cookie Management

### Get All Cookies

```bash
bdg cdp Network.getCookies | jq '.cookies'
```

### Get HttpOnly Cookies

```bash
bdg cdp Network.getCookies | jq '.cookies[] | select(.httpOnly)'
```

### Clear Cookies

```bash
bdg cdp Network.clearBrowserCookies
```

## Console Monitoring

### Watch for Errors

```bash
bdg https://example.com
bdg tail --console
# Or get errors only
bdg console --filter error --json
```

### Count Console Messages by Type

```bash
bdg peek --console --json | jq '.data.console | group_by(.type) | map({type: .[0].type, count: length})'
```

## Headless Automation

### CI/CD Pattern

```bash
#!/bin/bash
set -e

bdg https://example.com --headless

# Run tests
bdg dom query ".error" --json | jq -e '.count == 0' || exit 1

# Take evidence screenshot
bdg dom screenshot evidence.png

# Export network log
bdg network har ci-run.har

bdg stop
```

### Batch Processing

```bash
urls=("https://example1.com" "https://example2.com" "https://example3.com")

for url in "${urls[@]}"; do
  bdg "$url" --headless
  bdg dom screenshot "$(echo $url | sed 's/[^a-zA-Z0-9]/_/g').png"
  bdg stop
done
```

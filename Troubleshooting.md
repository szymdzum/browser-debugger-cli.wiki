# Troubleshooting

Common errors and how to fix them. Every error includes a suggestion (the second line, or `suggestion` in `--json` output) - start there.

First steps for any problem:

```bash
bdg status --verbose          # Is a session running? Which Chrome, port, profile?
bdg cleanup                   # Remove leftovers of a crashed session
bdg cleanup --force           # Kill a stuck session (bdg's daemon + its Chrome only)
```

The daemon log is in `~/.bdg/daemon.log` (or `$BDG_SESSION_DIR/daemon.log`).

## Session Issues

### "No active session" (exit 83)

```text
Error: No active session
Start a session with: bdg <url>
```

**Cause:** Only `bdg <url>` starts a session. Every other command needs one and never starts it. The session may also have ended on its own.

**Solution:**
```bash
bdg status        # Shows why the last session ended, e.g.
                  # "The last session ended at 7:37:41 PM: the --timeout was reached"
bdg example.com   # Start a new one
```

If a command is interrupted because the session ends while it runs (Chrome crashed, page closed, `--timeout`), it also exits 83 and says so.

### "Session already running" (exit 84)

```text
Error: Session already running

  PID:      77057
  Target:   http://localhost:8940/
  Duration: 32s
```

**Solution:** Keep using it (`bdg status`), or replace it:
```bash
bdg stop && bdg <url>
```

To run sessions side by side, give each its own directory and port: `BDG_SESSION_DIR=/tmp/bdg-b bdg <url> --port 9333`.

### "The session is still starting" (exit 85)

A command ran while `bdg <url>` was still loading the page. Wait for the start to finish and re-run.

### Session hangs or does not respond (exit 102)

```text
Error: The session did not respond within 10s
Retry in a moment; if it stays unresponsive, end it with: bdg cleanup --force (stops the daemon and its Chrome)
```

**Solution:**
```bash
bdg cleanup --force
bdg <url>
```

### Orphaned Chrome after a crash

```text
No active session found
Chrome of an earlier session is still running (PID 12345)
```

**Solution:** `bdg cleanup` closes it. bdg only closes Chrome processes it launched itself (recognized by a session marker on their command line); your own Chrome windows are never touched. The next `bdg <url>` also cleans up leftovers before starting.

## Chrome Issues

### "Port 9222 is already in use" (exit 100)

```text
Error: Port 9222 is already in use.

Another program (or a Chrome left from a previous session) is listening on it.
```

**Solution:**
```bash
bdg <url> --port 9223          # Use another port
bdg cleanup --force            # If a bdg session is stuck on it
lsof -i :9222                  # See what is using it
```

### "Chrome failed to launch" (exit 100)

**Causes and solutions:**

1. **Chrome not installed:**
   ```bash
   brew install --cask google-chrome         # macOS
   sudo apt install google-chrome-stable     # Debian/Ubuntu
   ```

2. **Invalid `--chrome-flags`:** Chrome's own message is shown. Fix or remove the flag. `--remote-debugging-port` is managed by bdg and refused (81).

3. **Profile already open in another Chrome:** use a different `--user-data-dir`.

4. **Docker / root on Linux:** the sandbox cannot work there; bdg adds `--no-sandbox` automatically. Force it with `BDG_NO_SANDBOX=1 bdg <url>`.

### "Could not load ..." (exit 80)

```text
Could not load http://localhost:3000/: net::ERR_CONNECTION_REFUSED
```

The URL cannot be reached at all (server not running, DNS failure, missing file). Start the server or fix the URL. A page answering with an HTTP error (404, 500) still starts the session, with a warning.

### Headless Mode Differences

bdg runs headless unless `DISPLAY`/`WAYLAND_DISPLAY` is set. Use `--no-headless` to see the window, `--headless` to force headless. Headless Chrome sends the regular Chrome user agent.

## DOM Issues

### "No nodes found matching" (exit 83)

```text
Error: No nodes found matching ".nope"
Verify the CSS selector is correct. Elements inside cross-origin iframes and closed shadow roots are not searched
```

**Debugging:**
```bash
bdg dom query "button"                 # Broaden the selector
bdg dom query 'button:has-text("Save")'
bdg dom a11y "Save"                    # Search by accessible name
bdg dom frames                         # Is it inside an iframe?
bdg eval --frame 1 'document.querySelector("#pay-button") !== null'   # Cross-origin iframe
```

Open shadow roots and same-origin iframes are searched automatically.

### "The element at index N is no longer in the page" (exit 87)

```text
Error: The element at index 0 is no longer in the page (it was removed or the page navigated)
Re-run "bdg dom query <selector>" (or "bdg dom form") to get fresh indices
```

**Cause:** Indices point at the exact element found by the last query. After a navigation or re-render it may be gone.

**Solution:**
```bash
bdg dom query "button"
bdg dom click 0
```

### Click or fill seems to do nothing

1. Check the result for warnings: covered or zero-size elements are clicked with DOM events instead of the mouse, and the warning names what covers them
2. List the handlers that would run: `bdg dom listeners "<selector>"`
3. Check `bdg console` for errors thrown by the handler
4. Several matches? The warning reports `matchCount`; pick one with `--index` or `:visible`

### Refused interactions (exit 81)

Disabled or read-only fields, values the browser would reject (invalid color, out-of-range value, too long for `maxlength`), a form with invalid fields or a disabled submit button, and an unknown key in `pressKey` exit 81 with the reason.

### Page busy or frozen (exit 102)

```text
Error: The page was busy for 20s (a script kept it running), so its scripts were terminated
The page is usable again; re-run the command
```

A script on the page (e.g. an endless loop) kept it from answering. bdg terminated it; re-run the command. `bdg eval` scripts are also stopped after 20 s, and a promise that never settles exits 102.

### `dom eval` fails with exit 91

The script threw an exception; the error is shown. Quoting problems are the usual cause - use single quotes outside and double quotes inside:

```bash
bdg eval 'document.querySelector("h1").textContent'
```

### Selector filter rejected (exit 81)

`:has-text()`, `:text-is()` and `:visible` must be at the end of a selector. Instead of `div:has-text("x") > button`, use `div > button:has-text("x")` or CSS `:has()`.

## Network Issues

### No Network Data

**Causes:**
1. The requests happened before you looked: they are kept, check `bdg network list --last 0`
2. Tracking/analytics domains are not recorded by default

**Solution:**
```bash
bdg page reload
bdg network list
bdg <url> --all          # Record tracking domains and all bodies
```

### Missing Response Bodies

Images, fonts, media and stylesheets get a placeholder, as do bodies over 5 MB. `bdg details network <id>` reports why a body was not captured.

```bash
bdg <url> --all --max-body-size 20
```

### HAR export is empty or fails after `bdg stop`

Telemetry is discarded when the session ends. Export first: `bdg network har capture.har && bdg stop`.

## Platform Issues

### Windows

Unix sockets require WSL. Run bdg inside WSL with Chrome installed there.

### Permission errors (exit 82 / 103)

The session directory must be a writable directory with a short enough path for a Unix socket. bdg checks this before starting and names the fix. Override the location with `BDG_SESSION_DIR`.

## Exit Code Reference

| Code | Meaning | Action |
|------|---------|--------|
| 0 | Success | Continue |
| 1 | Generic error | Check stderr |
| 80 | Invalid or unreachable URL | Fix URL / start the server |
| 81 | Invalid arguments | Check syntax (`--help`) |
| 82 | Permission denied | Fix permissions |
| 83 | Not found (session, element, id) | Start a session / fix the selector |
| 84 | Session already running | Use it or `bdg stop` |
| 85 | Busy (starting or stopping) | Wait and retry |
| 86 | Daemon already running | `bdg status`, `bdg stop` |
| 87 | Stale index | Re-run `bdg dom query` |
| 88 | No forms found | Check the page |
| 89 | Form in iframe | Follow the message |
| 90 | Conflicts with session state | Follow the message |
| 91 | Script threw | Fix the JavaScript |
| 100 | Chrome launch failed | Check Chrome, port, flags |
| 101 | CDP connection failed | `bdg status`; restart |
| 102 | Timeout / not responding | Re-run; `bdg cleanup --force` if stuck |
| 103 | Session file error | Check the session directory |
| 104 | Unhandled exception | Report a bug |
| 105 | Signal handler error | Restart session |
| 106 | Session start failed | Check Chrome |
| 110 | Software error | Check `daemon.log`, report |
| 130 | Interrupted (Ctrl-C) | - |
| 143 | Terminated (SIGTERM) | - |

## Additional Issues

### Self-Signed Certificates

```bash
bdg https://localhost:5173 --chrome-flags="--ignore-certificate-errors"
```

### CORS During Local Development

CORS is enforced by the browser. Serve files over HTTP instead of `file://`, or (for local testing only) disable it:

```bash
bdg https://localhost:5173 --chrome-flags="--disable-web-security"
```

### Long Sessions

Captured telemetry grows with activity. Export what you need and restart:

```bash
bdg network har capture.har
bdg stop && bdg <url>
```

## Getting Help

1. `bdg --help`, `bdg <command> --help`, `bdg --help --json`
2. `bdg status --verbose` for diagnostics
3. Search existing [issues](https://github.com/szymdzum/browser-debugger-cli/issues)
4. Open a new issue with:
   - bdg version (`bdg --version`)
   - Node.js version (`node --version`, 22.12+ required)
   - OS and version
   - Full error output
   - Steps to reproduce

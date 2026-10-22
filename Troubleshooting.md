# Troubleshooting

Common errors and how to fix them. Every error includes a suggestion (the second line, or `suggestion` in `--json` output) - start there.

First steps for any problem:

```bash
bdg status --verbose          # Is a session running? Which Chrome, port, profile?
bdg sessions                  # All sessions, incl. crashed, stale or ended ones
bdg cleanup                   # Remove leftovers of a crashed session
bdg cleanup --force           # Kill a stuck session (bdg's daemon + its Chrome only)
```

The daemon log is in `~/.bdg/daemon.log` (or `$BDG_SESSION_DIR/daemon.log`; named sessions: `sessions/<name>/daemon.log`). For a named session, add `--session <name>` to these commands; its hints already include it.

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

To run sessions side by side, name them: `bdg <url> --session b` (own Chrome, port and files). `bdg sessions` lists them.

### Named session crashed or left files

`bdg sessions` marks it `crashed` (its Chrome still runs) or `stale` (files left) and prints the cleanup command, e.g. `bdg cleanup --session p3`. Add `--purge` to delete its directory.

### Invalid session name (exit 81)

Session names are 1-40 letters, digits, `-` or `_`, start with a letter or digit, and are lower-cased (`ALPHA` is `alpha`).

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
   Or use another Chromium-based browser you already have, e.g. Edge: `CHROME_PATH=/usr/bin/microsoft-edge bdg <url>` (see [Getting Started](Getting-Started#browsers)).

2. **Invalid `CHROME_PATH`:** the path does not exist, is a directory (on macOS point to the binary inside the `.app`, e.g. `/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge`) or is not executable. bdg says which and launches nothing.

3. **Invalid `--chrome-flags`:** Chrome's own message is shown. Fix or remove the flag. `--remote-debugging-port` is managed by bdg and refused (81).

4. **Profile already open in another Chrome:** use a different `--user-data-dir`.

5. **Docker / root on Linux:** the sandbox cannot work there; bdg adds `--no-sandbox` automatically. Force it with `BDG_NO_SANDBOX=1 bdg <url>`.

### Firefox or Safari

Not supported: bdg drives the browser through the Chrome DevTools Protocol, which Firefox and Safari do not implement. Use Chrome, Chromium or Edge.

### "Could not load ..." (exit 80)

```text
Could not load http://localhost:3000/: net::ERR_CONNECTION_REFUSED
```

The URL cannot be reached at all (server not running, DNS failure, missing file). Start the server or fix the URL. A page answering with an HTTP error (404, 500) still starts the session, with a warning.

### Headless Mode Differences

On macOS Chrome gets a window unless the shell came in over SSH or `CI` is set (`CI=false`/`0` don't count); on Linux when `DISPLAY`/`WAYLAND_DISPLAY` is set. Everywhere else it runs headless. Use `--no-headless` to see the window, `--headless` to force headless (agents running unattended on a Mac should). Headless Chrome sends the regular Chrome user agent.

## DOM Issues

### "No nodes found matching" (exit 83)

```text
Error: No nodes found matching ".nope"
Verify the CSS selector is correct. Elements inside cross-origin iframes and closed shadow roots are not searched
```

For a single id or class, the error suggests similar ones on the page (`Did you mean #remove-sauce-labs-backpack? (similar id on the page)`). On a page still loading it says so and suggests `bdg dom wait`.

**Debugging:**
```bash
bdg dom wait ".nope" --visible         # It may appear later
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

1. Read the result: `Page:` and `New text:` show what changed. `⚠ Element Clicked (nothing observed within about half a second: …)` means bdg saw no DOM change, request, navigation or control change; a later result is not watched
2. Covered or zero-size elements are clicked with DOM events instead of the mouse, with a warning; `bdg dom layout "<selector>"` shows what covers it or whether it is off-screen
3. After `fill`, a `valueMismatch` warning (`The field's value is "" after filling (expected "…")`, maybe `the value appeared in input#… instead`) means the page rejected or moved the value
4. The result may come later (timer, animation): `bdg dom wait "<selector>" --visible`
5. List the handlers that would run: `bdg dom listeners "<selector>"`
6. Check `bdg console` for errors thrown by the handler
7. Several matches? The warning reports `matchCount`; pick one with `--index` or `:visible`

### Refused interactions (exit 81)

Disabled or read-only fields, values the browser would reject (invalid color, out-of-range value, too long for `maxlength`), a form with invalid fields or a disabled submit button, and an unknown key in `press-key` exit 81 with the reason.

### Page busy or frozen (exit 102)

```text
Error: The page was busy for 20s (a script kept it running), so its scripts were terminated
The page is usable again; re-run the command
```

A script on the page (e.g. an endless loop) kept it from answering. bdg terminated it; re-run the command. `bdg eval` scripts are also stopped after 20 s, and a promise that never settles exits 102.

### The page crashed (exit 107)

```text
⚠ The page crashed at 18:42:10 (renderer gone); bdg page reload brings it back
```

The page's renderer is gone (out of memory, a Chrome bug, a killed process), but the session is still up. `status`, `peek`, `console` and `network list` show the warning; commands that need the page exit 107 at once. Run `bdg page reload` (or `bdg page navigate <url>`).

### Action fails on a page that replaced built-ins (exit 90)

Anti-bot scripts and old libraries (MooTools) replace built-ins like `getBoundingClientRect` or `dispatchEvent`. When that breaks an action's script, the error names the replaced built-ins and what was thrown. Try `bdg eval` to act on the element directly. Read commands (`dom query`, `get`, `layout`, `inspect`, ...) are not affected.

### `eval` fails with exit 91

The script threw an exception; the error is shown. Quoting problems are the usual cause - use single quotes outside and double quotes inside:

```bash
bdg eval 'document.querySelector("h1").textContent'
```

### Selector filter rejected (exit 81)

A filtered element may be followed only by a descendant (space) or child (`>`) combinator: `li:has-text("x") .toggle` works, `li:has-text("x") + li` exits 81. Filters inside `:not()` / `:is()` and an empty `:has-text()` are rejected too.

### `dom wait` timed out (exit 102)

```text
Error: Timed out after 10s waiting for div#finish to be visible (last seen: 2 matches, none visible)
The matches are hidden; see why with bdg dom layout 'div#finish'
```

Follow the suggestion, or allow more time with `--timeout <ms>`.

### "The page is still loading" warning

`bdg <url>` and `page navigate`/`reload`/`back`/`forward` return after their wait even when the document is not complete, with a warning naming the requests it waits on (`data.loading` in JSON). Exit code is 0. Run `bdg dom wait --load` or wait for the element you need.

## Network Issues

### No Network Data

**Causes:**
1. The requests happened before you looked: they are kept, check `bdg network list --last 0`
2. Tracking/analytics domains are not recorded by default

**Solution:**
```bash
bdg page reload
bdg network list
bdg <url> --capture-all  # Record tracking domains and all bodies
```

### Missing Response Bodies

Images, fonts, media and stylesheets get a placeholder, as do bodies over 5 MB. `bdg network details <id>` reports why a body was not captured (`bodyNotCaptured`, `requestBodyNotCaptured` for a request body): skipped by default, too large, evicted at the 100 MB budget that request and response bodies share, or `Chrome no longer had the body (its network buffer evicted it, or the request was cancelled)`. A HAR has the reason as `content.comment` / `postData.comment`.

```bash
bdg <url> --capture-all --max-body-size 20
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
| 82 | Permission denied (or "Allow remote debugging?" declined) | Fix permissions / accept the prompt |
| 83 | Not found (session, element, id) | Start a session / fix the selector |
| 84 | Session already running | Use it or `bdg stop` |
| 85 | Busy (starting or stopping) | Wait and retry |
| 86 | Daemon already running | `bdg status`, `bdg stop` |
| 87 | Stale index | Re-run `bdg dom query` |
| 88 | No forms found | Check the page |
| 89 | Form in iframe | Follow the message |
| 90 | Conflicts with session state, or the page replaced a built-in an action uses | Follow the message |
| 91 | Script threw (also page code during an action) | Fix the JavaScript |
| 100 | Chrome launch failed | Check Chrome, port, flags |
| 101 | CDP connection failed | `bdg status`; restart |
| 102 | Timeout / not responding (or remote-debugging prompt unanswered) | Re-run; `bdg cleanup --force` if stuck |
| 103 | Session file error | Check the session directory |
| 104 | Unhandled exception | Report a bug |
| 105 | Signal handler error | Restart session |
| 106 | Session start failed | Check Chrome |
| 107 | Page crashed | `bdg page reload` |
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

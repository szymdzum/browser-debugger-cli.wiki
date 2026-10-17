# Architecture

Understanding how bdg works under the hood.

## Overview

bdg has two processes. The **daemon is the session**: it owns Chrome, the CDP connection and the collected telemetry, and it exits when the session ends.

```text
CLI Command → Unix Socket → Daemon (= the session: Chrome + CDP connection)
```

```
┌─────────────────────────────────────────────────────────┐
│  CLI Process (bdg command)                              │
│  - Parses arguments                                     │
│  - Sends one request over the Unix socket               │
│  - Formats output (human or JSON envelope), exits       │
└─────────────────────────────────────────────────────────┘
                        │
                        │ IPC (Unix domain socket, ~/.bdg/daemon.sock)
                        ▼
┌─────────────────────────────────────────────────────────┐
│  Daemon Process (background, one per session)           │
│  - Launches Chrome (or attaches via --chrome-ws-url)    │
│  - Holds the CDP WebSocket                              │
│  - Collects network and console telemetry               │
│  - Runs DOM, page, network and CDP commands             │
└─────────────────────────────────────────────────────────┘
                        │
                        │ WebSocket (Chrome DevTools Protocol)
                        ▼
┌─────────────────────────────────────────────────────────┐
│  Chrome Browser                                         │
│  - Started with a remote debugging port (default 9222)  │
│  - Page, iframes and workers are attached as targets    │
└─────────────────────────────────────────────────────────┘
```

## Why a Daemon?

- **Fast commands**: each `bdg` command connects to an already-open session over a local socket instead of launching or reconnecting to Chrome
- **Persistent state**: one Chrome connection and one page across commands, plus the element indices from your last query
- **Background collection**: network requests and console messages are recorded while you work, ready for `peek`, `network list`, `console`, `details` and HAR export

## Session Lifecycle

### 1. Start (`bdg <url>`)

`bdg <url>` is the **only** command that starts a session.

1. The CLI checks the session directory and whether a session is already running (`daemon.sock` accepts connections). If so, it exits 84 and reports it
2. It spawns the daemon, which claims `daemon.sock` atomically, so two concurrent starts can never create two sessions
3. The daemon launches Chrome (or attaches to the one given with `--chrome-ws-url`) and connects over CDP
4. It applies `--viewport` / `--color-scheme` (CDP emulation for the whole session), opens the URL and waits until the page is ready: the `load` event, then network (200 ms) and DOM (300 ms) quiet at the same time. A document still loading after the wait is reported as a warning, not a failure
5. The CLI prints a short result (target, notices, next commands) and exits; the daemon keeps running

A named session without `--port` picks the first free port from 9223 that no other running session claims; port claims are shared by all sessions of the user, and bdg checks that the browser on the port is the Chrome it launched.

A URL that cannot be loaded fails with exit 80 and leaves no session behind. Ctrl-C or SIGTERM at any moment of the start cancels it: the CLI waits (up to 3 s) until the daemon and its Chrome are gone, then exits 130 / 143, so the next command sees no session. `bdg stop` during a slow Chrome start ends it at once.

### 2. Running Commands (`bdg dom query "button"`)

1. The CLI connects to `daemon.sock` and sends the request
2. The daemon runs it against the page through CDP
3. The CLI prints the answer and exits

Without a session, every command except `bdg <url>`, `status` and `cleanup` exits 83 ("No active session") and starts nothing. While a session is still starting, other commands exit 85.

If the daemon or the page stops answering, commands give up after about 10 seconds (session) or 20-25 seconds (a page kept busy by a script, whose scripts are then terminated) and exit 102 instead of hanging.

### 3. Background Collection

While the session runs, the daemon records:
- **Network requests**: documents, XHR/Fetch, scripts, WebSockets (with messages), including requests of iframes and workers
- **Console messages**: page logs, browser messages (failed loads, CORS, security), iframes and workers

Tracking and ad domains, binary bodies and bodies over `--max-body-size` are skipped unless `--capture-all` is used.

The data is available through `peek`, `tail`, `network list`, `console`, `details` and `network har`. It lives in the daemon's memory only and is **discarded when the session ends**: export a HAR before `bdg stop`.

### 4. Stop (`bdg stop`)

1. The CLI asks the daemon to stop
2. The daemon closes Chrome gracefully (so a `--user-data-dir` profile keeps recent cookies and storage), falling back to signals if needed
3. The daemon removes its session files and exits

`bdg stop` returns once the daemon has exited (up to 3 s).

The session also ends when `--timeout` is reached, when Chrome crashes or when its page is closed. `bdg status` then reports why (from `last-session.json`), and `bdg sessions` lists it as `ended` until it starts again or `bdg cleanup` runs. A crash of only the page's renderer does not end the session: page commands exit 107 until `bdg page reload`.

## Session Files

All in `~/.bdg/` (override with `BDG_SESSION_DIR`; each directory holds at most one session). Named sessions (`--session <name>`) each have their own directory, `~/.bdg/sessions/<name>/`, with the same files, their own daemon, Chrome and port:

| File | Purpose |
|------|---------|
| `daemon.sock` | Unix socket; the **only** liveness signal: connectable = session running |
| `daemon.pid` | Daemon PID (informational; verified by command line before any signal) |
| `session.meta.json` | Session metadata: Chrome PID, CDP port, target |
| `chrome.pid` | Chrome launched by bdg, kept until Chrome is confirmed dead (crash recovery) |
| `daemon.log` | Daemon output, appended across sessions, rotated above 5 MB |
| `last-session.json` | How the last session ended (crash, page closed, timeout) |
| `query-cache.json` | Element indices from `dom query` / `dom form` / `a11y query` |
| `port.txt` | CDP port reused by the next session while it is free |
| `chrome-profile/` | Chrome user data directory (default profile) |
| `downloads/` | Files a launched Chrome downloaded (0700; kept after `stop` and `cleanup`, deleted by `--purge`) |

## Crash Recovery

If the daemon is killed, its files and possibly its Chrome are left behind:

- `bdg status`, `bdg cleanup` and the next `bdg <url>` remove stale files
- `bdg sessions` lists crashed and stale named sessions with their cleanup command
- A start, and `bdg cleanup`, kill every Chrome launched for the session directory once no daemon of it runs, also ones `chrome.pid` no longer records; a daemon that lost its socket is stopped before a new start
- An orphaned Chrome is closed only if its command line carries the session-directory marker bdg adds at launch, so bdg never kills a Chrome it did not start
- `bdg cleanup --force` also kills a daemon that is still running but stuck, together with its Chrome

## Inter-Process Communication (IPC)

bdg uses a **Unix domain socket** rather than TCP:

- **Fast**: no TCP overhead
- **Private**: protected by filesystem permissions, no network exposure
- **Single instance**: the socket file doubles as the session lock

**Platform support:**
- macOS, Linux: native
- Windows: inside WSL only

Requests and responses are newline-delimited JSON. The CLI turns every response into the public JSON envelope (`{ version, success, data }` or `{ version, success: false, error, exitCode, suggestion? }`) or into human output. Errors keep their semantic exit code from the daemon to the CLI's exit status.

## Chrome DevTools Protocol (CDP)

The daemon holds one WebSocket to the page target. It also attaches to iframes and workers, so their network traffic and console messages are captured and cross-origin iframes can be evaluated in (`bdg eval --frame`).

bdg exposes **all 675 methods in 59 domains** through `bdg cdp`; high-level commands (`dom`, `page`, `network`, `console`) are built on the same connection. A few methods that would break the session (`Page.close`, `Browser.close`) are blocked and point to `bdg stop`.

## Chrome Profile Isolation

By default each session directory uses its own profile in `~/.bdg/chrome-profile/`, separate from your normal browser. Use `--user-data-dir` to choose a profile, e.g. to keep a login across sessions:

```bash
bdg https://app.example.com --user-data-dir ~/.bdg-myapp
```

`bdg <url> --chrome-ws-url 9222` (a DevTools port, or a WebSocket URL) attaches to a Chrome you started yourself instead; it keeps running after `bdg stop`. Profiles bdg manages get its Chrome preferences (password manager and leak check off) before every launch; `--user-data-dir` profiles and attached Chromes are left unchanged.

## Error Handling

Exit codes follow semantic ranges:

- **0**: Success
- **80-99**: User errors (input, state, missing resources)
- **100-119**: Software errors (Chrome, CDP, timeouts, internal)
- **130 / 143**: Interrupted (Ctrl-C) / terminated (SIGTERM)

See [Quick Reference](Quick-Reference#exit-codes) for the full list.

## Performance Characteristics

Measured on a simple page with Node 22 (v0.8.0):

| Operation | Time |
|-----------|------|
| CLI start (any command) | ~48 ms |
| `bdg <url>` | ~1.0 s |
| `bdg page navigate` | ~0.43 s |
| `bdg stop` | ~0.15 s |

Chrome's memory use depends on the page. The daemon's memory grows with captured telemetry.

## Security Considerations

- **Local only**: the IPC socket is a file in your session directory; Chrome's debugging port listens on localhost
- **Separate profile**: no access to your main browser's data unless you point `--user-data-dir` at it
- **Sandbox**: Chrome's sandbox stays on, except where it cannot work (Docker, root on Linux, or `BDG_NO_SANDBOX=1`)
- **Terminal safety**: control characters in page-provided text are escaped in human output

## Related Pages

- **[Getting Started](Getting-Started)** - Basic usage
- **[Commands](Commands)** - Command reference
- **[Quick Reference](Quick-Reference)** - Fast lookup
- **[Troubleshooting](Troubleshooting)** - Common issues

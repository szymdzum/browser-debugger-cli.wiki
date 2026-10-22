# For AI Agents

bdg is designed for autonomous AI agents. This page covers discovery, the JSON envelope, exit codes and recovery.

## Recommended Agent Flow

What worked best for agents new to bdg in the 0.9.0 tests: read the page as structured text, act, and read the action's own result.

```bash
export BDG_SESSION=agent-1                                      # Own named session for every command below
bdg https://shop.example --viewport 1280x800                    # Fixed viewport
bdg dom a11y query 'role=button name=Accept all'                # Consent dialog first (also in a same-site iframe)
bdg dom click 0                                                 # a11y indices work with click/fill/layout/get
bdg dom form                                                    # Dialog forms first; numbered fields
bdg dom fill 0 "user@example.com"                               # Fill by form index; exit 90 if the page doesn't keep the value (checked again after 2 s)
bdg dom click 2                                                 # The (primary) button; result shows Page: and New text:
bdg dom wait ".order-summary" --visible                         # Results shown later: no sleep
bdg dom layout ".checkout"                                      # Visible? Covered? Below the fold?
bdg dom inspect ".checkout"                                     # What it looks like, and CSS that has no effect
bdg dom audit                                                   # Page-wide: contrast, sideways scroll, cut-off text, layers
```

1. **`dom layout` instead of screenshots**: it answers "where is it, can a user see it, what covers it, how far to scroll" as text. Take a screenshot only for truly visual questions. **`dom inspect`** answers "what does it look like and why": styles, contrast, hints at CSS that has no effect, and `--why <property>` for the rule that wins
2. **`dom wait` instead of `sleep`**: `--visible`, `--text`, `--gone`, `--load`; a timeout (102) says what the page showed last
3. **Read the action's effect instead of a follow-up `eval`**: `Page: navigated to …`, `New text: "…"`, the request list, `⚠ … (nothing observed within about half a second …)` (later results are not watched: look with `dom query` or `peek`), the `valueMismatch` error (exit 90, also for a value the page puts back within 2 s) and the `Page shows:` line of `dom fill` (the page formatted the value) tell you whether it worked; `(page still changing)` (JSON `settled: false`, `pending`) means wait with `dom wait`, and `Download:` lines name the file in `<session dir>/downloads/` (see [Action Results](Commands#action-results))
4. **`dom form` indices**: fill and click by the numbers it prints; it lists forms in an open dialog first and says `READY to submit` or what is still empty
5. **a11y queries for consent and modal dialogs**: `bdg dom a11y query 'role=button name=Accept all'`; while one is open, `dom layout` says `page scrolling is locked … likely by dialog …`
6. **One session per agent**: `--session <name>` (or `BDG_SESSION`), list them with `bdg sessions`
7. **Debug the tab the user has open**: `bdg attach` lists the tabs of their Chrome, `bdg attach <tab>` attaches without reloading (needs `chrome://inspect/#remote-debugging`); `bdg stop` only detaches

## Self-Documenting Discovery

**Agents don't need external docs** - bdg describes itself:

```bash
# Everything the CLI can do: commands, options, exit codes (~58 KB)
bdg --help --json

# One command in full: option behaviors, defaults, choices, examples
bdg dom query --help --json

# What CDP domains exist?
bdg cdp --list

# What can Network do?
bdg cdp Network --list

# How do I use this method?
bdg cdp Network.getCookies --describe       # Parameters, return types, example

# Find methods by keyword
bdg cdp --search screenshot                 # All domains
bdg cdp Network --search cookie             # One domain
```

Typos get suggestions: `bdg cdp Netwrk --list` suggests `Network`, `bdg statsu` suggests `bdg status`, `bdg query x` suggests `bdg dom query`.

The CDP schema is bundled, but it is not a whitelist: a `Domain.method` it lacks is sent to Chrome as typed, with a top-level `warning` in the envelope. A near-miss of a bundled name exits 81 with `Did you mean:` (`--send-anyway` sends it as typed). `--describe` follows protocol redirects and shows enum values.

### Discovery → Learn → Execute

```bash
bdg cdp --search storage                    # 1. Discover
bdg cdp Storage.getCookies --describe       # 2. Learn
bdg cdp Storage.getCookies                  # 3. Execute
```

### Machine-Readable Help

`bdg --help --json` is compact (~58 KB, about 14k tokens): a command tree with each command's name, first description line, arguments and flags, plus all exit codes, task mappings (task → command, with the CDP alternative), decision trees and the current runtime state (whether a session is active). `bdg <command> --help --json` describes one command in full (option behaviors, defaults, choices, help text with examples). `bdg --help --json --full` prints the whole full tree (~120 KB). Help JSON is not indented.

```bash
bdg --help --json | jq -r '.exitCodes[] | "\(.code) \(.name)"'
bdg --help --json | jq '.runtimeState'
```

## JSON Envelope

Every command that accepts `--json` (`-j`) prints exactly **one** envelope to stdout. Logs and hints go to stderr, so stdout is always valid JSON.

**Success:**
```json
{ "version": "0.9.0", "success": true, "data": { "count": 2, "nodes": [] } }
```

**Error:**
```json
{
  "version": "0.9.0",
  "success": false,
  "error": "The element at index 0 is no longer in the page (it was removed or the page navigated)",
  "suggestion": "Re-run \"bdg dom query <selector>\" (or \"bdg dom form\") to get fresh indices",
  "exitCode": 87
}
```

- `exitCode` always equals the process exit code
- Usage errors (unknown option, missing argument) are envelopes too, with exit 81
- Follow modes (`console -f --json`, `network list -f --json`, `peek -f --json`) print one compact envelope per line (NDJSON), and one error line per failed refresh. They stop with exit 83 when the session ends, 130 on Ctrl-C, 143 on SIGTERM
- Piped `--json` output is one line per envelope (a terminal gets it indented)
- Long values (`dom get --raw`, `bdg eval`, console text) are cut at 20,000 chars (console: 10,000 in JSON) with `truncatedFrom`; `dom eval --json` lists 100 array elements (`count`/`omitted`) and turns a larger result into a JSON-text prefix (a string `result` with `truncatedFrom`); `--full` returns them whole
- `--json` may come before or after the subcommand (`bdg --json peek` = `bdg peek --json`)

Common paths: `.data.nodes` (`dom query`, `a11y tree`), `.data.requests` (`network list`), `.data.network` / `.data.console` (`peek`), `.data.result` (`bdg eval`, `cdp`).

## Exit Codes

| Code | Name | Meaning |
|------|------|---------|
| 0 | SUCCESS | Operation completed |
| 1 | GENERIC_FAILURE | Unspecified failure |
| **80-99** | **User errors** | **Fix the input or state; retrying unchanged won't help** |
| 80 | INVALID_URL | Invalid or unreachable URL; a load or an action's navigation that ends on Chrome's error page |
| 81 | INVALID_ARGUMENTS | Bad arguments, options or values |
| 82 | PERMISSION_DENIED | Insufficient permissions, or the "Allow remote debugging?" prompt was declined (`bdg attach`, `--chrome-ws-url`) |
| 83 | RESOURCE_NOT_FOUND | No session, no matching element, unknown id |
| 84 | RESOURCE_ALREADY_EXISTS | A session is already running |
| 85 | RESOURCE_BUSY | Session still starting or shutting down; `bdg eval` on a page paused in the debugger |
| 86 | DAEMON_ALREADY_RUNNING | Daemon already running |
| 87 | STALE_CACHE | Index points at an element that is gone: re-run the query |
| 88 | NO_FORMS_FOUND | No forms on the page |
| 89 | FORM_IN_IFRAME | Form is inside an iframe |
| 90 | RESOURCE_CONFLICT | Conflicts with the current state (e.g. start cancelled by `bdg stop`, the page replaced a built-in an action's script uses, or `dom fill` whose value the page did not keep) |
| 91 | SCRIPT_ERROR | The script given to `bdg eval` threw, or the page's own code threw during an action |
| **100-119** | **Software errors** | **External or internal failure; may retry** |
| 100 | CHROME_LAUNCH_FAILURE | Chrome failed to launch (also: port in use) |
| 101 | CDP_CONNECTION_FAILURE | Could not connect to Chrome |
| 102 | CDP_TIMEOUT | Timed out, or the page/session did not respond (also an unanswered "Allow remote debugging?" prompt) |
| 103 | SESSION_FILE_ERROR | Session file or directory problem |
| 104 | UNHANDLED_EXCEPTION | Internal bug |
| 105 | SIGNAL_HANDLER_ERROR | Signal handling failed |
| 106 | SESSION_START_FAILURE | Session failed to start |
| 107 | PAGE_CRASHED | The page's renderer crashed: `bdg page reload` brings it back |
| 110 | SOFTWARE_ERROR | Generic software error |
| **130** | INTERRUPTED | Ctrl-C (a start in progress is cancelled and no session is left; a screenshot's emulation is restored; also ends follow modes) |
| **143** | TERMINATED | SIGTERM (same as Ctrl-C) |

### Agent Decision Logic

```bash
bdg dom click 'button:has-text("Save")' --json > out.json
case $? in
  0)       ;;                                   # Success
  83)      jq -r .suggestion out.json ;;        # No session or no match: read the suggestion
  87)      bdg dom query "button" ;;            # Stale index: re-query
  8[0-9]|9[0-9]) jq -r .error out.json ;;       # Other user error: fix input, don't retry blindly
  102)     sleep 1 ;;                           # Page was busy/frozen: it is usable again, retry
  107)     bdg page reload ;;                   # Page crashed: reload, then retry
  10[0-9]|11[0-9]) ;;                           # Other software error: retry with backoff or report
  130|143) exit ;;                              # Interrupted
esac
```

## Recovery Hints

Errors carry a `suggestion` (JSON) or a second line (human output) with the next step. Examples from real runs:

| Situation | Exit | Suggestion |
|-----------|------|------------|
| Command without a session | 83 | `Start a session with: bdg <url>` |
| Selector matches nothing | 83 | `Verify the CSS selector is correct. Elements inside cross-origin iframes and closed shadow roots are not searched` |
| Stale index | 87 | `Re-run "bdg dom query <selector>" (or "bdg dom form") to get fresh indices` |
| Session already running | 84 | `Use the running session (bdg status), or stop it first: bdg stop && bdg <url>` |
| Page busy with a script | 102 | `The page is usable again; re-run the command` |
| `dom wait` timed out on hidden matches | 102 | `The matches are hidden; see why with bdg dom layout 'div#finish'` |
| Element not found while the page loads | 83 | Suggests `bdg dom wait` |
| Page crashed (renderer gone) | 107 | `Load it again with: bdg page reload (or start a new session: bdg <url>)` |
| Action script broken by the page's replaced built-ins | 90 | Names the replaced built-ins; try `bdg eval` |

Successful human output often ends with **Next steps** (e.g. `bdg dom get 0 --raw` after a query). These are meant to be copy-pasted.

### Quiet Mode

`-q` / `--quiet` hides tips, "Next steps" and "Suggestions" blocks in every command's human output, keeping just the result (warnings such as an HTTP error status are kept). Use it, or `--json`, to save tokens.

## Token Efficiency

```bash
bdg dom get "h1"                    # [Heading L1] "Login"
bdg dom get "h1" --raw              # <h1>Login</h1>
bdg dom query "button" -q           # [0] <button type="submit"> Sign in ...
bdg dom a11y tree                   # Indented structure, first 50 nodes
bdg dom layout "#save"              # Position and visibility as one line, no image
bdg page info                       # URL and title only
bdg dom screenshot page.png         # Resized to ~1,600 tokens for vision models
```

- Semantic output (`[Role] "Name" (properties)`) instead of HTML
- Previews show the rendered text only; `dom query` and `dom a11y query` list the first 50 matches (`--json`: 100, with `count` and `omitted`; `--limit <n>` for more, 0 = all); `dom query` indexes the first 1000
- `bdg --help --json` is about 14k tokens; ask for one command with `bdg <command> --help --json`
- The session start prints 4-7 lines; `dom query` ends with one `Next:` line
- Tracking/ad requests and binary bodies are skipped unless `--all`

## Best Practices

1. **Discover first**: `bdg --help --json`, `bdg cdp --search <keyword>`, `bdg cdp <Method> --describe`
2. **Prefer high-level commands** over raw CDP (`dom click` over `Input.dispatchMouseEvent`, `page navigate` over `Page.navigate`): they wait, retry hit-testing and explain failures
3. **Select by what users see**: `'button:has-text("Save")'`, `'li:has-text("Write report") .toggle'`, `:visible`, or `bdg dom a11y query 'role=button name=Save'`
4. **Query once, act by index**: `bdg dom query "input"` then `bdg dom fill 0 "value"`; the output names which list the index came from; on exit 87 re-query
5. **Wait for results, don't sleep**: `bdg dom wait "#result" --visible`
6. **Check status before starting**: `bdg status --json | jq .data.active` (add `--session <name>` for a named session)
7. **Export before stopping**: `bdg network har capture.har && bdg stop` (sanitized by default, response bodies and WebSocket messages included; `--include-sensitive` keeps credentials)
8. **Compose with Unix tools**: `bdg network list --preset errors --json | jq '.data.requests[].url'`

## Claude Skill

A Claude skill for bdg is available in the repository under `.claude/skills/bdg/` (workflows and troubleshooting).

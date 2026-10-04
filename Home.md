# Browser Debugger CLI

Chrome DevTools Protocol in your terminal. **Designed for AI agents** and developers who want direct browser control without framework overhead.

> Current release: **v0.8.0**. See the [changelog](https://github.com/szymdzum/browser-debugger-cli/blob/main/CHANGELOG.md) for breaking changes (one JSON envelope, Node.js 22.12+, `peek --dom` removed).

## Quick Navigation

| Page | Description |
|------|-------------|
| **[Getting Started](Getting-Started)** | Install, first session, basic commands |
| **[Commands](Commands)** | Complete command reference |
| **[For AI Agents](For-AI-Agents)** | Discovery, JSON envelope, exit codes, recovery hints |
| **[Recipes](Recipes)** | Common workflows and automation patterns |
| **[Quick Reference](Quick-Reference)** | Fast lookup: commands, filters, exit codes, quick fixes |
| **[Architecture](Architecture)** | How bdg works: daemon, IPC, session lifecycle |
| **[Troubleshooting](Troubleshooting)** | Common errors and how to fix them |

## Why bdg?

| | bdg | Puppeteer/Playwright | Chrome DevTools MCP |
|---|-----|---------------------|---------------------|
| **CDP coverage** | All 675 methods (59 domains) | Via CDPSession API | Curated tool set |
| **Self-documenting** | `--list`, `--search`, `--describe`, `--help --json` | External docs | Fixed descriptions |
| **Discovery** | Search methods by keyword | Know what you need | Browse tool list |
| **Interface** | CLI, immediate | Write code first | MCP server + client |
| **Token efficient** | Semantic a11y output, short previews | Raw HTML | Verbose responses |
| **Unix philosophy** | Pipes, jq, composable | Programmatic only | Protocol-based |

## 5-Minute Quick Start

```bash
# Install (Node.js 22.12+)
npm install -g browser-debugger-cli

# Start session
bdg example.com

# High-level helpers
bdg dom query "a"                          # Find elements, indexed [0], [1], ...
bdg dom click 'a:has-text("More")'         # Click by visible text
bdg page navigate example.com/about        # Move the page and wait for load
bdg eval "document.title"                  # Run JavaScript in the page
bdg network list --preset errors           # Failed requests
bdg console                                # Errors and warnings

# Raw CDP: discover and run any method
bdg cdp --search cookie
bdg cdp Network.getCookies

# Stop
bdg stop
```

## Key Features

- **Full CDP Access**: All 675 protocol methods (59 domains), not a subset
- **Self-Documenting**: Discover capabilities via `--list`, `--search`, `--describe` and `bdg --help --json`
- **Page Interaction**: navigate, click, hover, fill (selects, file uploads), keys, scroll, submit, forms
- **Smart Selectors**: `:has-text()`, `:text-is()`, `:visible`; open shadow roots and same-origin iframes are searched automatically
- **Debugging**: event listeners per element, iframe evaluation (cross-origin too), console and network streaming, HAR export
- **Agent-Friendly**: One JSON envelope for every `--json` output, semantic exit codes, recovery suggestions
- **Unix Native**: Pipes, jq, shell composition

## Platform Support

- macOS and Linux (native)
- Windows via WSL
- Docker (see `docs/DOCKER.md` in the repository)
- PowerShell/Git Bash (not yet supported)

## Links

- [GitHub Repository](https://github.com/szymdzum/browser-debugger-cli)
- [CLI Reference (repository)](https://github.com/szymdzum/browser-debugger-cli/blob/main/docs/CLI_REFERENCE.md)
- [npm Package](https://www.npmjs.com/package/browser-debugger-cli)
- [Issues](https://github.com/szymdzum/browser-debugger-cli/issues)
- [Discussions](https://github.com/szymdzum/browser-debugger-cli/discussions)

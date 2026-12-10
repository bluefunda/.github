# BlueFunda

We build developer tools and AI agents for the SAP ecosystem.

---

## ABAPer

**ABAPer** is a platform for modern ABAP development — write, test, deploy, and manage ABAP code with AI assistance, from the browser, your editor, or the command line.

```
abaper (CLI · TUI · LSP · Go SDK) ───────────────────────────────┐
                                                                 │
abaper-mcp    (Claude Code, Cursor) ──────────┐                  ├── ADT ──► SAP system
abaper-editor (Web IDE) ──┐                   ├──► abaper serve ─┘
abaper-vscode (VS Code) ──┴──► ABAPer gateway ┘    (REST backend)

AI agents in every client run on the BlueFunda AI platform.
```

The `abaper` CLI and the `abaper serve` backend are built from the [bluefunda-ai](https://github.com/bluefunda/bluefunda-ai) monorepo. The CLI talks to SAP over ADT directly; the Web IDE, VS Code extension and MCP server go through the `abaper serve` REST backend.

### Clients

| Repository | What it is | Install |
|------------|-----------|---------|
| [abaper-editor](https://github.com/bluefunda/abaper-editor) | Browser-based ABAP IDE — Monaco editor, no install | [abaper.bluefunda.com](https://abaper.bluefunda.com) |
| [abaper-vscode](https://github.com/bluefunda/abaper-vscode) | AI-powered ABAP assistant for VS Code | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=bluefunda.abaper) |
| [abaper](https://github.com/bluefunda/bluefunda-ai/tree/main/abaper) | CLI, TUI, language server, and Go SDK — terminal workflows, scripting, CI/CD. Built from the [bluefunda-ai](https://github.com/bluefunda/bluefunda-ai) monorepo alongside `bai` | `brew install --cask abaper` or `curl -fsSL bluefunda.com/abaper/install.sh \| sh` |
| [abaper-mcp](https://github.com/bluefunda/abaper-mcp) | MCP server — connect Claude Code, Claude Desktop, Cursor or Windsurf to your SAP system | `curl -fsSL https://raw.githubusercontent.com/bluefunda/abaper-mcp/main/install-claude-code.sh \| sh` |

### Which client should I use?

| I want to… | Use |
|-----------|-----|
| Try ABAPer with zero setup | **Web IDE** — open [abaper.bluefunda.com](https://abaper.bluefunda.com) |
| Work inside VS Code | **abaper-vscode** extension |
| Use the terminal, write shell scripts, or run in CI/CD | **abaper CLI** |
| Build SAP tooling in Go | **abaper SDK** (`github.com/bluefunda/bluefunda-ai/abaper/lib`) |
| Use Claude Code, Cursor or another AI assistant with my SAP system | **abaper-mcp** |

### Feature comparison

| Feature | Web IDE | VS Code | CLI / TUI |
|---------|:-------:|:-------:|:---------:|
| AI pair-programmer chat | ✓ | ✓ | ✓ |
| Generate & deploy ABAP | ✓ | ✓ | ✓ |
| Syntax check / LSP | ✓ | ✓ | ✓ (`abaper lsp`) |
| Run unit tests | ✓ | ✓ | ✓ |
| SAP system management | ✓ | ✓ | ✓ |
| No browser required | — | — | ✓ |
| CI/CD automation | — | — | ✓ |
| Embed in Go programs | — | — | ✓ |

### Getting started

```bash
# Web IDE
open https://abaper.bluefunda.com

# VS Code
code --install-extension bluefunda.abaper

# CLI (macOS)
brew tap bluefunda/tap && brew install --cask abaper
# CLI (Linux/macOS)
curl -fsSL bluefunda.com/abaper/install.sh | sh
abaper login
abaper system add --host https://my-sap:44300 -u USER -p PASS
abaper   # opens interactive TUI

# Claude Code (installs abaper + abaper-mcp and registers the MCP server)
curl -fsSL https://raw.githubusercontent.com/bluefunda/abaper-mcp/main/install-claude-code.sh | sh
```

---

## BlueFunda AI

**BlueFunda AI** brings intelligent automation to SAP — context-aware agents that automate provisioning, generate OData services from plain-text prompts, answer data questions in natural language, and orchestrate S/4HANA across clouds. BlueFunda AI also powers the AI features in ABAPer.

### Getting started

- **Try it** — [bluefunda.com/login](https://bluefunda.com/login)
- **CLI** — `brew install bluefunda/tap/bai` or `curl -fsSL bluefunda.com/ai/install.sh | sh`
- **Learn more** — [bluefunda.com/bluefunda-ai](https://bluefunda.com/bluefunda-ai/)

| Repository | Description |
|------------|-------------|
| [bluefunda-ai](https://github.com/bluefunda/bluefunda-ai) | CLIs for BlueFunda AI — TUI, chat, agentic coding, MCP (`bai` binary, with ABAP commands under `bai abap` and BlueRequests under `bai requests`), the ABAPer CLI (`abaper`) and the BlueRequests CLI (`breq`) |
| [llmrouter](https://github.com/bluefunda/llmrouter) | LLM router for model selection and request routing |
| [odata-mcp](https://github.com/bluefunda/odata-mcp) | MCP server for any OData v2/v4 service — ask questions in natural language, get live data from SAP and other OData sources |

---

## BlueRequests

**BlueRequests** is an event-driven change and release management platform for SAP — manage transport requests, change orders, approvals, and release workflows from the CLI or a TUI dashboard.

### Getting started

- **CLI** — `brew tap bluefunda/tap && brew install --cask breq`, or `bai requests` if you already use bai
- **Learn more** — [bluefunda.com](https://bluefunda.com)

| Repository | Description |
|------------|-------------|
| [breq](https://github.com/bluefunda/bluefunda-ai/tree/main/breq) | CLI for BlueRequests change and release management (`breq` binary). Built from the [bluefunda-ai](https://github.com/bluefunda/bluefunda-ai) monorepo alongside `bai` |

---

## Other Projects

| Repository | Description |
|------------|-------------|
| [btp-go](https://github.com/bluefunda/btp-go) | stdlib-only Go libraries for SAP BTP — XSUAA, Connectivity, Destination, service bindings |
| [abap-odata-test](https://github.com/bluefunda/abap-odata-test) | ABAP library for OData endpoint testing and assertions |
| [xpro-oss](https://github.com/bluefunda/xpro-oss) | Config-driven XML ingestion daemon — files in, PostgreSQL / Oracle / SAP HANA out. Pure Go, no CGO |
| [homebrew-tap](https://github.com/bluefunda/homebrew-tap) | Homebrew formulae for BlueFunda CLIs |

# UniClipboard Plugin Template Repository (`unic-plugin-template`)

This is an official bilingual (**Go + Lua**) plugin template repository designed for **newcomers developing their first UniClipboard (`unic`) plugin** and **AI Coding Agents**.

Click **Use this template** in the top right corner of GitHub to create your own plugin repository (recommended name `unic-plugin-<slug>`), run a single-line initialization script, and get a complete directory hierarchy, settings form Schema, automated tests, local integration guide, and cross-platform publishing pipeline.

---

## 1. Choose a Language First: Go or Lua?

| Dimension | Go External Process Plugin (`go/`) | Lua Sandbox Script Plugin (`lua/`) |
|---|---|---|
| **Best For** | Complex logic, network requests, file/image processing, third-party APIs, production-grade plugins | Lightweight text tagging, simple text transformations, rapid prototyping |
| **Supported Capabilities** | `processor`, `action` (text/image/file), `observer`, `enricher`, `sync_backend` | `processor`, `action` (text only), `observer` |
| **Execution Method** | Independent executable + stdin/stdout binary frame RPC | Built-in restricted Lua sandbox VM (no network/file I/O) |
| **Settings UI** | Auto-generates `settings.schema.json` from Go `struct` | Hand-written `settings.schema.json` |
| **Local Debugging** | Real child process E2E (no need to start `unicd`) + isolated `UNIC_HOME` | Place in `$UNIC_HOME/plugins/lua/`, hot-reloads on save |
| **Distribution** | Pre-compiled `.tar.gz` for 6 platforms + `--build` source fallback | Pure source repository, no compilation needed |

> **Unsure which to choose?** If you just want to auto-tag text or perform pure text transformations, choose **Lua** and get running in 5 minutes; if you need network access, image/file reading, third-party library calls, or plan to maintain a marketplace plugin long-term, choose **Go**.

---

## 2. 5-Minute Quick Start

### Method A: Use the Initialization Script (Recommended)

1. Click **Use this template** on GitHub to create a new repository (naming convention: `unic-plugin-<slug>`, e.g., `unic-plugin-jsonfmt`).
2. After cloning locally, run the one-click initialization script to promote your chosen language template to the repository root and automatically replace placeholders:

```sh
# Initialize a Go plugin
./scripts/init.sh \
  --lang go \
  --id yourname.jsonfmt \
  --slug jsonfmt \
  --name "JSON Formatter" \
  --module github.com/yourname/unic-plugin-jsonfmt

# Or initialize a Lua plugin
./scripts/init.sh \
  --lang lua \
  --id yourname.jsonfmt \
  --slug jsonfmt \
  --name "JSON Formatter"
```

3. Verify that the template runs out of the box:

```sh
# Go plugin: Run unit tests + Schema consistency check + real child process RPC end-to-end tests
sh scripts/verify.sh

# Lua plugin: Link to local unic test directory
sh scripts/link-local.sh
```

### Method B: Let an AI Agent Initialize It For You

This repository comes with [`AGENTS.md`](./AGENTS.md) built-in (along with [`CLAUDE.md`](./CLAUDE.md) for Claude Code compatibility). Simply tell your AI Agent:

> "Please read `AGENTS.md`, and use `./scripts/init.sh` to help me initialize a Go (or Lua) plugin with ID `yourname.foo` that does..."

### Method C: Try the Template's Example Plugin Without Cloning

The `go/` and `lua/` directories in this repository are valid plugin packages themselves and can be installed and tested directly within an isolated `UNIC_HOME`:

```sh
export UNIC_HOME=/tmp/unic-template-demo

# Try the Go example (build and install from source)
unic plugin install https://github.com/UniClipboard/unic-plugin-template --path go --build --enable

# Try the Lua example
unic plugin install https://github.com/UniClipboard/unic-plugin-template --path lua --enable
```

---

## 3. Repository Structure and Layering Explanation

```text
unic-plugin-template/
├── README.md                    # This document: Newcomer entry point & quick reference
├── AGENTS.md                    # AI Agent development standards, contract red lines, and verification checklist
├── CLAUDE.md                    # Points to AGENTS.md
├── scripts/
│   └── init.sh                  # One-click initialization script (promotes go/ or lua/ to root)
├── docs/
│   ├── architecture.md          # Plugin mental model: lifecycle, capability boundaries, and extension guide
│   ├── local-integration.md     # Local rapid integration and isolated debugging guide (Go & Lua)
│   ├── release-and-marketplace.md # Cross-platform packaging, GitHub Release, and marketplace publishing guide
│   └── troubleshooting.md       # Newcomer frequent pitfalls and error code quick reference table
├── go/                          # Complete Go plugin template (Processor + Action + Settings Schema)
│   ├── spec.toml                # Plugin manifest (ID/capabilities/i18n/icon/Schema/pre-compiled artifacts)
│   ├── config.go                # Go configuration struct (generates Schema via go generate)
│   ├── settings.schema.json     # Portable settings Schema (desktop and CLI auto-rendered forms)
│   ├── plugin.go                # SDK adapter layer (Spec/Init/Start/Close/Process/Run)
│   ├── plugin_test.go           # Unit tests + Schema/Manifest consistency guard
│   ├── cmd/
│   │   ├── unic-plugin-starter/ # Binary entry point (only calls plugin.Serve)
│   │   └── schema/              # Schema generation tool
│   ├── internal/
│   │   └── logic/               # Pure business logic layer (decoupled from RPC, easily testable)
│   ├── e2e/
│   │   └── process/             # Real child process RPC end-to-end tests (integrated with real engine.Engine)
│   ├── scripts/
│   │   ├── verify.sh            # One-click acceptance script
│   │   └── package.sh           # Deterministic packaging for 6 platforms and output [[artifacts]] TOML
│   └── Makefile                 # Shortcut entry for common commands
└── lua/                         # Complete Lua plugin template (Processor + Action + Settings Schema)
    ├── spec.toml                # Lua plugin manifest
    ├── settings.schema.json     # Portable settings Schema
    ├── main.lua                 # Sandbox secure implementation (Init validation + auto-tagging + text Action)
    └── scripts/
        └── link-local.sh        # One-click link to $UNIC_HOME/plugins/lua/ for hot-reload debugging
```

---

## 4. What Capabilities Does the Example Plugin Include?

Both the `go/` and `lua/` templates come with built-in **equivalent minimal runnable combination examples**, covering the 3 most common capabilities:

1. **Processor (Auto-tagging)**: When clipboard text is captured or received, if it matches keywords in the configuration (default `["TODO", "FIXME"]`), it automatically applies a configurable tag (default `starter:todo`), **never modifying the clipboard body text**.
2. **Action (User-initiated transformation)**: Provides 2 actions in the history context menu and toolbar:
   - `trim`: Removes leading and trailing whitespace
   - `upper`: Converts text to uppercase
   Generates a new history record upon triggering (`origin = action`) without destroying the original entry.
3. **Settings Schema (Auto-generated settings UI)**: Declares four configuration items (`enabled`, `tag`, `keywords`, `notify`) with Chinese and English i18n. Desktop and CLI automatically generate validation and settings interfaces.

---

## 5. Newcomer Required Reading Document Map

- **New to unic plugins?** Read [Plugin Architecture and Mental Model](docs/architecture.md) first (understand `Processor` vs `Action` vs `Observer` vs `Enricher` in 5 minutes).
- **Want to run it in unic on your own computer?** Check the [Local Rapid Integration and Debugging Guide](docs/local-integration.md).
- **Finished writing and want to share with others or publish to the official marketplace?** Check the [Packaging, Publishing, and Marketplace Checklist](docs/release-and-marketplace.md).
- **Encountered handshake failures, timeouts, or configuration errors?** Consult the [Common Errors and Troubleshooting Manual](docs/troubleshooting.md).
- **Dive deeper into template details**: View the [Go Template Instructions](go/README.md) and [Lua Template Instructions](lua/README.md) respectively.

---

## 6. Official Contracts and Reference Plugins

- Main repository documentation and contracts: [UniClipboard/UniClipboard](https://github.com/UniClipboard/UniClipboard) (`docs/contracts/plugin-contract.md`, `docs/contracts/clipboard-action-contract.md`, `docs/contracts/plugin-settings-contract.md`)
- Official plugin marketplace repository: [UniClipboard/unic-plugins](https://github.com/UniClipboard/unic-plugins)
- Production-grade reference plugins:
  - Processor + Schema: [UniClipboard/unic-plugin-security](https://github.com/UniClipboard/unic-plugin-security)
  - Action (supports text/image/file upload): [UniClipboard/unic-plugin-wenshushu](https://github.com/UniClipboard/unic-plugin-wenshushu)
  - Sync Backend (external channels): [UniClipboard/unic-plugin-syncclipboard](https://github.com/UniClipboard/unic-plugin-syncclipboard)

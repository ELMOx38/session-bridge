<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/ELMOx38/session-bridge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/ELMOx38/session-bridge/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/ELMOx38/session-bridge/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="ELMOx38/session-bridge star, fork and clone history" src="https://opensourceads.com/api/widget/ELMOx38/session-bridge/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/ELMOx38/session-bridge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/ELMOx38/session-bridge/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/ELMOx38/session-bridge/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="ELMOx38/session-bridge sponsor" src="https://opensourceads.com/api/widget/ELMOx38/session-bridge/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/ELMOx38/session-bridge/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/ELMOx38/session-bridge/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/ELMOx38/session-bridge/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">session-bridge</h1>

<p align="center">A local adapter that exposes your own ChatGPT/Codex session as Claude Messages and OpenAI-compatible APIs, with a browser admin console.</p>

<p align="center">
  <a href="https://github.com/ELMOx38/session-bridge"><img src="https://img.shields.io/github/stars/ELMOx38/session-bridge?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/ELMOx38/session-bridge"><img src="https://img.shields.io/github/last-commit/ELMOx38/session-bridge" alt="Last commit"></a>
  <a href="https://github.com/ELMOx38/session-bridge/issues"><img src="https://img.shields.io/github/issues/ELMOx38/session-bridge" alt="Open issues"></a>
  <a href="https://github.com/ELMOx38/session-bridge"><img src="https://img.shields.io/github/languages/top/ELMOx38/session-bridge" alt="Top language"></a>
</p>

## Table of contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start](#quick-start)
- [First-time setup](#first-time-setup)
- [Usage](#usage)
- [Configuration](#configuration)
- [Admin console](#admin-console)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [Scope and responsible use](#scope-and-responsible-use)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

`session-bridge` is a TypeScript and [Hono](https://hono.dev) service that runs on your own machine. It presents Claude Messages, OpenAI Chat Completions, OpenAI Responses, Images and Models endpoints to local clients, and connects behind them to a mock backend, a ChatGPT/Codex session you control, or a separately deployed ChatGPT web gateway.

It is designed for personal, local or private use of ChatGPT/Codex accounts that you control or are explicitly authorized to use.

## What it does

- Accepts requests from Claude Code, the Anthropic SDK, the OpenAI SDK and other OpenAI-compatible clients.
- Translates those requests into calls to the configured backend and returns responses in the client's protocol.
- Manages OAuth-based account authorization, session maintenance, model discovery and model aliases from a local `/admin` page.
- Issues Runtime API Keys for ordinary clients, separate from the Admin credentials used to manage accounts.

## Features

| Area | Capability |
| --- | --- |
| Protocols | Claude Messages, OpenAI Chat Completions, OpenAI Responses, Images and Models APIs |
| Backends | `mock`, ChatGPT/Codex `session`, and an optional independently deployed web gateway |
| Admin console | Account authorization, model discovery, alias binding, Runtime key creation, quota cache, diagnostics |
| Access control | Runtime keys for `/v1/*`; Admin key or `API_KEYS` for account management |
| Networking | Listens on `127.0.0.1` by default; `PORT` and `HOST` are configurable |
| Health | `/healthz` endpoint for a basic liveness check |
| Logging | Request timing, stream end states, error categories and safe diagnostics |
| Packaging | Source checkout with pnpm, plus prebuilt release archives |

Logs are designed not to record prompts, tool arguments or results, raw provider payloads, Authorization headers, cookies, tokens or proxy credentials.

## Quick start

### Requirements

- Node.js 22.15.0 or later in the 22.x line, or Node.js 24 and later.
- Corepack. The project pins pnpm 9.15.4. On Node.js 25 and later, install Corepack separately.

### Get the source

```bash
git clone https://github.com/ELMOx38/session-bridge.git
cd session-bridge
```

### Start

On Windows (PowerShell):

```powershell
.\start.bat
```

On Git Bash, Linux or macOS:

```bash
sh ./start.sh
```

Or run the steps manually:

```bash
corepack pnpm setup
corepack pnpm check
corepack pnpm start
```

`start.bat` and `start.sh` default to the `session` backend. Running `corepack pnpm start` directly uses the `mock` backend unless `CHATGPT_BACKEND` is set.

The first build reports `Scope: 5 of 6 workspace projects`. This means five internal workspace packages are being compiled; it does not mean five services are starting. `check` runs the full build, tests and type checks, so it is not required for everyday startup.

Once running, the default addresses are:

```text
http://127.0.0.1:3000          API
http://127.0.0.1:3000/admin    Admin console
```

### Updating an existing checkout

Stop the running process with Ctrl+C, keep `apps/api/data/` (or your custom `DATA_DIR`), your environment variables and your encryption key, then run:

```bash
git pull --ff-only
corepack pnpm install --frozen-lockfile
```

Start again with `start.bat` or `sh ./start.sh`. The launcher decides whether a rebuild is needed.

## First-time setup

1. Open `/admin`.
2. Choose **Add ChatGPT account** and complete the Codex OAuth flow in the current browser.
3. Wait while the service verifies the session, discovers backend models, saves the account and initializes model aliases.
4. Open **API access** and generate a Runtime API Key. Give it a name such as `laptop` or `claude-code`.
5. Copy the key immediately. The raw key is shown only once.
6. Use the Base URL, endpoint and curl example shown on that page to call `/v1/messages`, `/v1/models` or an OpenAI-compatible endpoint.

If the browser blocks the OAuth popup or the local callback cannot connect, use the authorization link kept on the page, or paste the full callback URL back into the Admin page. Manual access token or cookie import exists as an advanced fallback.

## Usage

Point clients at the local service:

| Client | Base URL |
| --- | --- |
| Claude Code / Anthropic SDK | `http://127.0.0.1:3000` |
| OpenAI SDK / OpenAI-compatible clients | `http://127.0.0.1:3000/v1` |
| Health check | `http://127.0.0.1:3000/healthz` |

Use the Runtime API Key as the client credential. Copy the exact request format from the curl example on the **API access** page, which is generated for your instance.

Runtime keys can call `/v1/*`. Admin keys (`API_KEYS`) are required for protected Admin APIs, which reject Runtime keys.

For protocol details, see [docs/protocol-compatibility.md](docs/protocol-compatibility.md). For operator guides, see [docs/USAGE.en.md](docs/USAGE.en.md) and [docs/USAGE.zh-CN.md](docs/USAGE.zh-CN.md).

### Choosing a web gateway backend

The web gateway option targets a separately deployed gateway that drives a normal ChatGPT Chat page. It is not required for the session backend.

Source checkouts include helper scripts:

```bash
corepack pnpm web-gateway:setup
corepack pnpm web-gateway:login
corepack pnpm web-gateway:status
corepack pnpm web-gateway:start
```

`login` opens a separate Chrome profile so you can sign in to Chat manually. Installing the local gateway requires Git, npm and Google Chrome. These helper commands are not included in the portable release archives. The integration notes live in [integrations/gpt-web-gateway/README.md](integrations/gpt-web-gateway/README.md).

In the Admin console, web mode is off by default and must be enabled manually. Choose **Auto** to let the service pick a route, or **Manual web mode** to restrict direct Codex calls and return an error when the web route cannot serve a request.

## Configuration

Settings are read from environment variables. The repository provides [`.env.example`](.env.example) as a template.

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `3000` | HTTP port for the API and Admin console. |
| `HOST` | `127.0.0.1` | Listening address. Keep the loopback default for personal use. |
| `API_KEYS` | unset | Admin API keys. Required before binding to a non-loopback `HOST`. |
| `CHATGPT_BACKEND` | `mock` when run directly | Backend selection; `start.bat` and `start.sh` use `session`. |
| `DATA_DIR` | `apps/api/data` | Location of local state. Keep it when upgrading. |

Example: run a second instance on port 3100.

```bash
PORT=3100 sh ./start.sh
```

```powershell
$env:PORT = "3100"
.\start.bat
```

If you change the port, update the Admin, API and health-check addresses accordingly.

If you set `HOST` to a non-loopback address such as `0.0.0.0`, you must set `API_KEYS` and handle firewalling, reverse proxying or VPN access yourself. The project does not expose the service publicly on your behalf.

## Admin console

The `/admin` page has six areas:

1. **Overview**: account readiness, discovered models, available aliases, Runtime key count, quota cache and recent account activity.
2. **Accounts and authorization**: run Codex OAuth, check account health and models, re-authorize, enable or disable, edit or delete accounts.
3. **Model mapping**: choose text aliases, configure the web gateway and upstream selection, and review the image catalog.
4. **API access**: create, name, copy, list and revoke Runtime API Keys, and view Base URLs and curl examples.
5. **Quota**: read cached provider allowance, refresh one or all accounts, and see fresh, stale, error or unknown states.
6. **Admin access**: a local HttpOnly admin session by default, with an Admin API key fallback in professional mode.

A professional mode adds account diagnostics, context-window details, reasoning and service-tier controls, custom aliases and manual session import.

## Project structure

```text
session-bridge/
├── apps/
│   └── api/                 Hono API server, routes, Admin UI and services
├── packages/
│   ├── chatgpt-backend/     ChatGPT/Codex session, mock and web gateway backends
│   ├── claude-protocol/     Claude Messages types, schemas and SSE helpers
│   ├── protocol-mapper/     Mapping between Claude and OpenAI-style protocols
│   └── shared/              Shared config, IDs and logger
├── config/
│   └── models.json          Model configuration
├── docs/                    Protocol compatibility and usage guides
├── integrations/
│   └── gpt-web-gateway/     Pinned upstream gateway notes and local patch
├── scripts/                 Build, start, packaging and web gateway scripts
├── start.bat                Windows launcher
└── start.sh                 Shell launcher
```

## Development

```bash
corepack pnpm dev      # build once, then watch API sources
corepack pnpm build    # force a full rebuild
corepack pnpm build --if-needed   # build only if artifacts are missing or stale
corepack pnpm check    # build, run tests and type checks
```

Tests live next to their sources as `*.test.ts` files and under `scripts/`. They run through Vitest, configured in `vitest.config.ts`.

## Contributing

Contributions are welcome. A typical workflow:

```bash
git checkout -b my-change
corepack pnpm install --frozen-lockfile
corepack pnpm check
git commit -am "Describe your change"
git push origin my-change
```

Then open a pull request against this repository. Keep changes focused, add or update tests where behavior changes, and avoid logging sensitive values such as prompts, tokens or cookies.

## Scope and responsible use

This project is for local and private use with accounts you control or are authorized to use. It is not a subscription aggregator, a traffic resale service, a multi-tenant shared gateway or a public proxy. Do not expose a personal session publicly or share it with unknown third parties.

## License

This project is licensed under the terms in the [LICENSE](LICENSE) file.

## Provenance and credits

This repository mirrors [mingzitaichangduozaishuhoumian/chat2claude](https://github.com/mingzitaichangduozaishuhoumian/chat2claude), whose README is titled `chatgpt-to-claude`. The project

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/logo.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/logo-light.svg" />
  <img src="./assets/logo.svg" alt="MCP-Bridge Logo" width="80" height="80" />
</picture>

# MCP-Bridge

**Browser-based OpenAPI → MCP converter, 1,019 verified API integration guides, 104 hand-checked native MCP servers, and 28 framework rules.**

[![Website](https://img.shields.io/badge/Website-mcpbridge.org-3b82f6?style=flat)](https://mcpbridge.org/)
[![API Guides](https://img.shields.io/badge/API_Guides-1%2C019-38bdf8?style=flat)](https://mcpbridge.org/directory/)
[![Verified MCP Servers](https://img.shields.io/badge/Verified_MCP_Servers-104-22c55e?style=flat)](https://mcpbridge.org/mcp-server/)
[![mcp-bridge-parser](https://img.shields.io/npm/v/mcp-bridge-parser?label=mcp-bridge-parser&color=3b82f6)](https://www.npmjs.com/package/mcp-bridge-parser)
[![MCP-Bridge MCP connector on Glama](https://glama.ai/mcp/connectors/org.mcpbridge/mcp-bridge/badges/score.svg)](https://glama.ai/mcp/connectors/org.mcpbridge/mcp-bridge)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

[Live Converter](https://mcpbridge.org/convert/) · [API Directory](https://mcpbridge.org/directory/) · [MCP Servers](https://mcpbridge.org/mcp-server/) · [Docs](https://mcpbridge.org/docs/) · [Submit a Server](https://github.com/stormlive-ai/mcp-bridge-docs/issues/new/choose)

</div>

---

## What Is MCP-Bridge?

**[mcpbridge.org](https://mcpbridge.org/)** is an open developer resource for the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) — helping you connect REST APIs and native MCP servers to **Claude Code**, **Google Antigravity**, **Command Code**, **OpenCode**, **OpenAI Codex CLI**, **Claude Desktop**, **Cursor**, **Devin Desktop**, and **VS Code** without guesswork.

Every launch command published on MCP-Bridge is verified against a real, published package (official vendor MCP servers first, cloud-provider servers for AWS/Azure, and the open-source `@ivotoby/openapi-mcp-server` bridge for arbitrary OpenAPI specs).

| Resource | What's Inside | Link |
| :--- | :--- | :--- |
| **OpenAPI → MCP Converter** | Paste any OpenAPI 3.0 / 3.1 JSON or YAML spec to generate an MCP config — runs 100% locally in your browser | [mcpbridge.org/convert](https://mcpbridge.org/convert/) |
| **9-Harness Config Validator** | Validate JSON syntax, catch leaked secrets, and translate configs (including Codex CLI TOML) across 9 active MCP harnesses | [mcpbridge.org/tools/validator](https://mcpbridge.org/tools/validator/) |
| **Security & Token-Bloat Auditor** | Browser-only scanner for leaked keys, unpinned `npx` packages, tool poisoning, and schema token cost | [mcpbridge.org/tools/security-auditor](https://mcpbridge.org/tools/security-auditor/) |
| **Remote MCP Server** | Stateless Streamable HTTP MCP endpoint (`POST https://mcpbridge.org/mcp`) exposing 4 read-only tools | [mcpbridge.org/mcp](https://mcpbridge.org/mcp) |
| **MCP Protocol Tester** | Test JSON-RPC 2.0 and MCP `2026-07-28` `server/discover` payloads, `inputSchema` args, and `Mcp-Method` curl snippets | [mcpbridge.org/tools/mcp-tester](https://mcpbridge.org/tools/mcp-tester/) |
| **Token Cost Calculator** | Estimate MCP tool-schema context tokens and monthly model costs across Claude 5.5, GPT-6.x/Codex, and Gemini 4 | [mcpbridge.org/tools/token-calculator](https://mcpbridge.org/tools/token-calculator/) |
| **API Integration Directory** | 1,019 public API guides with verified launch commands, OS config paths, env vars, and machine-readable `/config/{api}.json` URLs | [mcpbridge.org/directory](https://mcpbridge.org/directory/) |
| **Native MCP Server Index** | 104 hand-verified MCP servers (npm, PyPI, crates.io, Docker/GHCR, Homebrew, Streamable HTTP) with setup caveats and health checks | [mcpbridge.org/mcp-server](https://mcpbridge.org/mcp-server/) |
| **Server Comparison** | Compare native MCP servers side-by-side by transport, auth model, stars, and verification details | [mcpbridge.org/compare-servers](https://mcpbridge.org/compare-servers/) |
| **Framework Rules** | 28 ready-to-use `.cursorrules` templates for React, Next.js, TypeScript, Python, Rust, Go, and more | [mcpbridge.org/rules](https://mcpbridge.org/rules/) |
| **Technical Docs & Blog** | 8 engineering guides and 26 articles covering MCP architecture, authentication, Docker hardening, and ecosystem research | [mcpbridge.org/docs](https://mcpbridge.org/docs/) · [Blog](https://mcpbridge.org/blog/) |

---

## Open Research Datasets

MIT-licensed, reproducible snapshots generated directly from the verified MCP-Bridge catalog and static config auditor:

- **[`data/mcp-security-audit-2026-12.json`](./data/mcp-security-audit-2026-12.json)** — Full 104-server security & supply-chain audit dataset (`summary` aggregates, `auditAgentConfig` baseline grades, `AUDIT_MODEL_RATES` token-tax comparison, and 104 server rows)
- **[`data/mcp-security-audit-2026-12.csv`](./data/mcp-security-audit-2026-12.csv)** — RFC-4180 104-row CSV export for Python, pandas, DuckDB, or Excel
- **Companion Report:** [MCP Security & Supply-Chain Audit: 104 Servers (Dec 2026)](https://mcpbridge.org/blog/mcp-security-supply-chain-audit-99-servers/)

---

## Architecture Overview

```mermaid
flowchart LR
    subgraph Sources["Specs & Servers"]
        S1["OpenAPI 3.0 / 3.1<br/>(JSON or YAML)"]
        S2["Verified Native<br/>MCP Servers (104)"]
    end

    subgraph Platform["MCP-Bridge"]
        P1["mcp-bridge-parser<br/>(100% Client-Side)"]
        P2["Verified Launch Configs<br/>(Official / OpenAPI Bridge)"]
    end

    subgraph Clients["MCP Clients"]
        C1["Claude Desktop"]
        C2["Cursor IDE"]
        C3["VS Code / Windsurf"]
        C4["Claude Code"]
    end

    S1 --> P1 --> P2
    S2 --> P2
    P2 --> C1 & C2 & C3 & C4
```

---

## Quick Start

### 1. Native MCP Server (stdio)

Drop a verified config into `claude_desktop_config.json`, `.cursor/mcp.json`, or `.vscode/mcp.json`:

```json
{
  "mcpServers": {
    "stripe": {
      "command": "npx",
      "args": ["-y", "@stripe/mcp", "--tools=all"],
      "env": {
        "STRIPE_SECRET_KEY": "rk_test_your_restricted_key"
      }
    }
  }
}
```

### 2. Remote MCP Server (Streamable HTTP)

Many official vendors now ship hosted Streamable HTTP endpoints that require no local runtime:

```json
{
  "mcpServers": {
    "github": {
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_GITHUB_PAT"
      }
    }
  }
}
```

### 3. Any OpenAPI 3.x REST API

Convert any OpenAPI spec at **[mcpbridge.org/convert/](https://mcpbridge.org/convert/)** (or programmatically with [`mcp-bridge-parser`](https://github.com/stormlive-ai/mcp-bridge-parser)) and run it locally with [`@ivotoby/openapi-mcp-server`](https://www.npmjs.com/package/@ivotoby/openapi-mcp-server):

```json
{
  "mcpServers": {
    "my-api": {
      "command": "npx",
      "args": ["-y", "@ivotoby/openapi-mcp-server"],
      "env": {
        "OPENAPI_SPEC_PATH": "https://api.example.com/openapi.json",
        "API_BASE_URL": "https://api.example.com",
        "API_HEADERS": "Authorization:Bearer YOUR_API_KEY"
      }
    }
  }
}
```

> [!TIP]
> See **[docs/client-setup.md](./docs/client-setup.md)** for exact config file paths across macOS, Windows, and Linux for Claude Desktop, Cursor, VS Code, Windsurf, and Claude Code.

---

## Community Submissions

This repository is the official community intake hub for **[mcpbridge.org](https://mcpbridge.org/)**. Want to get your MCP server, OpenAPI spec, or `.cursorrules` listed?

| Action | Template |
| :--- | :--- |
| **Submit a Native MCP Server** | [Open MCP Server Submission →](https://github.com/stormlive-ai/mcp-bridge-docs/issues/new?template=submit-mcp-server.yml) |
| **Suggest a Public OpenAPI API** | [Open API Suggestion →](https://github.com/stormlive-ai/mcp-bridge-docs/issues/new?template=suggest-api.yml) |
| **Submit `.cursorrules` Template** | [Open Rules Submission →](https://github.com/stormlive-ai/mcp-bridge-docs/issues/new?template=submit-cursorrules.yml) |
| **Claim or Update an Existing Listing** | [Open Claim / Correction Request →](https://github.com/stormlive-ai/mcp-bridge-docs/issues/new?template=claim-listing.yml) |

Every submission is live-verified before publication (registry lookup on npm/PyPI/crates.io/GHCR/Homebrew or live Streamable HTTP check). Read our full **[Submission & Verification Guide](./docs/submitting-and-verification.md)** and **[Methodology](https://mcpbridge.org/methodology/)**.

---

## Documentation Index

### In This Repository

- **[OpenAPI to MCP Converter Guide](./docs/openapi-to-mcp.md)** — Browser conversion, programmatic `mcp-bridge-parser` usage, and running OpenAPI specs via MCP
- **[Multi-Client Setup Matrix](./docs/client-setup.md)** — Config file paths, `stdio` vs. Streamable HTTP examples, and troubleshooting for Claude Desktop, Cursor, VS Code, Windsurf, and Claude Code
- **[Submitting & Verification Standards](./docs/submitting-and-verification.md)** — How community MCP servers and APIs are verified, listed, and claimed
- **[Contributing Guide](./CONTRIBUTING.md)** — How to submit listings, improve docs, or report bugs

### On `mcpbridge.org/docs/`

- [MCP Protocol Overview](https://mcpbridge.org/docs/mcp-overview/)
- [Multi-Client Installation Guide](https://mcpbridge.org/docs/installation-guide/)
- [Claude Desktop Setup & Troubleshooting](https://mcpbridge.org/docs/claude-desktop-setup/)
- [Cursor IDE & Composer Integration](https://mcpbridge.org/docs/cursor-setup/)
- [OpenAPI Converter Architecture](https://mcpbridge.org/docs/openapi-converter/)
- [Tool Parameter Schemas & JSON Type Mapping](https://mcpbridge.org/docs/params/)
- [Docker MCP Hardening Guide](https://mcpbridge.org/docs/docker-mcp-setup/)
- [MCP Security & Secret Management](https://mcpbridge.org/docs/mcp-security-guide/)

---

## Repository Structure

```text
mcp-bridge-docs/
├── assets/
│   └── logo.svg                        # MCP-Bridge emblem
├── data/
│   ├── mcp-security-audit-2026-12.json # 104-server security audit dataset (JSON)
│   └── mcp-security-audit-2026-12.csv  # 104-server security audit dataset (CSV)
├── docs/
│   ├── openapi-to-mcp.md               # OpenAPI → MCP conversion guide
│   ├── client-setup.md                 # Multi-client MCP configuration matrix
│   └── submitting-and-verification.md  # Verification policy & submission guide
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── config.yml                  # Issue chooser links
│       ├── submit-mcp-server.yml       # Submit a native MCP server
│       ├── suggest-api.yml             # Suggest an OpenAPI 3.x API
│       ├── submit-cursorrules.yml      # Submit framework .cursorrules
│       └── claim-listing.yml           # Claim or correct an existing listing
├── CODE_OF_CONDUCT.md                  # Community standards
├── CONTRIBUTING.md                     # Contribution guide
├── LICENSE                             # MIT License
└── README.md                           # This file
```

---

## Open-Source Ecosystem

- **[mcpbridge.org](https://mcpbridge.org/)** — Live OpenAPI → MCP converter, API directory, and verified MCP server index
- **[stormlive-ai/mcp-bridge-parser](https://github.com/stormlive-ai/mcp-bridge-parser)** — Open-source TypeScript OpenAPI 3.x → MCP parsing engine ([npm](https://www.npmjs.com/package/mcp-bridge-parser))
- **[stormlive-ai/mcp-bridge-docs](https://github.com/stormlive-ai/mcp-bridge-docs)** — Documentation, guides, and community directory submissions

---

## License

MIT © [stormlive-ai](https://github.com/stormlive-ai) — see [LICENSE](./LICENSE).

# Submitting & Verification Standards

Every listing on **[mcpbridge.org](https://mcpbridge.org/)** is live-verified before publication so developers never copy broken install commands or dead endpoints.

Read our full editorial and scoring policy at **[mcpbridge.org/methodology/](https://mcpbridge.org/methodology/)**.

---

## Submitting a Native MCP Server

Use the **[Submit an MCP Server](https://github.com/stormlive-ai/mcp-bridge-docs/issues/new?template=submit-mcp-server.yml)** issue form.

### What We Verify

Before adding a server to **[mcpbridge.org/mcp-server/](https://mcpbridge.org/mcp-server/)**, we run automated and manual live checks:

| Distribution Type | How We Verify |
| :--- | :--- |
| **npm / `npx`** | Package exists on `registry.npmjs.org` and matches the submitted repository |
| **PyPI / `uvx` / `pip`** | Package exists on `pypi.org` (or valid `uvx --from git+...` public repo) |
| **Cargo / Rust** | Crate exists on `crates.io` or public source build is documented |
| **Docker / GHCR** | Container image path is documented in the official README |
| **Homebrew** | Tap repository and formula exist on GitHub |
| **Remote (Streamable HTTP / SSE)** | Endpoint responds over HTTPS (including JSON-RPC `initialize` handshake or OAuth challenge) |
| **GitHub Source Build** | Public repository returns HTTP 200 with real source code and reproducible build/run instructions |

### Quality Requirements

- **Public & verifiable:** Repository, package, or hosted endpoint must be publicly reachable.
- **Clear description:** Concise 1–2 sentence summary (ideally under 170 characters) describing what tools the server provides.
- **Accurate runtime & auth info:** Clearly list required environment variables, API keys, or OAuth setup.
- **No vaporware or placeholders:** Repositories containing only a `README.md` without an installable package or reachable remote server are declined until code/packages are published.

---

## Suggesting an OpenAPI 3.x API

Use the **[Suggest an API](https://github.com/stormlive-ai/mcp-bridge-docs/issues/new?template=suggest-api.yml)** issue form.

We verify that:
- The submitted OpenAPI 3.0 or 3.1 spec URL returns HTTP 200 and parses cleanly (JSON or YAML).
- Official documentation is reachable.
- If the provider also ships a native MCP server or hosted Streamable HTTP endpoint, we verify and attach it directly to the API integration page.

---

## Claiming or Correcting an Existing Listing

If you maintain an MCP server or API already listed on `mcpbridge.org` and want to claim ownership, update an install command, or fix metadata, open a **[Claim or Update a Listing](https://github.com/stormlive-ai/mcp-bridge-docs/issues/new?template=claim-listing.yml)** issue from a GitHub account associated with the project repository or organization.

---

## What Happens After You Submit?

1. We live-verify the package, repository, or remote endpoint.
2. Verified submissions are added to the catalog, tested against our end-to-end build & link audit, and deployed live to `mcpbridge.org`.
3. We reply directly on your GitHub issue with the live listing URL (or specific reasons if verification failed so you can re-open once fixed).

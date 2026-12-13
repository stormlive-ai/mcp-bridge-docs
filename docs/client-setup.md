# Multi-Client MCP Setup Matrix

Use this quick reference to locate the right configuration file and transport format for your MCP client.

---

## Config File Locations

| Client | macOS | Windows | Linux |
| :--- | :--- | :--- | :--- |
| **Claude Desktop** | `~/Library/Application Support/Claude/claude_desktop_config.json` | `%APPDATA%\Claude\claude_desktop_config.json` | `~/.config/Claude/claude_desktop_config.json` |
| **Cursor** (project) | `.cursor/mcp.json` | `.cursor\mcp.json` | `.cursor/mcp.json` |
| **Cursor** (global) | `~/.cursor/mcp.json` | `%USERPROFILE%\.cursor\mcp.json` | `~/.cursor/mcp.json` |
| **VS Code** (workspace) | `.vscode/mcp.json` | `.vscode\mcp.json` | `.vscode/mcp.json` |
| **Windsurf** | `~/.codeium/windsurf/mcp_config.json` | `%USERPROFILE%\.codeium\windsurf\mcp_config.json` | `~/.codeium/windsurf/mcp_config.json` |
| **Claude Code** | `claude mcp add <name> -- <command>` (saved in `~/.claude.json` or `.mcp.json`) | Same CLI | Same CLI |

> [!NOTE]
> VS Code uses a top-level `"servers"` key inside `.vscode/mcp.json`, whereas Claude Desktop, Cursor, and Windsurf use `"mcpServers"`.

---

## Configuration Examples

### Local `stdio` Server (npm / `npx`)

```json
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": ["-y", "@notionhq/notion-mcp-server"],
      "env": {
        "NOTION_TOKEN": "ntn_your_integration_token"
      }
    }
  }
}
```

### Local `stdio` Server (Python / `uvx`)

```json
{
  "mcpServers": {
    "aws-api": {
      "command": "uvx",
      "args": ["awslabs.aws-api-mcp-server@latest"],
      "env": {
        "AWS_REGION": "us-east-1"
      }
    }
  }
}
```

### Local `stdio` Server (Docker / GHCR)

```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-e", "GITHUB_PERSONAL_ACCESS_TOKEN",
        "ghcr.io/github/github-mcp-server"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "github_pat_your_token"
      }
    }
  }
}
```

### Remote Server (Streamable HTTP)

```json
{
  "mcpServers": {
    "stripe": {
      "url": "https://mcp.stripe.com"
    }
  }
}
```

---

## Common Troubleshooting

- **Client doesn't pick up changes:** Fully quit and restart Claude Desktop (not just closing the window) or reload the Cursor / VS Code window after editing JSON configs.
- **`npx` or `uvx` not found on macOS GUI apps:** macOS GUI apps don't always inherit shell `PATH` managers (`nvm`, `fnm`, `pyenv`, Homebrew). Use the absolute binary path (e.g. `/opt/homebrew/bin/npx` or `~/.local/bin/uvx`) if a server fails to spawn.
- **Invalid JSON:** Ensure there are no trailing commas or comments in `claude_desktop_config.json`.
- **Keeping secrets safe:** Add workspace-level `.cursor/mcp.json` or `.vscode/mcp.json` files to `.gitignore` if they contain tokens, or use your client's secret/input prompts.

For step-by-step client walkthroughs, visit **[mcpbridge.org/docs/installation-guide/](https://mcpbridge.org/docs/installation-guide/)**.

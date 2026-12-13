# OpenAPI to MCP Converter Guide

The **[MCP-Bridge Converter](https://mcpbridge.org/convert/)** turns any OpenAPI 3.0 or 3.1 specification (JSON or YAML) into a ready-to-use Model Context Protocol (MCP) configuration — **100% client-side in your browser**.

Powered by the open-source [`mcp-bridge-parser`](https://github.com/stormlive-ai/mcp-bridge-parser) npm library.

---

## How Browser Conversion Works

1. **Input** — Paste an OpenAPI 3.x JSON or YAML specification, upload a local spec file, or load a sample spec at **[mcpbridge.org/convert/](https://mcpbridge.org/convert/)**.
2. **Resolve & Normalize** — The parser recursively resolves internal `$ref` pointers (including OpenAPI 3.1 sibling overrides and circular-reference guards) and normalizes OpenAPI 3.0 `nullable: true` fields to JSON Schema array types (`["string", "null"]`).
3. **Pre-flight Validation** — Checks for missing `info.description`, missing or duplicate `operationId` values, missing operation descriptions, and undeclared `{path}` parameters.
4. **Export** — Copy or download the resulting MCP tool definitions and `mcpServers` config directly into Claude Desktop, Cursor, VS Code, or Windsurf.

> [!NOTE]
> **Privacy by design:** All parsing runs locally in your browser. Private internal specs, endpoints, and schemas are never uploaded to a server.

---

## Programmatic Usage (`mcp-bridge-parser`)

If you want to automate OpenAPI → MCP generation in scripts or CI/CD pipelines, install [`mcp-bridge-parser`](https://www.npmjs.com/package/mcp-bridge-parser):

```bash
npm install mcp-bridge-parser
```

```ts
import { parseOpenApiSpec } from "mcp-bridge-parser"

const result = parseOpenApiSpec(`
openapi: "3.1.0"
info:
  title: Weather API
  version: "1.0.0"
  description: Real-time weather and forecast endpoints
paths:
  /weather/{city}:
    get:
      summary: Get current weather
      description: Returns current temperature and conditions for a city
      operationId: getCurrentWeather
      parameters:
        - name: city
          in: path
          required: true
          schema:
            type: string
      responses:
        "200":
          description: Current weather data
`)

console.log(result.mcpServers.weather_api.tools)
console.log(result.validationIssues)
```

---

## Running an OpenAPI Spec as a Live MCP Server

To invoke an arbitrary OpenAPI 3.x REST API directly from Claude Desktop, Cursor, or VS Code, MCP-Bridge follows a three-tier launch strategy:

1. **Official Vendor MCP Server** — Use the vendor's published package or hosted Streamable HTTP endpoint when available (e.g., `@stripe/mcp`, `@notionhq/notion-mcp-server`, `https://api.githubcopilot.com/mcp/`).
2. **Cloud Provider Families** — AWS service APIs use `awslabs.aws-api-mcp-server` (for SigV4 signing), and Azure ARM APIs use `@azure/mcp` (for Azure AD authentication).
3. **OpenAPI MCP Bridge** — For any other OpenAPI 3.x API, use the open-source [`@ivotoby/openapi-mcp-server`](https://www.npmjs.com/package/@ivotoby/openapi-mcp-server) bridge:

```json
{
  "mcpServers": {
    "weather-api": {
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

---

## Best Practices

- **Define unique `operationId` values** on every operation — they become the MCP tool names your AI assistant calls.
- **Write clear operation & parameter descriptions** — LLM tool selection quality depends directly on concise, accurate descriptions in your OpenAPI spec.
- **Use least-privilege API keys** — Pass read-only or tightly scoped keys via `env` or `headers`, and never commit secrets into `.cursor/mcp.json` or `.vscode/mcp.json`.

For deeper architecture notes, see [OpenAPI Converter Architecture](https://mcpbridge.org/docs/openapi-converter/) and [Tool Parameter Schemas](https://mcpbridge.org/docs/params/) on `mcpbridge.org`.

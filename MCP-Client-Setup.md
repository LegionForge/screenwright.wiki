# MCP Client Setup

Screenwright's MCP server (`screenwright-mcp`) is a standard stdio server built on the `mcp`
Python SDK — it isn't Claude-specific. Any MCP-compliant client can drive it the same way; only
the client's config file name/shape differs.

### MCP Tools

| Tool | Description |
|------|-------------|
| `capture_url(url, name, selector?, output_dir?, wait_until?, timeout_ms?, viewport_width?, viewport_height?, animations?, mask?, mask_color?)` | Capture full page or element at a URL |
| `capture_element(url, selector, name, output_dir?, wait_until?, timeout_ms?, viewport_width?, viewport_height?, animations?, mask?, mask_color?)` | Capture a specific DOM element |
| `run_flow_tool(flow_name, config_path?, output_dir?, vision_describe?)` | Execute a named flow from the loaded config. `vision_describe=true` also describes each capture and writes `.json` sidecars, same as the CLI |
| `list_flows(config_path?)` | List available flow names |
| `describe_screenshot(screenshot_path, provider?, model?, structured_metadata?, prompt?)` | Describe a PNG using the vision model |
| `describe_flow(flow_name, config_path?, output_dir?)` | Get a flow's markdown index + every capture's metadata in one call — see [MCP Tools Reference](MCP-Tools-Reference) |

## Claude Desktop

`~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "screenwright": {
      "command": "screenwright-mcp",
      "env": {
        "ANTHROPIC_API_KEY": "your-api-key",
        "SCREENWRIGHT_CONFIG": "/path/to/your/config.toml"
      }
    }
  }
}
```

## Claude Code

`.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "screenwright": {
      "command": "screenwright-mcp",
      "env": {
        "SCREENWRIGHT_CONFIG": "./screenwright.toml"
      }
    }
  }
}
```

## OpenAI Codex CLI

`~/.codex/config.toml` (or your project's `.codex/config.toml`):

```toml
[mcp_servers.screenwright]
command = "screenwright-mcp"
args = []

[mcp_servers.screenwright.env]
SCREENWRIGHT_CONFIG = "./screenwright.toml"
```

## VS Code / VSCodium

`.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "screenwright": {
      "type": "stdio",
      "command": "screenwright-mcp",
      "env": {
        "SCREENWRIGHT_CONFIG": "${workspaceFolder}/screenwright.toml"
      }
    }
  }
}
```

## Kilo Code

Kilo Code panel → MCP Servers → Edit Global/Project MCP (or its `mcp_settings.json` directly) —
same shape as Claude Desktop's:

```json
{
  "mcpServers": {
    "screenwright": {
      "command": "screenwright-mcp",
      "env": {
        "SCREENWRIGHT_CONFIG": "/path/to/your/config.toml"
      }
    }
  }
}
```

## OpenCode

`opencode.json` (project root or `~/.config/opencode/opencode.json`):

```json
{
  "mcp": {
    "screenwright": {
      "type": "local",
      "command": ["screenwright-mcp"],
      "environment": {
        "SCREENWRIGHT_CONFIG": "./screenwright.toml"
      }
    }
  }
}
```

## Notes

- Only the *vision* layer cares which AI vendor you're using — set `provider = "openai"` in
  `[vision]` (with `OPENAI_API_KEY`) to keep the whole pipeline on OpenAI, or
  `provider = "ollama"` to keep it fully local, regardless of which client is driving
  Screenwright. See **[Vision Providers](Vision-Providers)**.
- MCP config file locations and formats change between client versions faster than docs do —
  check your client's current documentation if one of the snippets above doesn't connect.
- MCP servers connect at client startup — after adding a new server entry, restart/reconnect
  the client before its tools appear as callable.

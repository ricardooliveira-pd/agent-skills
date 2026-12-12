---
name: wp-init
description: Initializes a WordPress/Elementor project in Claude Code. Creates CLAUDE.md with project context, .mcp.json using OAuth (Application Password only as a fallback when the site does not support OAuth). Never copies passwords into CLAUDE.md. Run at the start of any new WP client project.
metadata:
  author: Ricardo
  version: "1.1.0"
  domain: wordpress
  triggers: wp-init, new WordPress project, init WP, setup WordPress MCP
  role: setup
  scope: project-init
  output-format: files
---

# WP Init

Sets up a WordPress/Elementor project with MCP connection and CLAUDE.md documentation. OAuth is the default.

## Steps

When run, execute in this exact order:

### 1. Explore codebase
- Check current directory for existing `CLAUDE.md`, `.mcp.json`, and any project files
- Identify the project name (from folder name or ask the user)
- Ask for the WP site URL
- Check OAuth support: `curl -s https://SITE/.well-known/oauth-protected-resource`. A JSON answer with `authorization_servers` means OAuth is supported; use its `resource` value as the MCP URL

### 2. Create or update CLAUDE.md
Create `CLAUDE.md` in the project root with:

```markdown
# CLAUDE.md — [Project Name]

## WordPress

- **Site URL:** https://example.com
- **REST API base:** https://example.com/wp-json/wp/v2
- **Auth:** OAuth (authorize in `/mcp`) or Application Password stored only in `.mcp.json`

## MCP Servers

- [server names from `.mcp.json`]

> MCP configured in `.mcp.json`. Restart Claude Code after any MCP config change.

## Project Notes

[Add project-specific notes here]
```

### 3. Create .mcp.json

**Default (OAuth).** No username or password in the file:

```json
{
  "mcpServers": {
    "emcp-tools": {
      "type": "http",
      "url": "https://example.com/wp-json/mcp/emcp-tools-server"
    }
  }
}
```

The user approves the server when Claude Code asks, then authorizes it in `/mcp`.

**Fallback (only if the site has no OAuth support).**
Write the file with placeholders and ask the user to fill in username and Application Password directly in `.mcp.json` (WP Admin → Users → Profile → Application Passwords). Do not ask for the password in chat.

```json
{
  "mcpServers": {
    "elementor-mcp": {
      "command": "npx",
      "args": ["elementor-mcp"],
      "env": {
        "WP_URL": "https://example.com",
        "WP_USERNAME": "admin_username",
        "WP_APP_PASSWORD": "xxxx xxxx xxxx xxxx xxxx xxxx"
      }
    },
    "wordpress": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-wordpress"],
      "env": {
        "WORDPRESS_SITE_URL": "https://example.com",
        "WORDPRESS_USERNAME": "admin_username",
        "WORDPRESS_PASSWORD": "xxxx xxxx xxxx xxxx xxxx xxxx"
      }
    }
  }
}
```

### 4. Confirm and prompt restart
After creating both files:
1. Show a summary of what was created
2. Remind the user: **"Restart Claude Code from the project folder so MCP servers load correctly."**
3. Do NOT proceed with any WordPress/Elementor work until restart is confirmed

## Constraints

- Prefer OAuth; use Application Password only when the site does not support it
- NEVER copy passwords into `CLAUDE.md`, guides or scripts; `.mcp.json` is the only allowed place
- NEVER commit `.mcp.json` with credentials to git — remind the user to add it to `.gitignore`

# WeInc MCP Server

Official [Model Context Protocol](https://modelcontextprotocol.io) server for [WeInc](https://we.inc). Make a real website from a chat and run it from Claude, Cursor or any MCP client: create a site from a business name and one line, put a page you already made online, change words, colours and photos, add a booking or WhatsApp button, publish it, check and connect your own domain, and read the enquiries and visits it gets.

**Hosted remote server**, nothing to install or run.

- **Website:** https://we.inc
- **Endpoint:** `https://my.we.inc/api/mcp` (Streamable HTTP)
- **Auth:** OAuth 2.1. Your client opens a WeInc sign-in the first time you use a tool. Tool discovery (`initialize`, `tools/list`) works without signing in.
- **Registry:** listed on the [official MCP registry](https://registry.modelcontextprotocol.io) as `io.github.umairalisadaqat/weinc` (plus the four single-job servers below)

Every site starts as a private draft. Nothing goes public until you say yes.

## Quick start (Claude Code)

```bash
claude mcp add weinc --transport http https://my.we.inc/api/mcp
```

## Quick start (Cursor / other clients)

```json
{
  "mcpServers": {
    "weinc": { "url": "https://my.we.inc/api/mcp" }
  }
}
```

## Quick start (Cline)

Open Cline, click **MCP Servers** > **Remote Servers**, and add:

- **Server name:** `weinc`
- **Server URL:** `https://my.we.inc/api/mcp`
- **Transport:** Streamable HTTP

Or edit `cline_mcp_settings.json` directly:

```json
{
  "mcpServers": {
    "weinc": {
      "type": "streamableHttp",
      "url": "https://my.we.inc/api/mcp"
    }
  }
}
```

The first time a tool needs your account, Cline opens a WeInc sign-in in your browser.

## Tools (main server, 33)

- **Make:** `create_website`, `start_website`, `browse_styles`, `import_page` (put a page you made in the chat online), `import_design` (a Claude Design export)
- **Change:** `read_website`, `edit_website`, `add_item`, `change_look`, `site_look`, `replace_image`, `site_images`, `request_change`, `contact_button`, `add_booking`, `site_qr`
- **Publish and manage:** `publish_website`, `unpublish_website`, `my_websites`, `website_details`, `rename_website`, `duplicate_website`, `delete_website`, `website_history`, `restore_version`, `my_account`
- **Domains and search:** `check_domain`, `connect_domain`, `search_check`, `search_settings`
- **Enquiries and visits:** `website_enquiries`, `enquiry_email`, `website_visits`

## Single-job servers

Same account and sign-in, fewer tools:

| Server | Endpoint | Registry name | What it does |
|---|---|---|---|
| Instant Website | `https://my.we.inc/api/instant/mcp` | `io.github.umairalisadaqat/weinc-instant` | One finished page from a name and one line (`instant_website`) |
| Business Launch Kit | `https://my.we.inc/api/launch/mcp` | `io.github.umairalisadaqat/weinc-launch` | Check up to ten business names' web addresses (`check_names`), then the first site |
| Copy Any Design | `https://my.we.inc/api/design/mcp` | `io.github.umairalisadaqat/weinc-design` | Your own site in the look of a public page or screenshot (`copy_design`, `design_from_screenshot`, `pick_a_look`) |
| Domain for Anything | `https://my.we.inc/api/domain/mcp` | `io.github.umairalisadaqat/weinc-domain` | Find a free domain, put a page on it, or forward it to any link |

## About WeInc

[WeInc](https://we.inc) makes real, hosted websites from a description, for any business or project. Making and publishing a site at its weinc.app address is free; your own domain and search-engine listing come with a paid plan.

## Quick start (Gemini CLI)

```bash
gemini extensions install https://github.com/umairalisadaqat/weinc-mcp
```

Gemini CLI opens a WeInc sign-in the first time you use a tool (or run `/mcp auth weinc`).

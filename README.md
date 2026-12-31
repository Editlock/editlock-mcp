# Editlock MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-editlock-editlock-mcp-311bc029/badge.svg)](https://www.tensorblock.co/mcp/servers/github-editlock-editlock-mcp-311bc029)

[Editlock](https://editlock.io) is video review and approval for editors. This MCP server lets Claude, ChatGPT and other AI apps read the client feedback on your cuts, so you can ask in plain words what still needs fixing.

- **Endpoint:** `https://mcp.editlock.io/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** OAuth, with your Editlock account
- **Plans:** works on every Editlock plan, including Free

This repository holds the documentation. The server is hosted by Editlock, so there is nothing to install or run.

## Connect

Full steps with menu names: [editlock.io/ai-connector](https://editlock.io/ai-connector/)

**Claude:** Customize → Connectors → + → Add custom connector, then paste the endpoint.

**ChatGPT:** Plugins → + → Add custom MCP server, then paste the endpoint and choose OAuth.

**Claude Code**

```bash
claude mcp add --transport http editlock https://mcp.editlock.io/mcp
```

**Cursor and other apps that use a JSON config**

```json
{
  "mcpServers": {
    "editlock": { "url": "https://mcp.editlock.io/mcp" }
  }
}
```

## Things to ask

- Summarise the unresolved feedback on the latest version of "Brand film" as a checklist, in timecode order.
- Which assets in my "Launch" project still need review?
- What did the client ask for on V2 of "Product reel" that is still open on V3?
- Create a share link for "Brand film" with comments on and downloads off, expiring in 7 days.

## Tools

| Tool | Type | What it does |
|---|---|---|
| `list_projects` | Read | Projects you can see, newest activity first |
| `list_assets` | Read | Videos, images, audio and links in a project, with folders and review status |
| `get_asset` | Read | Every version of an asset, its status and the statuses your workspace uses |
| `get_comments` | Read | Comments and replies on one version, in timecode order |
| `add_comment` | Write | Posts a comment or reply as you, labelled with the AI app's name |
| `resolve_comment` | Write | Marks a comment done, or opens it again |
| `set_status` | Write | Changes the review status to one your workspace already has |
| `create_share_link` | Write | Makes a review link for people outside your workspace |

## Safety

- It acts as you, with your Editlock role. Restricted projects you aren't invited to stay hidden.
- It can't delete anything, upload or download files, or change billing, members or settings.
- The AI gets names, versions, statuses and comments. It never receives your media files.
- Write tools are marked as changes, so AI apps can ask you before using them.
- To disconnect: Editlock → Settings → Connected apps → Disconnect.

[Privacy policy](https://editlock.io/legal/privacy/) · [Listed on Glama](https://glama.ai/mcp/connectors/io.editlock/editlock) · [support@editlock.io](mailto:support@editlock.io)

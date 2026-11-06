# SharedTree for Cursor

Cursor plugin that connects agents to [SharedTree](https://sharedtree.com), one private memory that all your AI
assistants share, through SharedTree's remote [Model Context Protocol](https://modelcontextprotocol.io/) server.

Save what matters once (people, preferences, projects, decisions) and Cursor, ChatGPT, Claude, Grok or any other
connected assistant can find it. You can browse, edit, export or delete everything at sharedtree.com.

## Install

From the Cursor Marketplace, once listed: open **Cursor Settings → Plugins**, search for **SharedTree**, choose
**Install**, then complete the sign-in prompt.

Without the plugin, use the one-click install link on [sharedtree.com/connect](https://sharedtree.com/connect#cursor),
or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "sharedtree": {
      "type": "http",
      "url": "https://mcp.sharedtree.com/mcp"
    }
  }
}
```

To try this repository as a local plugin, copy it to `~/.cursor/plugins/local/sharedtree` and run **Developer: Reload
Window**.

## Sign-in

Sign-in is OAuth. When the server first connects, your browser opens: sign in to SharedTree and approve access. Cursor
registers itself, so there is no client ID, secret or API key to set. You can disconnect Cursor at any time on the
**Your assistants** page at sharedtree.com.

## What agents can do

| Category | Tools                                                                                                      |
| -------- | ---------------------------------------------------------------------------------------------------------- |
| Read     | `search` your memory, `fetch` an article, list `backlinks`, list your `trees`                              |
| Write    | `create_article`, `update_article` with small edits, `forget` (permanent, so agents confirm first)         |
| Export   | `export` your whole Tree as Markdown and JSON                                                              |
| Guidance | `propose_guidance` and `propose_tree_settings`, which change nothing until you approve them on the website |

The server is the source of truth for tool names and schemas; the
[API reference](https://sharedtree.com/docs/api) lists them all.

## Notes

- Tool calls act as the SharedTree user who signed in, in the Trees that user may use.
- SharedTree is not for passwords, payment cards, health records or other secrets.
- An unauthenticated request to the server returns HTTP 401 with a sign-in challenge. That is expected: it is how
  Cursor discovers the sign-in.

## Links

- Website: https://sharedtree.com
- Connect guides: https://sharedtree.com/connect
- Privacy: https://sharedtree.com/privacy
- Terms: https://sharedtree.com/terms
- Support: support@sharedtree.com

## License

MIT

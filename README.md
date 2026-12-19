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

Search and read your memory, save and edit articles, forget (restorable for 30 days; agents confirm first), export, and
propose guidance changes you approve on the website. The server is the source of truth for tools; see the
[API reference](https://sharedtree.com/docs/api).

Skills in `skills/` tell agents when to recall from your Tree, how to write to it, and how to split, organize or audit
it. Each one loads its full steps from the server's `how_to` tool.

## Notes

- Tool calls act as the SharedTree user who signed in, in the Trees that user may use.
- SharedTree is not for passwords, payment cards, health records or other secrets.
- An unauthenticated request to the server returns HTTP 401 with a sign-in challenge. That is expected: it is how
  Cursor discovers the sign-in.

## Links

[Website](https://sharedtree.com), [connect guides](https://sharedtree.com/connect),
[privacy](https://sharedtree.com/privacy), [terms](https://sharedtree.com/terms), support@sharedtree.com.

## License

MIT

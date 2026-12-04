# Midland plugin

Midland is a shared context layer for teams that work with AI agents. It keeps
what your team knows in one place, the decisions you made, what your words
mean, the numbers you track and how you do things, and serves it to every
agent your team uses. Nobody has to paste the same background into each chat.

This plugin adds two things to your agent:

- the **Midland MCP server** at `https://console.midland.md/api/mcp`, and
- a **skill** that sends your agent to Midland first when you ask about your
  team, and offers to save what is worth keeping.

You need a Midland workspace. Create one at [midland.md](https://midland.md).

## Install

### Claude Code

```
/plugin marketplace add Midland-MD/midland-plugin
/plugin install midland@midland
```

Then start a new session.

### Codex

```
codex plugin marketplace add Midland-MD/midland-plugin
codex plugin add midland@midland
```

Then sign in (below).

### Cursor

Clone this repository into Cursor's local plugin folder, then reload Cursor:

```
mkdir -p ~/.cursor/plugins/local
git clone https://github.com/Midland-MD/midland-plugin.git ~/.cursor/plugins/local/midland
```

## Sign in

Midland signs you in with your Midland account in the browser. Your agent
only sees what your account can read.

- **Claude Code:** run `/mcp`, choose `midland`, then **Authenticate**.
- **Codex:** the Codex app asks you as it installs; from the terminal, run
  `codex mcp login midland`.
- **Cursor:** open Cursor Settings, find `midland` under MCP, and connect it.

If your agent says the Midland tools are missing after you sign in, start a
new session.

## Try it

- "What did our team decide about pricing?"
- "What do we mean by an active customer?"
- "Save this decision to Midland."
- "Set up Midland."

## Links

- Website: [midland.md](https://midland.md)
- Privacy: [midland.md/privacy](https://midland.md/privacy)
- Terms: [midland.md/terms](https://midland.md/terms)

## License

MIT. See [LICENSE](LICENSE).

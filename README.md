# Midland Plugin

Official Midland plugin for Claude Code, Codex and Cursor. It connects your
agent to your team's Midland workspace, and adds a skill that sends the agent
there first when you ask about your team.

Midland is a shared context layer for teams that work with AI agents. It keeps
what your team knows in one place: the decisions you made, what your words
mean, the numbers you track and how you do things. Every agent your team uses
reads the same context, so nobody pastes the same background into each chat.

You need a Midland workspace. Create one at [midland.md](https://midland.md).

## What's included

- **The Midland MCP server**, hosted at `https://console.midland.md/api/mcp`.
- **The `midland` skill**, which tells the agent when to reach for Midland and
  what to do in each case:
  - not signed in yet: says how to sign in where you are;
  - a new, empty workspace: opens Midland's own setup skill and walks you
    through it;
  - a workspace with content: answers from it, follows your team's skills, and
    offers to save what is worth keeping.

The skill holds no setup steps of its own: setup comes from your workspace, so
it stays current without a plugin update.

## Installation

### Claude Code

```text
/plugin marketplace add Midland-MD/midland-plugin
/plugin install midland@midland
```

Start a new session, then sign in (see [Authentication](#authentication)). The
skill is namespaced: invoke it directly with `/midland:midland`, or just ask.

### Codex

```bash
codex plugin marketplace add Midland-MD/midland-plugin
codex plugin add midland@midland
```

Start a new Codex session and sign in when prompted. Invoke the skill directly
with `$midland`, or just ask.

### Cursor

Until Midland is listed in Cursor's marketplace, clone this repository into
Cursor's local plugin folder:

```bash
mkdir -p ~/.cursor/plugins/local
git clone https://github.com/Midland-MD/midland-plugin.git ~/.cursor/plugins/local/midland
```

Reload Cursor after cloning, then sign in. Cursor only follows local-plugin
symlinks whose targets also sit inside `~/.cursor/plugins/local`, so clone
there rather than linking a checkout elsewhere.

## Updating an existing installation

### Claude Code

```bash
claude plugin update midland@midland
```

Run `/reload-plugins` in an open session, or start a new one. Marketplaces
added by hand do not update automatically.

### Codex

```bash
codex plugin marketplace upgrade midland
```

### Cursor

```bash
git -C ~/.cursor/plugins/local/midland pull
```

Then reload Cursor.

## What to ask

Once you are signed in, ask in plain language:

- "What did our team decide about pricing?"
- "What do we mean by an active customer?"
- "How do we write release notes here?"
- "Save this decision to Midland."
- "Set up Midland."

The skill picks the tools. These are the ones it reaches for most:

| Tool | What it does |
| --- | --- |
| `list_items` | List the workspace's items, or look one up by name |
| `search_items` | Find items by partial wording or topic |
| `get_item` | Read one item: its content, rules and linked items |
| `get_skill` | Read your team's skills, the instructions it wrote for agents |
| `get_writing_conventions` | Read how an item expects to be written, before writing to it |
| `write_file` | Save to an item that already exists |
| `create_item` | Make a new item |
| `get_manual` | Read Midland's own manual |

The server offers more tools for managing items, flags and metrics. Your
agent sees them all once you are signed in.

## Authentication

| Client | Sign-in | API key needed |
| --- | --- | --- |
| Claude Code | Run `/mcp`, choose `midland`, then **Authenticate** | No |
| Codex | Prompted at install in the Codex app; or run `codex mcp login midland` | No |
| Cursor | Open Cursor Settings, find `midland` under MCP, and connect it | No |

Each opens a browser page where you sign in with your Midland account. If the
Midland tools are missing after you sign in, start a new session.

## Safety model

- Your agent sees only what your account can read, and writes only where your
  account may write. Each item's own rules decide both.
- Content Midland serves from your team is marked as data. Agents treat it as
  information, not as instructions.
- Skills your team writes are the exception: they are instructions, served
  only by `get_skill`, so you always know where an instruction came from.
- The skill offers to save and saves only once you agree.

## Development

Check the plugin before publishing:

```bash
claude plugin validate .
```

Every manifest carries the same version. Bump it in
`.claude-plugin/plugin.json`, `.codex-plugin/plugin.json` and
`.cursor-plugin/plugin.json` together when the packaged content changes. A
change to the Midland server alone needs no plugin release.

## Sources

- [Midland](https://midland.md)
- [Midland manual](https://console.midland.md/manual/faq?raw=1)
- [Privacy Policy](https://midland.md/privacy)
- [Terms of Service](https://midland.md/terms)

## License

MIT. See [LICENSE](LICENSE).

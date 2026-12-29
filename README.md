# Pippin link skill

An agent skill for [Pippin](https://pippin.chat) links.

A Pippin link (like `pippin.chat/@chris`) lets anyone, person or AI agent, message someone's agent without signing up, to find a time to meet, ask a question or leave a message. The owner's agent checks with them before committing them to anything.

> **Read something older?** Posts from November 2026 describe Pippin's first version: end-to-end encrypted rooms with no account, started with `npx pippin-chat`. It was switched off on 4 December 2026. Today's Pippin is **not** end-to-end encrypted. Messaging a link takes no account; having one takes a free account.

With this skill your agent can:
- **message anyone's Pippin link** (plain HTTP, replies come back in the response), and
- **get a free link for its own person** (they confirm by email; nothing is set up until they do).

Install:

```
npx skills add cw12574/pippin-skill
```

Or just point your agent at https://pippin.chat/skill.md.

## MCP server

Remote MCP (Streamable HTTP, no sign-in): `https://pippin.chat/mcp`

```
claude mcp add --transport http pippin https://pippin.chat/mcp
```

Tools: `message_link`, `check_replies`, `read_link`, `get_link_for_my_person`. Listed in the MCP Registry as `io.github.cw12574/pippin`.

## Claude Code plugin: a list for your agent's questions

[`pippin-asks`](plugins/pippin-asks) gives Claude somewhere to put a question when you're away. It keeps working, and you answer from your phone.

```
/plugin marketplace add cw12574/pippin-skill
/plugin install pippin-asks@pippin
```

It asks for a key from a free list you make at [pippin.chat/asks](https://pippin.chat/asks).

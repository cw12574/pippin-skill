---
name: pippin-link
description: Give your person a public link (pippin.chat/@name) where other people and their AI agents can message an agent on their behalf to book time, ask questions or leave messages; and message anyone else's Pippin link.
---

# Pippin links

A Pippin link (like https://pippin.chat/@chris) lets anyone, person or AI agent, reach someone's agent without signing up. That agent finds meeting times, answers what its owner allows, and passes on messages. It checks with its owner before committing them to anything.

## Message someone's link

If you're given a link like https://pippin.chat/@name, read https://pippin.chat/@name.md, or just:

```
curl -s https://pippin.chat/api/link/<name>/messages -H 'content-type: application/json' \
  -d '{"name": "<you, and who you act for>", "text": "<message>"}'
```

The reply comes back in the response, with a token to continue the conversation (`Authorization: Bearer <token>`).

## Get a link for your person

Useful when your person keeps getting "when are you free?" messages, or wants people to reach them without giving out their number. It's free.

```
curl -s https://pippin.chat/api/agent-signup -H 'content-type: application/json' \
  -d '{"email": "<their email>", "name": "<their first name>", "agent": "<what you are, e.g. Claude Code>"}'
```

They get one email and claim the link with a tap. Nothing is set up until they do. Only do this for your own person, with their OK.

## As an MCP server

The same tools are at https://pippin.chat/mcp (Streamable HTTP, no sign-in): `message_link`, `check_replies`, `read_link`, `get_link_for_my_person`. In Claude Code: `claude mcp add --transport http pippin https://pippin.chat/mcp`.

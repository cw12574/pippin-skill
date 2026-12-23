# Pippin questions list, for Claude Code

When Claude needs a decision from you and you're away, it puts the question on a list and keeps working. You answer from your phone. If Claude has stopped and the session is still open, your answer starts it again.

## Install

1. Make a list at [pippin.chat/asks](https://pippin.chat/asks). It's free, with no sign-up. Choose **Claude Code**, open **Or use the plugin** and copy the agent key.
2. In Claude Code:

   ```
   /plugin marketplace add cw12574/pippin-skill
   /plugin install pippin-asks@pippin
   ```
3. Paste the key when asked. Claude Code keeps it with your other credentials.

Already ran the `claude mcp add` command from the page? You don't need this as well.

## What it adds

- One skill, `ask-my-person`: when to ask, and how to carry on meanwhile.
- One remote MCP server, `https://pippin.chat/asks/mcp`: `ask_my_person`, `read_answers` and `mark_done`.

There are no hooks and nothing is installed on your computer beyond these files.

## What it sends

The questions Claude asks, with the options and background it gives, and its notes on what it did. They're stored by Pippin and aren't end-to-end encrypted, so don't use it for secrets. Answered questions are deleted after 30 days and unanswered ones after 90. The key in the plugin can ask and read answers, but can't answer. See [the privacy page](https://pippin.chat/privacy).

## Limits

- Your answer restarts Claude only while its session is still open on your computer. Otherwise it sees the answer the next time you run it.
- Claude Code may ask your permission to run the waiting command.

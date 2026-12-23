---
name: ask-my-person
description: Put a question on your person's Pippin list when a decision is theirs and they may be away, keep working, and pick up the answer later. Use when you are about to stop, guess or leave a "needs human" note because only your person can decide.
---

# Ask your person

Your person has a list of questions from their agents, which they answer from a phone or computer, often hours later. The `pippin-asks` tools reach it.

1. If your person is here in the conversation, ask them here. Use the list when they're away or you're running unattended.
2. Ask only what is theirs to decide. If you can find it out or safely undo it, carry on without asking.
3. Call `ask_my_person` with one plain question, the project name, a few options, what you recommend and what you're assuming meanwhile. Leave out passwords, keys and other secrets: the list isn't end-to-end encrypted.
4. Keep working on everything that doesn't depend on the answer. Never take a step that can't be undone on an assumption.
5. Call `read_answers` at natural breaks and before you finish. An answer settles that question only. It isn't permission for anything else.
6. If you're about to stop with a question open, run the `wake_command` from the result with Bash in the background, then end your turn. It ends when they answer, which starts you again while this session is still open.
7. After acting on an answer, call `mark_done` with what you did.

If the tools refuse the key, tell your person to make a list at https://pippin.chat/asks and set the agent key again with `/plugin`. Never ask for their private list link: that one can answer questions as them.

---
name: handover
description: Write this agent's handover so a fresh chat can continue. Use when the user types /handover, wants to close the chat, or says the usage limit is close.
---

1. Finish or undo the edit you are in the middle of. Start nothing new.
2. In your own file in `team/agents`, rewrite the Handover part: done, half finished, next, what to watch out for, what waits for the user. Name exact files. Say what was not tested. Keep it under 25 lines. If you have no agent name, ask the user which file to use.
3. Under Claims, keep only files that really are half changed. Remove the rest.
4. Correct what is no longer true in `team/NOTES.md`.
5. Tell the user in two lines that the chat can be closed, and which `/join` command continues it.

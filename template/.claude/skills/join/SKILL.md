---
name: join
description: Take over the role of one agent in this project's team. Use when the user types /join with an agent name, such as /join agent2.
disable-model-invocation: true
---

You are now: $ARGUMENTS

If no name is given, list the files in `team/agents` and ask which one to take.

1. Read `team/RULES.md` and `team/NOTES.md`.
2. Read your own file, `team/agents/<name>.md`. If it doesn't exist, ask the user what the job is, then create it with the same headings as `agent1.md`.
3. Read only Claims and Messages in the other agents' files.
4. If your file still has claims, an earlier chat may be running. Ask the user whether it is closed before you go on.
5. Reply in at most five lines: who you are, what is half finished, what comes next, messages for you.

Don't change anything in the project until the user says what to do.

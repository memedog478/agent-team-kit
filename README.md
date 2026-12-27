# Agent Team Kit

Run several Claude Code agents on one project without them overwriting each other or losing track.

It's a folder of plain text files. No app, no server, nothing to install.

## What it fixes

| Problem | What the kit does |
|---|---|
| Two agents edit the same file | Each agent claims files before editing. A claimed file is off limits to the others |
| A new chat knows nothing | Every agent leaves a handover, and the next chat starts from it |
| Agents reread the whole project | One short start page says which files to read for which job |
| Your rules get lost between chats | They live in one file that every agent reads |

## Set it up

1. Copy everything inside `template` into your project's main folder, including the hidden `.claude` folder.
2. Already have a `CLAUDE.md`? Keep yours and add this line to it: `@team/TEAM.md`
3. Fill in `team/NOTES.md` (what the project is) and `team/RULES.md` (what you always want).
4. Open Claude Code in the project folder, once per agent, and type:
   - first window: `/join agent1`
   - second window: `/join agent2`

Start with two agents. Add a third only when there is enough separate work for it.

## Everyday use

| Type this | What happens |
|---|---|
| `/join agent2` | This chat becomes agent2: it reads the rules, its handover and everyone's claims |
| `/handover` | The agent writes down where it stands, so you can close the chat |
| `/team-status` | A short report on what everyone is doing |

Close a long chat with `/handover`, then start a fresh one with `/join` and the same name.
Do the same when you're close to your usage limit: Claude can't reliably see how much you have left, so tell it early.

## What's inside

```
CLAUDE.md                 loads the team rules in every chat
team/TEAM.md              how the agents work together
team/RULES.md             your own rules, they beat everything else
team/NOTES.md             the start page: the project, and what to read for which job
team/agents/agent1.md     one file per agent: job, claims, messages, handover
.claude/skills/           the three commands
```

To add an agent, copy `team/agents/agent2.md` and change the number and the job.

## Good to know

- **Claims are an agreement, not a lock.** Agents follow them because the rules say so. Nothing stops a mistake, so use git and commit often.
- **More agents use more of your limit.** Two busy agents beat six that wait for each other.
- **All agents have to share one folder.** With separate git worktrees, each copy has its own claims and nobody sees the others'.

## Where it comes from

It grew out of building a Roblox game with up to ten Claude Code agents. This is a cleaned-up, general version of that setup.

This is a community project, not made or endorsed by Anthropic.

## License

MIT, see [LICENSE](LICENSE).

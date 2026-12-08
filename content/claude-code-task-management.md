+++
title = "Task management for coding agents"
slug = "claude-code-task-management"
description = "How to keep track of tasks across Claude Code, Codex and Hermes: the built-in todo list, Task Master, Beads and Medha, and what each one is actually for."
keywords = ["claude code task management", "claude code todo list", "codex task management", "hermes agent task management", "ai agent task tracker"]
faq = [
  { q = "Does Claude Code have a task list?", a = "Yes. It keeps a session todo list that lives in memory and disappears when the session ends, so it is useful while one agent works and it is not a record of what got done." },
  { q = "Does this work with Codex and Hermes?", a = "Yes. Medha has no server and no API: any agent that can read a file and run a shell can use it. There are skills for Claude Code and Codex, and a Hermes plugin with seven tools." },
  { q = "Which one should I use?", a = "Use the built-in list for a single session. Use Beads when the dependency graph is the hard part. Use Medha when the hard part is believing an agent finished." }
]
+++

Every coding agent now keeps a task list. The problem was never starting one: it is that the list
ends when the terminal does, and the next session starts from nothing.

There are four honest options.

| | What it holds | A task closes when |
|---|---|---|
| **Built-in todo** (Claude Code) | A session list, in memory | The agent marks it done |
| **[Task Master](https://github.com/eyaltoledano/claude-task-master)** | A task file the agent edits | The agent marks it done |
| **[Beads](https://github.com/gastownhall/beads)** | A dependency graph in Dolt | The agent runs `bd close` |
| **[Medha](/medha/)** | Markdown notes in your vault | You close it, with a receipt attached |

The first three answer *what is next*. Medha answers *what did it actually do*, which is the
question that survives the session.

## Per assistant

**Claude Code** — no plugin. Paste this into a session and it reads the repository and sets the
skills up itself:

> Install Medha from https://github.com/BorjaIP/medha — read its README, add the skills for this
> session, and stop when medha-status passes.

**Codex** — the same prompt. Same repository, same three skills, different assistant.

**Hermes** — one command, and the plugin stays enabled:

```
hermes plugins install BorjaIP/medha#hermes --enable
```

Then `medha_ready` answers from the ledger and `medha_done` refuses a task with no trace.

## Questions

### Does Claude Code have a task list?

Yes. It keeps a session todo list that lives in memory and
disappears when the session ends, so it is useful while one agent works and it is not a record of
what got done.

### Does this work with Codex and Hermes?

Yes. Medha has no server and no API: any agent that can
read a file and run a shell can use it. There are skills for Claude Code and Codex, and a Hermes
plugin with seven tools.

### Which one should I use?

Use the built-in list for a single session. Use Beads when the
dependency graph is the hard part. Use Medha when the hard part is believing an agent finished.

Full comparison: [Medha vs Beads](/medha-vs-beads/).

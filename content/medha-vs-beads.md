+++
title = "Medha vs Beads"
slug = "medha-vs-beads"
description = "Both keep a coding agent's work out of a closed terminal. Beads tracks a dependency graph in Dolt; Medha keeps a ledger in Markdown where a task closes only with a receipt."
keywords = ["beads alternative", "issue tracker for ai agents", "task ledger", "claude code task management", "codex", "hermes"]
+++

Beads and Medha solve the same complaint from opposite ends. An agent says it finished, you
close the terminal, and the next session knows nothing. Beads keeps the plan for the agent.
Medha keeps the proof for you.

| | Beads | Medha |
|---|---|---|
| Where the work lives | A Dolt database inside the repository | Markdown notes in your vault |
| What it optimises | A dependency graph an agent can walk | A task that closes with a receipt |
| A task is done when | The agent runs `bd close` | You close it, after a run, a commit and a trace |
| Reading it | `bd` CLI, MCP | Obsidian, or any text editor |
| Install | One script, then `bd init` in the repo | `pipx` from the repository, one command |

**Choose Beads** if you want the agent to plan its own queue: blockers, ready work, hundreds of
units across machines.

**Choose Medha** if the question you keep asking is not *what is next* but *what did it actually
do*. The ledger refuses to close a task whose commit trailer, verify script or `touch::` list does
not match, so "done" has a file behind it.

Both are open source. [Medha](/medha/) is MIT, one Markdown file per project, no service and no
database. [Beads](https://github.com/gastownhall/beads) is the better tool when the dependency
graph is the product.

If you are deciding between several, the [task management hub](/claude-code-task-management/)
lines them up side by side.

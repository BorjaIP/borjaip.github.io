---
title: Medha
slug: medha
type: product
product: medha
category: "a task ledger for coding agents"
description: "Medha keeps a task ledger as plain Markdown in your vault. A task cannot close without a run, a commit and a link to the evidence, so every agent that says it finished has to show it. No service, no database."
tagline: "Done is not a claim. It is a receipt."
lead: "Medha keeps a task ledger as plain Markdown in your vault. A task cannot close without a run, a commit and a link to the evidence, so every agent that says it finished has to show it. No service, no database."
keywords: [obsidian, markdown, task-management, ai-agents, agent-orchestration, agentic-workflow, human-in-the-loop, claude-code, codex, hermes, traceability, local-first]
note: "A task does not close on the agent's word, the same way nobody is hired on one."
image: "/images/products/medha-hero"
repo: "https://github.com/BorjaIP/medha"
license: "https://opensource.org/licenses/MIT"
faq:
  - q: "What is a task ledger?"
    a: "A file where each task carries what was asked, the run it belongs to and a trace to the evidence. Entries are not rewritten: a task is open or closed, and closing needs the proof."
  - q: "Does it work with Claude Code, Codex and Hermes?"
    a: "Yes. There is no server and no API: any agent that can read a file and run a shell can use it. Skills for Claude Code and Codex, a plugin for Hermes."
  - q: "Where do the tasks live?"
    a: "In your Obsidian vault, one folder per project: `project.md` is the ledger, `logs/` keeps the receipts and `notes/` the durable knowledge. No database, no port."
  - q: "Is it free?"
    a: "Yes. MIT licence, installed from the repository with pipx. Nothing to pay and nothing to host."
pick:
  - name: "Hermes"
    icon: "hermes"
    caption: "The command"
    desc: "The plugin the agent calls the ledger with: seven tools, the same notes, nothing else on disk."
    code: "hermes plugins install BorjaIP/medha#hermes --enable"
    steps:
      - "Run the command. Hermes installs the plugin and leaves it enabled."
      - "Start a new session: one already open keeps the tools it loaded."
      - "Ask it what it can pick up. `medha_ready` answers from the ledger, and `medha_done` refuses a task with no trace."
  - name: "Claude Code"
    icon: "anthropic"
    caption: "Paste this prompt"
    desc: "No plugin to install. The session reads the repository and sets the skills up itself."
    code: "Install Medha from https://github.com/BorjaIP/medha — read its README, add the skills for this session, and stop when medha-status passes."
    steps:
      - "Paste the prompt into a session and let it work through the README."
      - "Open a new session: a running one keeps the skills it loaded."
      - "Start with `/medha-init`, then `/medha-run`, and read the receipt before `/medha-done`."
  - name: "Codex"
    icon: "openai"
    caption: "Paste this prompt"
    desc: "The same prompt. Same repository, same three skills, different assistant."
    code: "Install Medha from https://github.com/BorjaIP/medha — read its README, add the skills for this session, and stop when medha-status passes."
    steps:
      - "Paste the prompt. The installer targets Codex instead of Claude Code."
      - "Open a new session so it reads the skills it just got."
      - "The three skills are the same: init, run and done."
  - name: "Grok Bot"
    icon: "x"
    caption: "Paste this prompt"
    desc: "Medha needs no plugin here: an agent that can read a file and run a shell is enough."
    code: "Install Medha from https://github.com/BorjaIP/medha — read its README, add the skills for this session, and stop when medha-status passes."
    steps:
      - "Paste the prompt. There is nothing to install beforehand."
      - "Start a new chat so the tools it just wrote are loaded."
      - "Ask for `medha-status` first: it exits non-zero when a project note cannot be read."

dashboard:
  label: "The dashboard, for you"
  name: "Obsidian"
  icon: "obsidian"
  desc: "Medha is in the community plugin store. Nothing to paste and nothing to run: the board reads the notes in your vault and writes exactly one thing, the Add task button."
  steps:
    - "Settings → Community plugins → Browse."
    - "Search for Medha, then choose Install and Enable."
    - "Open the board from the ribbon, or run its command from the palette."
    - "It shows the projects in the vault that already holds `medha/`. Nothing else changes on disk."

steps:
  - title: "Install it"
    desc: "One command, standard library only. Straight from the repository."
    code: "pipx install git+https://github.com/BorjaIP/medha"
  - title: "Create the ledger"
    desc: "The first run writes its config and medha/<project>/project.md inside the vault you point at."
    code: "medha init atlas --vault ~/pkm/pkm"
  - title: "Ask, then start"
    desc: "A task is a line with an owner and a status. Add prints the slug that start moves to in-progress."
    code: "medha add \"ship the board\" --project atlas"
  - title: "Close with a receipt"
    desc: "Done refuses to run without a trace. That is why the ledger cannot inflate itself."
    code: "medha done ship-the-board --project atlas --trace \"PR #12(https://github.com/BorjaIP/medha/pull/12)\""
features:
  - title: "A ledger, not a to-do app"
    desc: "Each task keeps its run block: repository, branch, base commit, start and end. The trace points at commits, pull requests and notes."
  - title: "Built for the agentic loop"
    desc: "An afternoon of agent work is ten branches nobody reads. The ledger is the guardrail: agent, branch, base commit, outcome — in one file."
  - title: "Any agent that can read a file"
    desc: "No API, no SDK, no runtime to host. Claude Code, Codex, Hermes, Pi, or anything that reads Markdown."
notfor:
  - "A hosted service. There is no account, no dashboard, no sync."
  - "An orchestrator or a framework. It records the work, it does not run it."
  - "A memory engine. It points at the evidence, it does not hold your context."
---

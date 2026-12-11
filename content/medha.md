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
    a: "A file where each task carries what was asked, the run it belongs to and a trace to the evidence. Entries are not rewritten: a task is open or closed. Closing needs the proof."
  - q: "Does it work with Claude Code, Codex and Hermes?"
    a: "Yes. There is no server and no API: any agent that can read a file and run a shell can use it. Skills for Claude Code and Codex, a plugin for Hermes."
  - q: "Where do the tasks live?"
    a: "In your Obsidian vault, one folder per project: `project.md` is the ledger, `logs/` keeps the receipts and `notes/` the durable knowledge. No database, no port."
  - q: "Is it free?"
    a: "Yes. MIT licence. Nothing to install globally: the plugin one-liner, or clone the repository and build it with `cargo build --release`. Nothing to pay and nothing to host."
pick:
  - name: "Hermes"
    icon: "hermes"
    caption: "The command"
    desc: "The plugin the agent calls the ledger with: seven tools, the same notes, nothing else on disk."
    code: "hermes plugins install medha"
    steps:
      - "Run the command. Hermes installs the plugin and leaves it enabled."
      - "Start a new session: one already open keeps the tools it loaded."
      - "Ask it what it can pick up. `medha_ready` answers from the ledger and `medha_done` refuses a task with no trace."
  - name: "Claude Code"
    icon: "anthropic"
    caption: "The command"
    desc: "The plugin ships as a marketplace entry. Nine skills and nothing running in the background."
    code: "/plugin install medha --marketplace BorjaIP/medha"
    steps:
      - "Run it from a session. The skills land as `/medha-status`, `/medha-add`, `/medha-done` and the rest."
      - "Open a new session: a running one keeps the skills it loaded."
      - "Start with `/medha-init`, then `/medha-run` and read the receipt before `/medha-done`."
  - name: "Codex"
    icon: "openai"
    caption: "Two commands"
    desc: "Same repository, same plugin, read from your shell. Two lines and codex plugin list shows it installed."
    code: "codex plugin marketplace add BorjaIP/medha\ncodex plugin add medha@medha"
    steps:
      - "Run both lines. The second one installs `medha@medha` and leaves it enabled."
      - "Open a new session so it reads the skills it just got."
      - "Codex uses `$` where Claude Code uses `/`: `$medha-status`, `$medha-add`."
  - name: "Grok Bot"
    icon: "grok"
    caption: "Paste this prompt"
    desc: "Medha needs no plugin here: an agent that can read a file and run a shell is enough."
    code: "Install Medha from https://github.com/BorjaIP/medha. Read its README, add the skills for this session and stop when medha-status passes."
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

features:
  - title: "A ledger, not a to-do app"
    desc: "Each task keeps its run block: repository, branch, base commit, start and end. The trace points at commits, pull requests and notes."
  - title: "Built for the agentic loop"
    desc: "An afternoon of agent work is ten branches nobody reads. The ledger is the guardrail: agent, branch, base commit, outcome in one file."
  - title: "Any agent that can read a file"
    desc: "No API, no SDK, no runtime to host. Claude Code, Codex, Hermes, Pi, or anything that reads Markdown."
notfor:
  - "A hosted service. There is no account, no dashboard, no sync."
  - "An orchestrator or a framework. It records the work, it does not run it."
  - "A memory engine. It points at the evidence, it does not hold your context."
---

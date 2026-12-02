+++
title = "PRism, a review queue for the terminal"
date = 2026-05-02
draft = false
description = "Eight hundred pull requests waiting for me is not a reading problem, it is a queue problem. So I built the queue, in the one place where the diff, the tests and the editor already live."
tags = ["prism", "textual", "tui", "github", "code-review"]
categories = ["devlog"]
series = ["Building PRism"]
+++

![PRism](/images/posts/prism-hero.svg)

I opened GitHub last week and the review requests tab said 820. Not a typo: 820 open pull
requests where I'm the requested reviewer. Half of them are other people's terraform and
charts, a good chunk are things I asked for myself and then never went back to, and a few
are the ones that actually matter this week.

At that volume the bottleneck is not reading. I read fast enough. The bottleneck is
deciding: which of these 820 gets the next twenty minutes, and which one can wait until
someone pings me on Slack. Every tool I tried answered the wrong question. GitHub wants me
to open a page. Slack wants me to answer a notification. Both of them take me out of the
terminal, which is where the diff, the tests and the editor already are.

So I built the queue. It's called [PRism](https://github.com/BorjaIP/prism) and it's a TUI:
Python, [Textual](https://textual.textualize.io/), one process, no server, no account.

## The queue

The first screen is the point of the whole thing. Two tabs: **Review Requested**, which is
a GitHub search for the PRs where I'm the reviewer, and **Recently Reviewed**, which is a
local list of what I already opened so I can come back without asking GitHub again.

![The PR browser](/images/posts/prism-browser.webp) *Two tabs, a table with the CI and review state of each PR, and a preview of the body.*

`j` and `k` to move, `enter` to open, `o` to send it to the browser when I need the real
thing. `d` removes something from *my* list without touching GitHub, which matters more
than it sounds: half of triage is deciding what I'm not going to review.

## The workspace

Opening a PR gives four panels: the file tree with a per-file risk mark, the diff, the
conversation, and what Claude makes of the file I'm looking at.

![The review workspace](/images/posts/prism-review.webp) *File tree, diff, thread and the AI read, side by side. `ctrl+m` expands whichever one I need to read properly.*

The diff goes through [`delta`](https://github.com/dandavison/delta) when it's installed, so
it looks like the diffs I already read in my shell. Everything else is keyboard: `p` hides
the comments, `i` hides the AI, `ctrl+o` is a jump mode where each panel gets a letter,
`e` opens the file in `$EDITOR` because sometimes you have to run the thing.

Writing works the same way. `c` opens a composer for a line of the file, `a` approves,
`r` requests changes. Every one of those is a real POST to GitHub, so every one of them is
behind a key and a modal: I have never shipped a review by leaning on the keyboard.

![The comment composer](/images/posts/prism-comment.webp) *The composer knows the file; I pick the line and write.*

## The AI pass

When I select a file, PRism asks Claude for a one-paragraph summary, a risk level and the
concerns worth checking, then puts a small `L`, `M` or `H` next to that file in the tree.
The result is cached per file revision, so walking around a PR costs one call per file, not
one per keystroke.

It runs against the `claude` CLI by default, which means it reuses the login I already have
and I don't have to think about keys. There's an `api` backend if you'd rather pay
Anthropic directly.

I want to be careful about what this is. It's a triage aid, not a reviewer: it reads one
file at a time, it doesn't know what the PR is *for*, and it's been wrong in the ordinary
ways models are wrong. What it does well is tell me where to start on a 40-file PR, which is
exactly the thing I was bad at.

## How it's put together

Four layers and one rule: `services/` talks to GitHub, Claude and the disk and imports no
Textual at all; `components/` renders; `screens/` is the only place that orchestrates; and
the whole render tree is Textual widgets, so a panel never calls another panel, it posts a
message. All network and AI work happens in background workers, so the interface never
freezes while the search API is being slow.

The default theme is the same palette as this site — `#0a0a0a` to sit in a dark terminal,
and the pink is the only thing that's coloured, so it always means "this is interactive".

## What broke when I actually used it

Three things, and all three were invisible to the test suite until I opened a real PR:

- A 39-file PR blew up on fetch, because PyGithub returns `None` for a file's `sha` on some
  responses and my model demanded a string. Any PR with such a file simply could not be
  opened.
- Comments were posted at line 0, because the diff viewer is a `RichLog` and I had never
  implemented a line cursor. GitHub answers that with a 422. The composer now asks for the
  line and pre-fills the first added line of the patch.
- The list table overflowed its panel at 190 columns, so the CI and review columns were
  rendered past the right edge. The two columns you actually triage on.

The lesson is not interesting but it keeps being true: a test that mounts the app is not the
same as a Monday morning with eight hundred PRs.

## What's next

Ranking. Right now the list is sorted by last update, which is the least useful order
imaginable. I want a score I can trust — size, files touched, CI state, how long it's been
waiting, whether I've reviewed in that repository before — and a triage mode where I can
approve, send back or skip without opening the diff at all.

After that, the part that matters for the next year: a headless mode. `prism list --json`
and an MCP server on top of the same services, so an agent can do the first pass over the
queue and I only have to accept or reject the result. The human stays the one who writes the
verdict; the machine does the reading that nobody was ever going to do.

## Try it

```bash
export GITHUB_TOKEN=$(gh auth token)
uv tool install --from git+https://github.com/BorjaIP/prism prism
prism
```

Python 3.12+, `delta` optional for nicer diffs, the `claude` CLI optional for the AI pass.
The source and the full keymap are in [github.com/BorjaIP/prism](https://github.com/BorjaIP/prism).

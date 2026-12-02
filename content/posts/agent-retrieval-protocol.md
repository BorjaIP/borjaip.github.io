+++
title = "Teaching my agents to say 'I don't know'"
date = 2026-12-02
draft = false
description = "How I turned the retrieval rules of my Second Brain into a protocol any agent can run, why the reranker is a filter and not a ranking key, and what 41 labelled questions, 10k notes and 100k notes actually measured."
tags = ["pkm", "retrieval", "agents", "jev", "hermes", "benchmark"]
categories = ["devlog"]
+++

My knowledge base is a folder of Markdown files. 908 notes, a concept registry, a catalog,
a log. For a year the rule I gave every agent working on it was a sentence: *check
the vault before answering*. A sentence in a prompt is a suggestion. Some days it was
followed, some days the model went straight to the web, and the worst days it invented a
fact that the vault would have answered in three lines.

The fix was not a better prompt. It was making the vault answer a question of its own
before the model is allowed to speak: **does the vault cover this?** That answer is now a
command, the command prints a block of text, and every agent I use reads that block. This
post is how it works, and what I measured when I stopped trusting my own intuition about
ranking.

## The failure I wanted to kill

A grep returns nothing for two very different situations. One: the vault has no note on the
topic, and the honest answer is "I don't know, let's look elsewhere". Two: the grep was bad,
the words did not match, and the note is sitting there. Both look identical from the inside
of a context window, and both feel like permission to improvise.

So the protocol starts from the opposite side. Before searching, the agent asks whether the
vault can answer at all. Three possible verdicts and three obligations:

| Verdict | What the agent has to do |
|---|---|
| `covered` | Read the cited note, answer from it, cite its path |
| `partial` | Answer what exists and say explicitly what the vault does not settle |
| `no coverage` | Say the vault does not cover it. Going outside is allowed only deliberately, and must be declared |

The exit code carries the same information, `0 / 2 / 3`, so a script can gate on it. A
non-zero exit is not a failure, it is the verdict.

## One command, one block

Everything is one Python script with no dependencies outside the standard library:

```bash
python3 .claude/scripts/answerable.py --context "what do I have on Kafka?"
```

and it prints exactly this shape:

```
[second-brain] Borja's standing order: ALWAYS consult the Second Brain before ...
Coverage (answerable.py): 0.66 — covered
Jev rerank: jev+local, 3 of 5 kept, answerable 0.94, gate open. Read only the kept notes, in this order.
- private/homelab/domain-and-cloudflare-plan.md (3.3 [jev 0.89, keep]; matched: cloudflare, plan)
- private/homelab/network.md (3.5 [jev 0.07, filtered out]; matched: cloudflare, plan)
Read the note that owns the concept before answering; cite its path.
```

The important design choice is that this block is **the same text for every agent**. Hermes
runs it from a `pre_llm_call` hook and injects the output; Claude Code runs the command
because `AGENTS.md` tells it to; a cron script can pipe it into a prompt. There is no second
implementation to drift. The hook has no formatting logic of its own any more, it calls the
script and injects stdout, and keeps only a degraded fallback for when the script is
missing.

That was the second lesson, and it came free: if two systems format the same contract, they
will disagree within a month. One formatter, many callers.

## Why the words matter more than the vectors

I did not reach for embeddings. What I reached for first was a table.

The vault is written in English, the questions arrive in Spanish. "Calefacción" appears in
no note title because the note is called *Heating*. "Reservas" is not in the gym note either.
A lexical matcher gives the same confidence to a synonym as to a real term, which is to say,
none. So there is a hand-certified registry, `wiki/ontology.md`: one row per concept, the
words a person actually says, the single note that owns the concept, and a date on which a
human confirmed the row.

That table does most of the work that people expect a vector database to do, it costs
nothing to run, and when a question comes back "no coverage" although the vault does contain
it, the fix is one alias, not a better embedding model. `ontology.py` validates the file:
owners must exist, aliases must not collide.

On top of that there is a BM25 index (a plain-file, lock-free build under `wiki/.index`),
fused with the registry hits and title/alias matches through reciprocal rank fusion. Five
candidates come out. That is the list the agent was supposed to read.

## Then I measured the reranker, and it was wrong in an interesting way

I use a small decision model, Jev, for cheap classification everywhere else. Reranking
looked like the obvious job for it: take the five candidates, score them for relevance and
for prompt injection, keep the good ones.

I had never measured it. So before enabling anything I wrote 41 labelled questions, each with
the note that should answer it, and a harness that reports recall@1, recall@5, MRR, how many
notes the agent would read and how many tokens of note text that means.

The first result was embarrassing:

| Variant | recall@1 | recall@5 | notes read | tokens read |
|---|---|---|---|---|
| BM25 only | 0.878 | 0.927 | 4.90 | 9,738 |
| Jev order | 0.463 | 0.927 | 4.78 | 9,682 |
| Jev filter only | 0.659 | 0.683 | 2.17 | 2,500 |
| Filter + pin BM25#1 and Jev#1 | **0.878** | **0.927** | **2.61** | **3,876** |

Letting the reranker order the list **halves recall@1**. The reason is boring once you see
it: a short atomic note (`Kubernetes`, five hundred tokens) never out-scores a long private
note that happens to mention Kubernetes. Relevance scores reward density of content, and my
vault's atomic notes are deliberately thin. The reranker was answering "is this passage about
the topic" and I was reading it as "is this the note I need".

But its judgement as a *filter* is good, and that is where the tokens are. Keeping the
lexical order, dropping what Jev scores below 0.5, and pinning two notes that must never be
discarded — the lexicon's first and Jev's first — gives the same recall as the baseline while
cutting the note text the agent reads by 60 %.

The pins are the part I would not have guessed. Without them, the filter throws away the
correct note whenever Jev scores it 0.49 instead of 0.51, and recall@5 drops from 0.93 to
0.68. Two notes of insurance, and the difference between a toy and something I leave on.

## The metric nobody talks about: how much someone actually reads

Recall is a proxy. What I care about is how much text the model has to read before answering,
because that is the bill and the latency.

On my vault, per question:

- five candidates in, **2.6 notes out**;
- **9,738 → 3,876 tokens** of note text, a 60 % cut;
- Jev costs **$0.00006** and **220 ms** at p50;
- the gate closes on roughly one question in six, and when it closes the answer stops
  pretending.

That last one is the real product. Seven of my forty-one questions were answered by a note
that BM25 ranked first and that had nothing to do with the question — the worst case was
"restaurants with booking verification", where the lexical matcher was *covered 0.80* and
every single candidate was noise. Jev said 0.24, selected nothing, and the gate closed. The
agent then said out loud that the vault does not cover it, which is the only correct answer.

## What happens when the vault grows

A protocol that only works on 900 notes is a hobby. I generated synthetic vaults of 10,000
and 100,000 notes with the same size distribution as mine (median 2.1k characters, mean
3.7k) and measured the same command:

| Corpus | Cold, no index | Index build | Warm, with index | Index query only | Index size |
|---|---|---|---|---|---|
| 908 notes (real) | — | — | 0.76 s | — | 21 MB |
| 10,000 notes | 8.1 s | 10.5 s | 1.13 s | 0.11 s | 41 MB |
| 100,000 notes | 84 s | 115 s | 12.4 s | 0.90 s | 408 MB |

The shape is what matters. Without an index the cost is linear in the corpus and unusable
past a few thousand notes: eighty-four seconds to answer one question. With the index the
same question is under a second at a hundred thousand notes, and the five candidates are
still five.

The warm column at 100k is worth reading twice, because it is not the ranking. Ranking takes
0.90 s; the other 11.5 s is the freshness check — the script hashes every source file to know
whether the index still matches the vault, because a stale index must never decide an answer.
That check is linear by design, and at a hundred thousand notes it becomes the bill. My next
fix is not a faster index, it is a cheaper proof that the index is current.

And the reranker still costs the same 220 ms whether the vault has ten thousand notes or a
hundred thousand, because it only ever sees five passages. That is the argument for filtering
*after* candidate generation rather than scoring the corpus with a model: the expensive part
scales with the corpus, the cheap judgement does not.

## What I got wrong on the way, and what I would tell you

Three things, in order of how much time they cost me.

**One: I put the contract in a vendor folder.** It lived in `.claude/`, which is where Claude
Code looks for skills. Hermes does not read it there, Codex does not read it there, and a
human does not look there either. It now lives in `docs/`, `AGENTS.md` is the entry point that
points at it, and `.claude/` keeps only what a loader requires. Vendor folders hold loaders,
`docs/` holds contracts, scripts hold behaviour. That sentence saved me a rewrite.

**Two: I trusted a threshold I had not measured.** A reranker threshold is a number that
feels principled and is actually a guess until you have labels. Mine are 41 questions and a
harness that exits non-zero when a change makes recall worse. It is not a research setup, it
is twenty minutes of work, and it is the difference between a feature and a decoration.

**Three: I almost shipped the wrong thing because it demoed better.** Ordering by the
reranker *looks* smarter in a demo: the list is visibly reordered, the scores are printed,
everything feels alive. It is also four hundred points of recall worse than doing nothing.
The demo is not the measurement.

## The rule I keep

> A verdict before an answer. A filter before a ranking. A label set before a threshold.

That is the whole protocol, and it fits in one file. If you keep a knowledge base and you let
agents answer from it, the thing worth copying is not my script. It is the contract: make the
system say *no coverage* out loud, and make every agent obey that answer.

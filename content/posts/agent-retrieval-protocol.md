+++
title = "Teaching my agents to say 'I don't know'"
date = 2026-12-02
draft = false
description = "How I turned the retrieval rules of my Second Brain into a contract any agent can run, why the reranker is a filter and not a ranking key and what 41 labelled questions, 10k notes and 100k notes actually measured."
tags = ["pkm", "retrieval", "agents", "jev", "hermes", "benchmark"]
categories = ["devlog"]
+++

My Second Brain is a folder of Markdown files. Over a thousand notes now, plus a concept
registry, a catalog and a log. The oldest note in it is from 2016 and the repository that
publishes it dates from 2023. If you want to see what that looks like from the outside, the
public half lives at [borjaip.com/pkm](https://borjaip.com/pkm/): those are my notes on
infrastructure, data, AI and the tools I keep breaking.

I have tried a fair number of knowledge tools over the years, from Roam to Notion and a long
detour through Apple Notes. I always end up back in Obsidian. Plain files, no database,
everything still readable in ten years with nothing but a text editor. That constraint is
the reason this post exists: when your knowledge is files, retrieval is something you can
build, measure and fix yourself.

For a year the rule I gave every agent working on the vault was a sentence: *check the
vault before answering*. A sentence in a prompt is a suggestion. Some days it was followed. Some days the model went straight to the web. The worst days it
invented a fact that the vault would have answered in three lines.

The fix was not a better prompt. It was making the vault answer a question of its own before
the model is allowed to speak: **does the vault cover this?** That answer is now a command,
the command prints a block of text and every agent I use reads that block.

## The failure I wanted to kill

A grep returns nothing for two very different situations. One: the vault has no note on the
topic and the honest answer is "I don't know, let's look elsewhere". Two: the grep was bad,
the words did not match and the note is sitting there. Both look identical from inside a
context window and both feel like permission to improvise.

So the protocol starts from the opposite side. Before searching, the agent asks whether the
vault can answer at all. Three verdicts and three obligations:

| Verdict | What the agent has to do |
|---|---|
| `covered` | Read the cited note, answer from it, cite its path |
| `partial` | Answer what exists and say explicitly what the vault does not settle |
| `no coverage` | Say the vault does not cover it. Going outside is allowed only deliberately and must be declared |

The exit code carries the same information, `0 / 2 / 3`, so a script can gate on it. A
non-zero exit is not a failure, it is the verdict.

## What a contract means here

I use the word contract in a narrow sense and it is the part of this design I would keep
even if I threw the rest away.

A contract is the **shape of the exchange between the vault and whoever is asking**, written
down once and obeyed by both sides:

- **One command produces it.** `answerable.py --context "<question>"`. No flags required, no
  configuration, no state. If a caller can run a shell it can use the protocol.
- **One block comes out.** A fixed header, a coverage verdict, an optional rerank line,
  then one line per candidate with its path, its score and the terms that matched. The block
  is text on purpose: it survives copy-paste, logs and cron jobs.
- **The block creates obligations.** Each verdict says what the caller must do next. That is
  the part a prompt cannot enforce: the caller is not free to reinterpret `no coverage` as
  "probably fine, guess anyway".
- **The caller never reformats it.** The hook injects the stdout verbatim. If two systems
  format the same contract they will disagree within a month, so there is exactly one
  formatter and many callers.

That last point is the cheapest architectural win in the project. Before, the hook built its
own context block in Python and `answerable.py` built another one for humans. The two
drifted: one printed scores and the other did not, one listed owners and the other listed
paths. Now the hook is fifteen lines that shell out and inject text. Every improvement in
the script reaches every agent at once.

This is what comes out, for a question about the domain plan:

```
[second-brain] Borja's standing order: ALWAYS consult the Second Brain before ...
Coverage (answerable.py): 0.66 — covered
Jev rerank: jev+local, 3 of 5 kept, answerable 0.94, gate open. Read only the kept notes, in this order.
- private/homelab/domain-and-cloudflare-plan.md (3.3 [jev 0.89, keep]; matched: cloudflare, plan)
- private/homelab/network.md (3.5 [jev 0.07, filtered out]; matched: cloudflare, plan)
Read the note that owns the concept before answering; cite its path.
```

The contract file lives at
[docs/retrieval-protocol.md](https://github.com/BorjaIP/pkm/blob/main/docs/retrieval-protocol.md),
outside any vendor folder, because Hermes, Claude Code, Codex and a shell script all read it.

## The retrieval protocol, step by step

The protocol is four decisions in a fixed order and each one is allowed to say "stop".

![From a question to a cited answer: the retrieval protocol](/images/agent-retrieval-flow.svg)

**One, the terms.** The question is normalised the way the vault is: lowercased, accents
folded, Spanish stop-words removed. Nothing clever happens here and that is deliberate.
Every later step depends on these words being the ones a human would actually use.

**Two, the registry.** `wiki/ontology.md` is a hand-written table mapping the words people
say to the note that owns the concept. "Calefacción" points at *Heating*. "Reservas" points
at the gym note. Each row carries the date a human confirmed it and `ontology.py` refuses an
owner that does not exist. This is not semantic search: it is a table I can read, correct
and argue with.

**Three, the index.** BM25 over the whole vault plus a title and alias boost, fused with the
registry hits through reciprocal rank fusion and capped at five candidates. Five is a
deliberate number: it is roughly what fits into a prompt without the model skimming.

**Four, the rerank.** Optional and off by default. A small decision model, Jev, scores each
candidate for relevance and screens the passage for injected instructions. It does not
reorder the list. The next section is the measurement that explains why.

Then the block. `answerable.py` renders the verdict and the paths, the caller injects it and
the model answers with the note open.

The protocol is deliberately not a vector search. When it misses, the fix is one alias in a
table or a wider corpus, both of which a human can review. A bad embedding only gives you a
confident neighbour and I have no way to audit why it was chosen.

## The hook, or why a rule needs a machine

Everything above is a voluntary call and a voluntary call under load is a skipped call. So
the part that makes this real is not the script, it is the hook: Hermes runs the command
before every single turn and injects the block as context, whether the model asked for it or
not.

A hook is just a function the host calls at a known moment. This one is attached to
`pre_llm_call`, which happens after your message arrives and before the model starts
reasoning, so the block is already in the prompt when the answer is planned. I keep the
adapter in the vault repository itself, at
[`integrations/hermes/vault-first-guard/`](https://github.com/BorjaIP/pkm/tree/main/integrations/hermes/vault-first-guard),
with its own README, because an adapter you cannot read is indistinguishable from magic.

Three properties matter in a hook like this. It **fails open**: a missing script, a timeout
or an exception leaves the turn untouched, because coverage is an optimisation and never a
blocker. It **skips** slash commands and one-word messages, so it does not tax a turn that
cannot use it. And it **caches** the answer per question, because a retry should not pay
twice. It never reads file bodies into the prompt, only paths and scores.

Not every agent gets a hook. Claude Code, Codex, a cron job or a shell loop read the same
block because the command is in `AGENTS.md`, which is the file every one of them already
loads. The hook is the part that cannot be skipped, everything else is the part that can.

## Then I measured the reranker and it was wrong in an interesting way

Reranking looked like the obvious job for a small model: take five candidates, score them,
keep the good ones. I had never measured it, so before enabling anything I wrote 41 labelled
questions, each with the note that should answer it, plus a harness reporting recall@1,
recall@5, MRR and how many notes the agent would read.

The first result was embarrassing:

| Variant | recall@1 | recall@5 | notes read | tokens read |
|---|---|---|---|---|
| BM25 only | 0.878 | 0.927 | 4.90 | 9,738 |
| Jev order | 0.463 | 0.927 | 4.78 | 9,682 |
| Jev filter only | 0.659 | 0.683 | 2.17 | 2,500 |
| Filter + pin BM25#1 and Jev#1 | **0.878** | **0.927** | **2.61** | **3,876** |

Letting the reranker order the list **halves recall@1**. The reason is boring once you see
it: a short atomic note of five hundred tokens never out-scores a long private note that
happens to mention Kubernetes. Relevance rewards density and my atomic notes are
deliberately thin. The reranker was answering "is this passage about the topic" and I was
reading it as "is this the note I need".

Its judgement as a **filter** is good though and that is where the tokens are. Keep the
lexical order, drop whatever Jev scores below 0.5 and pin two notes that must never be
discarded: the first from BM25 and the first from Jev. Recall stays at the baseline and the
note text the agent reads falls by 60 %.

The pins are the part I would not have guessed. Without them the filter throws away the
correct note whenever Jev scores it 0.49 instead of 0.51 and recall@5 drops from 0.93 to
0.68. Two notes of insurance are the difference between a toy and something I leave on.

## The number nobody talks about: how much someone actually reads

Recall is a proxy. What I care about is how much text the model has to read before it
answers, because that is the bill and the latency.

On my vault, per question: five candidates in and **2.6 notes out**; **9,738 down to 3,876
tokens** of note text, a 60 % cut; Jev at **$0.00006** and **220 ms** at the median; and the
gate closing on roughly one question in six.

That last one is the real product. Several of my forty-one questions were answered by a note
that BM25 ranked first and that had nothing to do with the question. The worst case was
"restaurants with booking verification", where the lexical matcher reported *covered 0.80*
and every single candidate was noise. Jev scored 0.24, selected nothing and the gate closed.
The agent then said out loud that the vault does not cover it, which is the only correct
answer available.

## What happens when the vault grows

A protocol that only works on nine hundred notes is a hobby. My vault is past a thousand and
it grows fast now: the tracking I built feeds the index with everything I read, every session
and every decision, so the raw number climbs much faster than it used to. I also prune
aggressively, because a model left alone will happily write the same idea five times in
slightly different words and a vault full of paraphrases retrieves worse than a small one.

To see what "much faster" costs, I generated synthetic vaults of 10,000 and 100,000 notes
with the same size distribution as mine (median 2.1k characters, mean 3.8k) and measured the
same command:

| Corpus | Cold, no index | Index build | Warm, with index | Index query only | Index size |
|---|---|---|---|---|---|
| 908 notes (real) | — | — | 0.76 s | — | 21 MB |
| 10,000 notes | 8.1 s | 10.5 s | 1.13 s | 0.11 s | 41 MB |
| 100,000 notes | 84 s | 115 s | 12.4 s | 0.90 s | 408 MB |

The shape is what matters. Without an index the cost is linear in the corpus and unusable
past a few thousand notes: eighty-four seconds to answer one question. With the index the
same question is under a second at a hundred thousand notes and the five candidates are
still five.

The warm column at 100k is worth reading twice, because it is not the ranking. Ranking takes
0.90 s and the other 11.5 s is the freshness check: the script hashes every source file to
know whether the index still matches the vault, because a stale index must never decide an
answer. That check is linear by design and at a hundred thousand notes it becomes the bill.
My next fix is not a faster index, it is a cheaper proof that the index is current.

And the reranker costs the same 220 ms whether the vault has ten thousand notes or a hundred
thousand, because it only ever sees five passages. That is the argument for filtering after
candidate generation instead of scoring the corpus with a model: the expensive part scales
with the corpus and the cheap judgement does not.

## What stays

The script will change. The freshness check is first on the list and the registry grows every
week. What I do not want to give up is the shape of it: a command that answers with a verdict,
one block that nobody reformats and a model that filters candidates instead of ordering them.

The corollary is the boring one. Ten years of notes are worth nothing if the agent reading
them cannot tell "the vault does not know" from "the search missed".

I would not copy my numbers. Five candidates and a threshold of 0.5 are what worked with my
notes: yours are probably shorter, or longer, or written in another language and they will
want another number. Put a verdict in front of your own vault, try it against the questions
you actually ask and keep what survives. That is the whole exercise and it is a lot more
useful than my settings.

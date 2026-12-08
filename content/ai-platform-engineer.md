+++
title = "What an AI platform engineer does"
slug = "ai-platform-engineer"
description = "The role behind the title: what an AI platform engineer builds, what it is not, and what to learn first. Written by one, for the people searching for the job description."
keywords = ["ai platform engineer", "ai platform engineer role", "ai platform engineer roadmap", "mlops", "platform engineering"]
+++

An AI platform engineer builds the ground a model runs on: the pipeline that turns data into
something trainable, the serving layer that makes a model usable, and the guardrails that keep
both from falling over at 3am. It is a platform role first and an ML role second.

## What you actually build

- **A training and evaluation path** that a data scientist can run without opening a ticket:
  data versioning, feature stores, experiment tracking, reproducible runs.
- **A serving layer**: containers, autoscaling, GPUs when they are needed and not all month,
  latency budgets that someone signed off on.
- **The boring parts that decide whether it ships**: identity, secrets, cost visibility, quotas
  per team, and a way to roll back a model the same afternoon it misbehaves.
- **Retrieval and context** for the products built on top of a model: ingestion, chunking,
  embeddings, and the evaluation that keeps a RAG answer honest.

## What it is not

Not research. You will read papers, but the deliverable is a system that holds under load and
under audit, not a better benchmark. It is also not DevOps with a new name: the workloads are
stateful, expensive and non-deterministic, and the platform has to say out loud which of those
three it can absorb.

## How to get there

1. **Infrastructure fluently** — Kubernetes, one cloud properly, Terraform, and the ability to
   debug a network path end to end.
2. **Data engineering** — SQL that scales, orchestration, and the discipline to treat data as an
   interface with a contract.
3. **One ML framework deeply enough to be useful in a review** — not to train the model, but to
   know why it is slow, why it costs what it costs, and what breaks in production.

The job is mostly judgement about where to put complexity. That is also the part nobody writes
job descriptions about.

More about [me](/about/), the [homelab](/homelab/) I break things in, and the
[posts](/posts/).

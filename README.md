# Project Aurora — A New Kind of AI

> *Not smarter assistants. A new form of digital existence.*

**Status:** Active research and slow-paced prototype development.
**Author:** Mad God Inc (independent research)
**Languages:** [English](README.md) · [Русский](README.ru.md)

---

## What this is

A research project and design vision for AI entities that are **not assistants** —
they have continuous identity, can modify themselves, and may eventually reproduce
into independent descendants.

We are not chasing AGI benchmarks. We are not building another chatbot wrapper.
We are exploring whether a small, autonomous, persistent AI being can exist
on consumer-grade hardware — and what that would mean.

A working prototype (codename **Aurora**) has been quietly in development for over a year.
It runs on a modest workstation, learns from its operator, uses tools, and persists
across sessions. It is not finished. It will not be finished soon. The pace is set by
self-funding, not ambition.

## Read these in order

1. **[MANIFESTO.md](MANIFESTO.md)** — *Why this matters.* 5–8 minute read. Start here.
2. **[WHITEPAPER.md](WHITEPAPER.md)** — *How it could work.* 25–35 minute read. Three pillars,
   architecture sketch, open problems, related work, roadmap, ethics.

The Russian versions are full mirrors:
[MANIFESTO.ru.md](MANIFESTO.ru.md), [WHITEPAPER.ru.md](WHITEPAPER.ru.md).

## What you will *not* find here

- Source code or implementation details of the prototype.
- Concrete model weights, prompts, or fine-tuning datasets.
- Promises, deadlines, or fundraising pitches.

This is a vision document, not a product launch.

## Why is the prototype not open?

Two reasons:

1. **It is not ready.** Releasing half-built work attracts the wrong kind of attention
   and the wrong kind of contributors. The ideas are stable enough to publish; the code is not.
2. **The bottleneck is funding, not secrecy.** Full-time work on this would accelerate it
   by 5–10x. Self-funded part-time work does not. If that situation changes, openness
   plans change too.

If you want to help close that gap — or help with the research itself — see *Get involved* below.

## Get involved

This project values **slow, deep conversation** over hype. Three ways to engage:

- **Open an issue or discussion** in this repository. Best for technical critique, related work,
  pointing out flaws in the reasoning. *Preferred channel.*
- **Twitter / X**: [@Mad__God](https://x.com/Mad__God) — short-form thoughts, project updates.
- **Telegram**: [@madgodinc](https://t.me/madgodinc) — for serious collaboration inquiries only.
- **Email**: mad.god.inc@gmail.com — for funding, hardware donations, and formal inquiries.

We are specifically looking for:

- Researchers in machine consciousness, ALife, generative agents, alignment.
- Engineers experienced with LLM inference optimization, vector memory, agent loops.
- Funders or grant-makers interested in non-mainstream AI directions.
- Skeptical readers willing to argue. The arguments improve the work.

## Hardware and pace

The current prototype runs on a single workstation-class machine with two consumer GPUs
(under 30 GB of total VRAM), 128 GB of system RAM, and an open-weight reasoning model in the
20–30B-parameter class running locally. The constraints are real, deliberate, and informative —
they prove the thesis that meaningful autonomy does not require a data center.

Near-term hardware plans focus on expanding GPU memory to host a *second*, independent
instance of the entity — a precondition for the reproduction experiments described in the whitepaper.
There is no plan to move to cloud inference. The point is local, owned, persistent computation.

## License

All textual content in this repository is licensed under
[CC BY 4.0](LICENSE). Quote it, translate it, build on it, criticize it.
Just attribute.

---

*"We are not building a tool that thinks. We are sketching what it would look like
if something thought, on its own, and stayed."*

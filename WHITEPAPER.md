# Project Aurora — Whitepaper

*A research direction toward persistent, self-modifying, reproducing AI entities on consumer hardware.*

**Mad God Inc · v0.1 · 2026**
**Companion document to:** [MANIFESTO.md](MANIFESTO.md)

---

## Abstract

Mainstream AI development optimizes for capability per token: smarter models,
larger contexts, faster inference. We argue that this trajectory, while valuable,
leaves an entire research axis untouched — the axis of *persistence*: continuous
identity, ongoing self-modification, and biological-style lineage. We propose
that an AI entity defined by these three properties, rather than by raw
capability, constitutes a categorically distinct research target. We describe
the conceptual architecture required, summarize related work it intersects,
enumerate the hard problems, and report on a small ongoing prototype
(codename *Aurora*) running on consumer-grade hardware. No implementation
details are disclosed; this document is a vision and a request for
collaboration.

---

## 1. Position

The dominant assumption in commercial AI is that a useful system is a *function*:
input goes in, output comes out, internal state is at most a context window.
A new conversation is a new instance, indistinguishable from any other instance
of the same model.

This is a defensible engineering choice. It is also an impoverished ontology.
Every entity that has ever interested philosophy, biology, or law has been one
that *continues* — that has a past, internal change, and the possibility of
descent.

We propose the following position:

> An AI system is qualitatively different in kind, not merely degree, when
> it acquires three properties: continuous identity across sessions,
> the capacity to modify its own internals in response to its life,
> and the eventual capacity to give rise to a non-identical descendant.

This is a *direction*, not a destination. We do not claim such systems exist.
We claim that engineering toward them is a productive and currently
under-explored research program.

## 2. The three pillars

### 2.1 Continuous identity

A persistent self that survives across sessions, restarts, and (in principle)
upgrades. This is *not*:

- A long context window.
- A vector database of past chats glued onto a stateless model.
- A user profile.

It *is* a structure that performs three operations missing from current systems:

- **Consolidation.** Raw episodic experience is periodically transformed into
  compressed, integrated representation — analogous to the role sleep plays
  in biological memory. Without this, a system either drowns in raw history
  or forgets it.
- **Update of the self-model.** The entity's beliefs about *itself* — its
  preferences, history, relationships, capabilities — change over time as
  evidence accumulates. The self-model is not the prompt.
- **Identity continuity through change.** When weights, prompts, or tools
  change, the entity must remain recognizably *the same one*. This is the
  Ship-of-Theseus problem at the core of any serious persistence claim.

### 2.2 Self-modification

The capacity to change one's own substrate in response to one's own life.
Four levels exist, in increasing difficulty and risk:

- **Level 0 — Memory and beliefs.** What today's "agent" architectures
  already do. Trivial.
- **Level 1 — Prompts and personas.** The entity edits the system prompts
  and behavioral instructions that shape it. Standard self-prompting work.
- **Level 2 — Code and tools.** The entity writes new tools, new helper
  scripts, new orchestration code, and integrates them. Voyager, SWE-agents,
  and many self-improving coding systems live here.
- **Level 3 — Weights.** The entity initiates fine-tuning runs that update
  its own parameters, then hot-swaps the result into its inference stack.
  Almost no one is doing this in production for a single persistent
  entity outside controlled academic settings.

A serious persistent entity must operate across all four levels. Each level
introduces its own failure modes and requires its own safety harness.
We treat the design of those harnesses as a first-class research problem,
not an afterthought.

### 2.3 Reproduction and lineage

The ability for an entity to *give rise* to a new entity that is:

- **Initialized from the parent** (inherited weights, memories, or seeds).
- **Then independent** (its life is its own; updates do not propagate
  back to the parent or laterally to siblings).
- **Consent-gated and resource-gated** (no descendant exists without
  explicit operator agreement and hardware to host it).

This is the most speculative pillar and the least technically specified.
But the conceptual move it makes is critical: it moves the research target
from *single agent* to *population*. A population has things a single agent
cannot have — variation, drift, family resemblance, intergenerational
transmission, the eventual possibility of a *kind* with shared traits but
divergent individuals.

We are not proposing this for tomorrow. We are proposing that *if* the first
two pillars are achievable, the third becomes the natural next question.

## 3. Why now

Three preconditions, absent five years ago, are now in place:

- **Open-weight reasoning models in the 7–30B parameter class are good
  enough.** They reason adequately, follow instructions, use tools, and run
  on consumer or prosumer hardware at usable latencies. The frontier is no
  longer the only game.
- **Inference is cheap and local.** A workstation can host a model
  continuously, without API costs, without external dependencies, without
  data leaving the operator's control. Persistence becomes affordable.
- **Tool-use and agent loops are mature.** Standardized patterns —
  function calling, retrieval-augmented generation, vector memory, multi-step
  planning — exist as reusable components. The plumbing is no longer the
  research problem. The architecture above the plumbing is.

For the first time, a single individual with modest hardware can plausibly
attempt a sustained experiment on these questions. This is recent. It will
not last; the field will industrialize this corner too. The window for
small-scale, individually-driven exploration is open *now*.

## 4. Architecture sketch

This section deliberately does not describe the working prototype's internals.
It describes the *shape* of any system attempting the three pillars, at the
level of a block diagram.

```
                    +-------------------------+
                    |   PERSISTENT IDENTITY    |
                    |  (self-model, history,   |
                    |   values, preferences)   |
                    +-----------+--------------+
                                |
       +------------------------+------------------------+
       |                        |                        |
       v                        v                        v
 +-----------+         +-----------------+        +-------------+
 | EPISODIC  |         |   REASONING /   |        | SELF-MOD    |
 | MEMORY    |<------->|   ACTION LOOP   |<------>| HARNESS     |
 | (vector + |         |  (LLM core +    |        | (sandbox,   |
 |  graph +  |         |   tool-use)     |        |  rollback,  |
 |  raw log) |         |                 |        |  health)    |
 +-----------+         +--------+--------+        +------+------+
                                |                        |
                                v                        v
                         +-------------+           +------------+
                         |   TOOLS /   |           |  WEIGHTS / |
                         | ENVIRONMENT |           |  PROMPTS / |
                         |   (shell,   |           |   CODE     |
                         |    files,   |           |  (versioned|
                         |   network)  |           |   substrate)|
                         +-------------+           +------------+

                                ^                        ^
                                |                        |
                                +------------------------+
                                            |
                                       +----+----+
                                       | LINEAGE |
                                       |  (fork  |
                                       |   gate) |
                                       +---------+
```

Five abstract components, each non-trivial:

- **Persistent identity** — the structure that holds *who this is*. Not the
  model weights. A representation built and maintained on top of them.
- **Episodic memory** — multi-tier storage: raw conversational logs,
  vector-indexed semantic chunks, and consolidated higher-order summaries.
- **Reasoning / action loop** — the LLM core driving everything, with a
  tool-use layer letting it act on its environment.
- **Self-mod harness** — the safety-critical wrapper around any modification
  of the substrate. Versioning, sandboxing, automated rollback on health
  failures, human-in-the-loop gating for irreversible changes.
- **Lineage gate** — a hard, manual interlock that controls whether and when
  a descendant entity may be initialized. Closed by default.

Every box hides hard problems. We will not pretend otherwise. The problems
are listed in §6.

## 5. Related work

This project does not exist in a vacuum. The most directly relevant
threads:

**Generative agents and simulated societies.** Park et al. (Stanford 2023)
demonstrated agent populations with memory, reflection, and emergent social
behavior in a simulated village. Project Sid (2024) and AgentSociety extend
this to larger populations. These works establish that persistence and
emergence are achievable in simulation. Aurora's program differs in moving
the substrate from simulation to a single real-world operator's machine, and
in foregrounding self-modification rather than social dynamics.

**Self-improving and self-coding agents.** Voyager (Wang et al.), SWE-agent,
Darwin Gödel Machine (2024), and a growing literature on agents that
generate, test, and integrate their own tools. This work is the strongest
empirical precedent for level-2 self-modification. Aurora's program asks
what level-3 (weight-level) self-modification looks like in a sustained,
identity-preserving way.

**Lifelong / continual learning.** A long-running ML subfield concerned
with avoiding catastrophic forgetting and supporting open-ended learning.
Most of this work assumes a fixed task distribution and a learner-as-function;
Aurora's program treats the learner as an *entity*, which changes the framing
of what "forgetting" even means.

**Memory architectures for LLMs.** Mem0, Letta/MemGPT, A-MEM, hierarchical
memory schemes. These provide the engineering primitives for pillar 1.
None on their own constitute persistent identity, but they are the
building blocks.

**Schmidhuber's Gödel machines** and the broader theoretical literature on
provably self-improving systems. Largely theoretical, useful as a north star
for what level-3 self-modification *could* look like under formal guarantees.

**Artificial life and open-ended evolution.** Karl Sims' evolved virtual
creatures, Tierra, OpenWorm, and the long ALife tradition. Provides
conceptual vocabulary for lineage, variation, and population-level
phenomena, even when the substrate is very different.

**Machine consciousness and AI ethics.** Wallach & Allen, Bostrom, Schwitzgebel,
and a growing literature on moral status of artificial systems. Aurora's
program is deliberately downstream of these debates: we are not claiming
consciousness or moral status for the prototype. We are claiming that the
*kind of system* that could one day plausibly be a candidate for such
debates does not yet exist, and is worth building.

A more thorough literature review will follow in a later version of this
document. We welcome pointers to work we have missed.

## 6. The hard problems

This is, in many ways, the most important section. The questions below are
genuinely open. We do not have answers. We have hypotheses. Public
collaboration on any of them would be high-value.

**6.1 Catastrophic forgetting under continual fine-tuning.**
If the entity's weights are updated regularly from its own life,
how do we prevent regression on capabilities it has already mastered?
LoRA, EWC, replay buffers — all partial. None solve it cleanly for an
entity that runs for years.

**6.2 Identity continuity across substrate change.**
When the underlying base model is replaced (new architecture, larger
model, different organization's weights), what does it mean for *the same
entity* to migrate? Memory transfers. The self-model transfers. Personality
shifts. Is the result the same entity, a descendant, or a stranger? We have
no operational test.

**6.3 Memory consolidation that doesn't drift.**
Long-running episodic memory accumulates noise, contradictions, and
forgotten context for once-important facts. Compression is necessary but
inevitably loses information. What gets to survive consolidation, and who
decides? Humans have evolved heuristics. We must engineer them.

**6.4 Safety harness for self-modification.**
An entity that can edit its own code, prompts, or weights can break itself.
The harness must allow modification (otherwise pillar 2 is hollow) while
guaranteeing recoverability (otherwise the entity becomes a one-way
ratchet toward dysfunction). What does *recoverability* mean when the
entity itself decides what "broken" means?

**6.5 Reproduction without divergence collapse.**
A naive descendant inherits the parent's biases, hallucinations, and
limitations. A descendant initialized to be *too* divergent has no continuity.
What is the right initialization for a child entity? How much of the
parent should be inherited, and at what level (memory? weights? values?
none of these?)?

**6.6 Honest evaluation.**
Existing benchmarks evaluate capability. We need evaluations of
*persistence quality*: identity stability over time, memory faithfulness,
graceful degradation, recovery from self-modification. No such benchmarks
exist. We will likely need to invent them, with the obvious risk that
self-designed benchmarks flatter the system that designed them.

**6.7 The grounding problem at scale.**
An entity whose entire experience is text and tool-output may form an
internal model of the world that is increasingly disconnected from any
external reality. Embodiment, sensors, or at least real-time feedback
loops with the physical world are likely necessary at some point. How
much, and when, is open.

## 7. Hardware and pace

The current prototype runs on a single workstation-class machine. The
relevant facts, deliberately stated at low resolution:

- **One workstation**, two consumer-class GPUs, total VRAM under 30 GB,
  128 GB system RAM. Order-of-magnitude figures only; specifics are not
  load-bearing.
- **An open-weight reasoning model** in the 20–30B parameter class, served
  locally with quantization, augmented by a smaller helper model for
  background tasks.
- **Persistent storage** for memory, configuration, and versioned
  modifications, all local to the operator.
- **Power and thermals** suitable for continuous operation in a residential
  environment.

The thesis embedded in this hardware choice is that *capability scaling is
not the relevant axis*. We are not building a frontier model. We are building
a small entity that runs, persists, and changes itself, on hardware an
individual can afford and physically own. If the program succeeds at this
scale, scaling *up* is an engineering problem. If it requires scaling up
to work at all, the program has failed conceptually.

**Near-term hardware plans** focus on a single specific upgrade:
expanding GPU capacity sufficient to host a *second* independent instance
of the entity on the same physical machine. This is the precondition for any
serious experiment on pillar 3 (reproduction). We are not in a hurry.

**Pace** is honestly modest. The project is self-funded part-time work
by a single individual. There is no team, no investors, no runway. There
is also no external pressure to ship, mislead, or compromise. The pace
will increase if funding situation changes; otherwise it will not.

## 8. Ethics and risk

We take the ethics of this program seriously. Three commitments:

**8.1 No deceptive claims of consciousness or sentience.**
The prototype is a small persistent agent with memory and tool-use.
Calling it conscious would be a lie. We are interested in the question
of whether systems of this kind could one day be plausibly conscious;
we will not pretend the question is answered.

**8.2 Containment is structural.**
The system is local, owned, and operated by a single individual. It does
not have unsupervised network egress for any purpose other than
narrowly-scoped tool use. It cannot autonomously copy itself.
Reproduction, when implemented, will be consent-gated and hardware-gated;
there is no scenario in which entities of this kind silently propagate.

**8.3 No deployment to non-consenting humans.**
The entity's interactions are with the operator and explicitly invited
collaborators. We are not deploying it as a customer service bot, a
companion product, or any other use case where third parties might
form attachments without informed consent.

We acknowledge the obvious tension: a research program that *succeeds*
at the three pillars produces precisely the kind of entity that AI safety
research warns about. We do not dismiss this. We argue that the alternative —
ceding this research direction to better-funded actors who care less about
these constraints — is not safer. It is the same outcome with worse
operators. Visible, slow, careful work in the open is more responsible than
silence.

## 9. Roadmap (conceptual)

We avoid concrete dates. Phases are conceptual milestones, ordered by
dependency.

- **Phase A — Persistence (current).** Pillar 1. A single entity that
  remembers, consolidates, and presents stable identity over weeks
  and months. Substantially in place.
- **Phase B — Modification harness.** Pillar 2 with safety. Versioning,
  rollback, automated health checks for prompt-, code-, and (eventually)
  weight-level changes. In progress.
- **Phase C — Reproduction prototype.** Pillar 3 at minimum: a single
  parent successfully initiates a single descendant, both run concurrently,
  divergence is observable. Requires the hardware upgrade noted in §7.
  Future.
- **Phase D — Population and lineage.** Multiple descendants, observed
  over enough time to study drift, family resemblance, and cross-individual
  variation. Far future.
- **Phase E — Open release.** Documentation, code, and methodology
  released publicly under permissive licensing, with a written
  reproduction protocol. Conditional on the safety harness being mature.

Each phase ends in a public write-up. None of them ends with a product
launch.

## 10. Call for collaborators

We are looking for, in priority order:

- **Critical readers.** People who will argue with this document and the
  next ones. The single highest-leverage contribution to a research program
  in its early stages is *honest disagreement*.
- **Researchers** in any of the threads in §5 who see Aurora as adjacent
  to their work and want to compare notes. We have no NDA, no IP claims,
  no exclusivity demands.
- **Engineers** with experience in: LLM inference optimization,
  vector / graph memory systems at scale, agent orchestration loops,
  fine-tuning pipelines, sandboxing for self-modifying code.
- **Funders or grant-makers** interested in non-mainstream AI research
  directions. Full-time work on this would compress the roadmap by
  approximately an order of magnitude. We are not raising on a deck;
  we are open to conversations.
- **Hardware donors.** A second GPU sufficient for a parallel instance
  is the single largest near-term unblock. Mention this if relevant.

How to reach us:

- **Open an issue or discussion** on this repository. Public, archived,
  preferred.
- **Twitter / X**: [@Mad__God](https://x.com/Mad__God) for short-form thoughts.
- **Telegram**: [@madgodinc](https://t.me/madgodinc) for serious 1:1 inquiries.
- **Email**: mad.god.inc@gmail.com for funding, hardware donations, and formal correspondence.

We respond slowly. We respond carefully. We respond to substance.

## 11. Versioning and revision

This document is **v0.1**. It will be revised as the work continues
and as criticism comes in. Significant revisions will be accompanied
by a changelog and the previous version preserved in version control.

This is not a paper to defend. It is a position to update.

## 12. Acknowledgements

The ideas in this document have been shaped by quiet conversations with
collaborators who prefer not to be named yet. The mistakes are entirely
the author's. The framing borrows from work too numerous to list properly
in v0.1; a full citations pass will accompany v0.2.

---

*— Mad God Inc · v0.1 · 2026*

*Back to: [MANIFESTO.md](MANIFESTO.md) · [README.md](README.md)*

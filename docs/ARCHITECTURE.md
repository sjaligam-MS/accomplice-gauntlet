# Architecture

A deeper look at how **Accomplice &amp; Gauntlet** is put together. This document
describes design and behaviour only — no implementation is included.

## Design principles

1. **Diverge before you converge.** Ideation and critique are different cognitive
   jobs and are handled by different agents, in that order.
2. **Enforce the boundary structurally.** The separation isn't a guideline — the
   two agents produce different, non-overlapping output types, so neither can do
   the other's job even by accident.
3. **Ground everything in evidence.** Both agents reason over a curated,
   provenance-tracked memory rather than free-associating.
4. **Stay domain-agnostic.** The agents know nothing about any specific product;
   all product knowledge arrives through a uniform memory contract.
5. **Offline-first, model-pluggable.** The full pipeline runs deterministically
   with no network; a real model backend can be plugged in for higher-quality
   generation without touching the rest of the system.

## The pipeline

```mermaid
flowchart TD
    Idea["PM one-liner / idea"] --> Acc

    subgraph Accomplice["ACCOMPLICE — diverge"]
      Acc["Widen the idea"]
      Acc -->|single-shot| Personas["Fan out creative personas"]
      Acc -->|conversational| Moves["Select moves per turn<br/>reframe · widen · ground · converge"]
    end

    Mem[("PM Memory<br/>signals · history · precedent")] -.grounds.-> Accomplice

    Personas --> Intent
    Moves --> Intent["Intent<br/>outcome · audience · jobs · metrics · framings<br/><b>constraints = []</b>"]

    Intent --> Gaunt

    subgraph Gauntlet["GAUNTLET — converge"]
      Gaunt["Fan out across adversarial lenses"]
    end

    Risk[("Risk-side context<br/>incidents · policy · cost · SLA")] -.grounds.-> Gauntlet

    Gaunt --> Findings["Findings (severity)<br/>+ cross-lens conflicts + themes"]
    Findings --> Hard["HARDENER — synthesize"]
    Hard --> Spec["Backlog-ready spec<br/>go / hold / no-go"]
```

## The two agents, side by side

|  | **Accomplice** | **Gauntlet** |
|---|---|---|
| Direction | Divergent | Convergent |
| Unit of work | A **move** / persona | A **lens** |
| Output type | `Expansion` | `Finding` (+ `verdict`) |
| Can raise a risk? | **No** — structurally impossible | Yes — the only side that can |
| Can add scope/ideas? | Yes | **No** |
| Grounding | Opportunity-side (segments, surfaces, precedents) | Risk-side (incidents, cost, policy, SLA) |
| Ends in | An **Intent** (constraints = []) | A **verdict** (blocker / flag / pass) |

## Conversational moves

The conversational Accomplice chooses, each turn, a small set of moves rather
than always running a fixed roster. Moves are organized into four families:

- **Reframe** — challenge how the idea is framed (problem reframer, assumption
  surfacer, intent clarifier).
- **Widen** — expand who and what it's for (segment, jobs-to-be-done, value,
  GTM/pricing, support &amp; CX, competitive, amplify, invert).
- **Ground** — anchor to evidence (signal miner, history recall, precedent).
- **Converge** — organize the material (cluster, synthesize).

A selector decides which moves a turn needs based on the conversation so far and
what the PM just said, then the chosen moves run and their expansions are
accumulated into a running session state. At any point the session can be
**crystallized** into an Intent — reusing the exact same synthesis path as the
single-shot mode, so both modes agree.

Two guardrails keep the conversational agent on the divergent side of the line:

- Moves only ever produce **expansions** — never findings, severities, or
  verdicts.
- "History recall" *surfaces* previously-rejected directions (so the PM knows
  the terrain) but never **blocks** them — deciding is the Gauntlet's job, not
  the Accomplice's.

## The memory layer

PM Memory is a small, structured set of facets (signals, history, customers,
feasibility, and so on). It is produced by federating several upstream sources
through one provider contract:

```mermaid
flowchart LR
    S1["Meeting-intelligence source"] --> Fed
    S2["Signal-clustering source"] --> Fed
    S3["Org-knowledge source"] --> Fed
    S4["Incident source"] --> Fed
    S5["Telemetry source"] --> Fed
    S6["Service-catalog source"] --> Fed
    Fed["Federation + classification<br/>(facet + provenance + quality grade)"] --> Mem[("PM Memory")]
    Mem --> A["Accomplice"]
    Mem --> G["Gauntlet"]
```

Every contribution is classified onto a facet, tagged **verified** or
**inferred**, and graded for quality before it reaches an agent. This keeps both
ideation and critique grounded in attributable evidence.

## Extensibility

- **Model backend** is pluggable behind a single, minimal interface — the
  pipeline runs fully offline with a deterministic stand-in, or against a real
  model for production-quality generation.
- **New sources** join the memory layer by implementing the same provider
  contract — no agent code changes.
- **New lenses / moves** are additive — each is a self-contained persona with
  its own grounding, so the roster grows without touching the orchestrators.

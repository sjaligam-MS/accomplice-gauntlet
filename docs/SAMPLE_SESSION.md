# Sample session (illustrative)

> This is an **illustrative** walkthrough to show the shape and quality of the
> system's output. Values are representative, not a live capture, and use a
> generic example idea with no real product or customer data.

## The idea

> *"Let workspace admins see which shared documents are going stale."*

---

## Stage 1 — Accomplice (conversational)

**PM:** Let workspace admins see which shared documents are going stale.

**Accomplice** *(moves: problem reframer, signal miner)*
> A useful reframe: the underlying job isn't "see stale docs" — it's *"keep a
> shared workspace trustworthy so people rely on the right version."* Staleness
> is one signal of that; ownership gaps and orphaned docs are others.
> From memory, admins already ask for "who owns this?" more than "is this old?" —
> worth widening past age alone.
>
> *Want me to try next: segment finder, jobs-to-be-done?*

**PM:** Yes, and who else besides admins cares.

**Accomplice** *(moves: segment, jobs-to-be-done, value)*
> **Segments beyond admins:** team leads auditing their space; new joiners trying
> to find the *canonical* doc; compliance owners who need retention hygiene.
> **Jobs:** "trust that what I open is current," "reclaim space without deleting
> something load-bearing," "hand off ownership when someone leaves."
> **Value angle:** the win isn't tidiness — it's *reduced time-to-trust* for
> everyone downstream of a shared space.
>
> *Want me to try next: competitive differentiator, amplify?*

**PM:** Wrap it up.

**Accomplice** → crystallizes an **Intent**:

```yaml
title: Workspace freshness & trust
outcome: >-
  Give workspace admins and team leads a clear view of which shared documents are
  losing trust — stale, orphaned, or unowned — so they can keep the space
  reliable without risky bulk deletion.
audience: Workspace admins, team leads, compliance owners, and new joiners.
jobs_to_be_done:
  - Trust that an opened document is the current, canonical version.
  - Reclaim space and reduce clutter without removing load-bearing content.
  - Reassign ownership cleanly when a document is orphaned.
success_metrics:
  - Reduction in "which version is right?" support questions.
  - Share of shared docs with a known, active owner.
constraints: []          # ← the Accomplice never adds constraints
assumptions: []
```

Note `constraints: []` — the ideation stage adds *possibilities only*. Deciding
what's hard or risky is the next agent's job.

---

## Stage 2 — Gauntlet (adversarial)

The Intent is fanned out across the review lenses. Each returns structured
findings; here is a condensed view:

| Lens | Verdict | Representative finding |
|---|---|---|
| Data &amp; telemetry | **blocker** | "Staleness" is undefined — needs a measurable signal (last-edit, last-open, owner-active) before a spec can be written. |
| Compliance &amp; security | **blocker** | Surfacing document metadata to admins crosses access boundaries; needs a permission model. |
| Responsible use | flag | Auto-flagging "stale" risks penalizing rarely-but-critically used docs. |
| Reliability &amp; operability | flag | Scanning large workspaces needs a bounded, incremental job, not a full sweep. |
| Customer &amp; field signals | pass | Strong pull from admin feedback; demand is real. |

**Cross-lens conflict surfaced:** *measurement* — Customer signals say "ship a
simple age indicator" (flag) while Data &amp; telemetry says "no shippable
definition yet" (blocker). A human decides.

---

## Stage 3 — Hardener (decision)

```
RECOMMENDATION: HOLD — needs revision

Must resolve before the spec is written:
  1. Define "staleness" as a concrete, measurable signal.
  2. Specify the permission model for exposing document metadata.

Cross-lens conflicts needing a human call:
  • measurement — simple age indicator vs. no shippable definition yet

Strongest support:
  • Real, repeated demand from admins and team leads.
```

The result is an **auditable** decision: every blocker has a named lens behind
it, every idea in the Intent has a named move behind it, and the PM gets a
clear, evidence-grounded "here's what to nail down before building."

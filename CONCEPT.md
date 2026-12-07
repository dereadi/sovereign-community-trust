# Concept (v0, unfinished) — separate the trust model from the crypto

**Design rule #1: keep the two layers apart.** Cryptographic claims and trust-model claims get conflated
constantly, and that's how people get hurt. We state them separately and never let one borrow the other's
credibility.

## Layer A — Cryptography (studied, off-the-shelf, not our invention)
- Identities as **W3C DIDs**; attestations as **Verifiable Credentials**.
- Keys as **hybrid / composite post-quantum certificates** (classical + PQ), for defense-in-depth against a
  single algorithm falling — the standardized answer to the 2026 AI/quantum-cryptanalysis environment.
- **No novel primitive.** If a contributor proposes one, it is a question for IETF/IACR review, labelled
  "critique this," never shipped as "more secure."

## Layer B — Governance / sovereignty (the open question — help here)
The part we think *might* be a contribution, stated as questions, not answers:
- **Relationship-tiered presentation:** can someone present differently to a known contact vs a stranger,
  without the two being linkable (privacy), and without a central party brokering it?
- **Community attestation:** how does a community vouch for a stranger — a quorum of members? a rotating
  council? — so trust can cross from "known" to "unknown" *through the community* rather than a CA?
- **Sovereignty:** the community owns the governance rules and can fork them; no vendor, no lock-in.
- **Anti-surveillance:** the same data that lets a community vouch must not become a graph that deanonymizes
  its members. This is the hardest constraint and the one most likely to sink a naive design.

## What we are NOT claiming
We are **not** claiming this is more secure than existing systems, or that it's novel, or that it works.
It's a sketch. The honest outcome might be "this is just SSI with extra steps" — and if so, we want to learn
that fast and cheaply.

## Where this could go (aspirational — feasibility varies, help us grade it)
A motivating application, NOT a capability claim. At a dense event (a stadium, a concert), the trust model's
anonymity layer could enable a transient, participatory crowd fabric. Three ideas on a **feasibility gradient**:
- **Grounded:** phones passing data **peer-to-peer** (mesh) to offload jammed local cell towers. Real today.
- **Real kernel, hard at scale:** **anonymous shard-carrying / collective sensing** across tens of thousands
  of churning phones (secure aggregation, Bonawitz-style). The kernel exists; the scale + dropout is the work.
- **Moonshot (may not be feasible):** pooling the public's spare compute toward **heavy / LLM workloads**.
  Distributed inference across heterogeneous consumer phones is largely unsolved — we flag it as an open
  question, never a promise.
**The common thread:** any of these, done naively, is a surveillance grid (it knows 50k people's positions +
devices). The trust/anonymity layer is what makes it *participatory instead of surveillance* — which is
exactly why the governance question (Layer B) is the thing worth solving. Companion essay:
`docs/articles/DRAFT-THE-CROWD-THAT-VOUCHES-DEC07-2026.md`.

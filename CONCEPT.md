# Concept (v0, unfinished) — separate the trust model from the crypto

**Design rule #1: keep the two layers apart.** Cryptographic claims and trust-model claims get conflated constantly, and that's how people get hurt. We state them separately and never let one borrow the other's credibility.

## Layer A — Cryptography (studied, off-the-shelf, not our invention)
- Identities as **W3C DIDs**, including **pairwise / peer DIDs** — a separate, unlinkable identifier per relationship (the established way to present differently to different people without the presentations being linkable).
- Attestations as **Verifiable Credentials**, with **anonymous-credential** schemes for selective disclosure and multi-show unlinkability: Camenisch–Lysyanskaya / Idemix, U-Prove, and the **BBS** signatures now being standardized in the IETF CFRG and adopted in the W3C VC data model. "Allowed, but not who" has a shipping form in **Privacy Pass**; "anonymous, yet openable if something goes wrong" is **group signatures with an opening authority**. At the crypto layer, the anonymity this project wants is a studied, largely-solved field.
- Where post-quantum matters, **hybrid / composite certificates** (a classical key *and* a PQ key) are one of the transition paths being standardized (IETF LAMPS, NIST) — defense-in-depth, not a cure-all.
- **No novel primitive.** If a contributor proposes one, it's a question for IETF / IACR review, labelled "critique this," never shipped as "more secure."

## The key idea we REJECTED (so the repo and the essay agree)
The project began with a "triad" key — a private key plus two *related* public variants, one for people you know and one for strangers, meant to keep you anonymous. It does the opposite: related public keys are **linkable**, so the stranger key points straight back at the known one. We dropped it. The **goal** — unlinkable per-relationship presentation — is right, and it's met by the pairwise DIDs + anonymous credentials above, not by a home-made key. Wherever "relationship-tiered presentation" comes up, it means that goal reached with studied parts, never the rejected mechanism.

## Layer B — Governance / sovereignty (the open question — help here)
Given the crypto above largely exists, the real question is *why communities don't run it.* Stated as questions, not answers:
- **Community attestation:** how does a community vouch for a stranger — a quorum of members? a rotating council? — so trust can cross from "known" to "unknown" *through the community* rather than a central authority?
- **Granting participation:** how does a community say "they may take part," and how does someone prove that permission while revealing no more than the task requires?
- **Exclusion & appeal:** a community that can vouch can also refuse. Who hears the appeal of someone new, unpopular, or wrongly turned away? Sybil-resistance work on social graphs (SybilGuard, BrightID) hit exactly this — a real but isolated person looks to the system like a fake account.
- **Sovereignty:** the community owns the rules and can fork them; no vendor, no lock-in.

## What we are NOT claiming
We are **not** claiming this is more secure than existing systems, or that it's novel, or that it works. It's a sketch. The honest outcome might be "this is anonymous credentials plus governance, already mostly solved" — and if so, we want to learn that fast and cheaply.

## A test setting (aspirational — measure, don't promise)
A dense event (a stadium, a concert) is where we'd put the governance rules under load. Honest framing:
- The fair baseline for "share one local announcement" is **cell broadcast**, which already sends one message per cell no matter how many phones listen — not "everyone fetches it separately." The open question is whether a mesh can take a class of *local* traffic off the towers that broadcast can't, and by how much. A thing to measure, not a benefit to promise.
- **Cautionary tale:** Bridgefy, a Bluetooth-mesh app promoted for exactly this, was broken by researchers; after it adopted the Signal protocol it was broken *again* ("Breaking Bridgefy, again: Adopting libsignal is not enough," Albrecht–Eikenberg–Paterson, USENIX Security '22). Established crypto, assembled wrong, still failed — in this exact setting. The hard part is the assembly and the governance, not the primitives.
- Phone OSes sharply limit background phone-to-phone Bluetooth (iOS especially); a mesh that only runs with the app open is a smaller experiment than one that runs in your pocket.
- Heavier ideas (collective sensing; pooling spare compute) are open research, flagged as such, not promises.

A companion essay is forthcoming on ganuda.us.

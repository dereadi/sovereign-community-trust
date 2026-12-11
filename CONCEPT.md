# Concept (v0, unfinished) — separate the trust model from the crypto

**Design rule #1: keep the two layers apart.** Cryptographic claims and trust-model claims get conflated constantly, and that's how people get hurt. We state them separately and never let one borrow the other's credibility.

## Layer A — Cryptography (studied, off-the-shelf, not our invention)
- Identities as **W3C DIDs**, including **pairwise / peer DIDs** — a separate, unlinkable identifier per relationship (the established way to present differently to different people without the presentations being linkable).
- Attestations as **Verifiable Credentials**, with **anonymous-credential** schemes for selective disclosure and multi-show unlinkability: Camenisch–Lysyanskaya / Idemix and the **BBS** signatures now being standardized in the IETF CFRG and adopted in the W3C VC data model give unlinkable repeat showings; U-Prove gets there with single-use tokens (one per showing). These hide the *showing*, not the *issuance* — for that, threshold issuance (**Coconut**, NDSS 2019); for issuer = verifier, keyed-verification credentials (CCS 2014). "Allowed, but not who" has a shipping form in **Privacy Pass**; "anonymous, yet openable if something goes wrong" is **group signatures with an opening authority**. At the crypto layer, the anonymity this project wants is a studied, largely-solved field.
- Where post-quantum matters, **hybrid / composite certificates** (a classical key *and* a PQ key) are one of the transition paths being standardized (IETF LAMPS, NIST) — defense-in-depth, not a cure-all.
- **No novel primitive.** If a contributor proposes one, it's a question for IETF / IACR review, labelled "critique this," never shipped as "more secure."

## The key idea we REJECTED (so the repo and the essay agree)
The project began with a "triad" key — a private key plus two *related* public variants, one for people you know and one for strangers, meant to keep you anonymous. We dropped it, for the reasons our own review turned up: piling on extra public keys does not make the underlying math any harder, and a home-rolled *related*-key construction tends to hand an attacker **more** structure to work with (the related-key attack surface that studied schemes are specifically designed to deny) — not the free anonymity we'd hoped for. (We are **not** claiming the general result "related public keys are always linkable" — stealth addresses are a working counterexample; the point is narrower: our bespoke construction was unreviewed and bought us nothing the studied parts don't already give.) The **goal** — unlinkable per-relationship presentation — is right, and it's met by the pairwise DIDs + anonymous credentials above, not by a home-made key. Wherever "relationship-tiered presentation" comes up, it means that goal reached with studied parts, never the rejected mechanism.

## Layer B — Governance / sovereignty (the open question — help here)
Given the crypto above largely exists, the real question is *why communities don't run it.* Stated as questions, not answers:
- **Community attestation:** how does a community vouch for a stranger — a quorum of members? a rotating council? — so trust can cross from "known" to "unknown" *through the community* rather than a central authority?
- **Granting participation:** how does a community say "they may take part," and how does someone prove that permission while revealing no more than the task requires?
- **Exclusion & appeal:** a community that can vouch can also refuse. Who hears the appeal of someone new, unpopular, or wrongly turned away? Sybil-resistance work on social graphs (SybilGuard, BrightID) hit exactly this — a real but isolated person looks to the system like a fake account.
- **Sovereignty:** the community owns the rules and can fork them; no vendor, no lock-in.

## What we are NOT claiming
We are **not** claiming this is more secure than existing systems, or that it's novel, or that it works. It's a sketch. The honest outcome might be "this is anonymous credentials plus governance, already mostly solved" — and if so, we want to learn that fast and cheaply.

## Layer B — governance (the open part)

**Two orthogonal decisions: who holds the *power*, and who holds the *knowledge*.** Threshold issuance (Coconut) distributes
signing; it does not by itself distribute the *evidence* for admission. Three shapes:
1. Central issuer: vouchers → one issuer → credential. The issuer may know every relationship.
2. Threshold issuance: admission evidence → several issuers → joint credential. Power is spread; the evidence may still be shared or pooled.
3. Relationship-minimizing issuance: each voucher → an attestation → an *applicant-held* proof of "enough distinct, authorized vouches" → entitlement. **A design objective, not a validated protocol.**

**The seats, and how each one can be abused:**

| Authority | Power | Potential abuse |
|---|---|---|
| Admission | Grant membership | Favoritism |
| Opening | Reveal a protected identity | Surveillance. **Dec 11: we now propose no opening seat at all** (see corrections below) |
| Appeal | Overturn a decision | Selective enforcement |
| Revocation | Withdraw permission | Retaliation |
| Recovery | Restore lost credentials | Impersonation |
| Federation | Recognize an outside permission | Transitive-trust abuse |

Don't create a seat until its necessity is shown (a lender who knows the borrower may not need an opener at all).

**Federation:** recognition is **not transitive**; federate *permissions*, not whole trust models; revocation must propagate
without exposing identities; recognition must be withdrawable without destroying local standing; and the federation operator
must not become the central watcher the design exists to remove.

**Ostrom (*Governing the Commons*, 1990) as a requirements list:** clear boundaries → membership; local rules → community
policy; collective choice → governance; accountable monitoring → audit; graduated sanctions → proportional revocation;
accessible conflict resolution → appeals; right to self-organize → sovereignty; nested institutions → federation.

**Threat model includes inference, not just disclosure:** timing, IP addresses, repeat interactions, renewal and recovery
events can identify people the cryptography hides (true even of Signal's private groups).

**Year two as a test method:** measure whether it still works after the builders stop paying attention.

| Event | Tests |
|---|---|
| Founding administrator leaves | Institutional continuity |
| Member loses their credentials | Recovery |
| Unpopular applicant rejected | Fairness and appeal |
| Opening authority abuses the role | Accountability |
| Two communities disagree | Federation sovereignty |
| Vendor shuts down | Portability |
| Volunteers stop volunteering | Operational sustainability |
| Admission rules change | Governance legitimacy |

*(Layer B draws on an outside editorial review, Dec 7 2026, which was explicit that it was not a security audit.)*

## A test setting (aspirational — measure, don't promise)
A dense event (a stadium, a concert) is where we'd put the governance rules under load. Honest framing:
- The fair baseline for "share one local announcement" is **cell broadcast**, which already sends one message per cell no matter how many phones listen — not "everyone fetches it separately." The open question is whether a mesh can take a class of *local* traffic off the towers that broadcast can't, and by how much. A thing to measure, not a benefit to promise.
- **Cautionary tale:** Bridgefy, a Bluetooth-mesh app promoted for exactly this, was broken by researchers; after it adopted the Signal protocol it was broken *again* ("Breaking Bridgefy, again: Adopting libsignal is not enough," Albrecht–Eikenberg–Paterson, USENIX Security '22). Established crypto, assembled wrong, still failed — in this exact setting. The hard part is the assembly and the governance, not the primitives.
- Phone OSes sharply limit background phone-to-phone Bluetooth (iOS especially); a mesh that only runs with the app open is a smaller experiment than one that runs in your pocket.
- Heavier ideas (collective sensing; pooling spare compute) are open research, flagged as such, not promises.

Companion essay: [Who Needs to Know](https://ganuda.us/blog/who-needs-to-know.html) (ganuda.us, Dec 7 2026).

## Corrections and what we've learned since (Dec 11 2026)

Companion essay: [Prove You Belong, Not Who You Are](https://ganuda.us/blog/prove-you-belong-not-who-you-are.html).

1. **Anonymity is the goal for participation**: voting, raising concerns, asking for help, appealing, showing up. The
   physical handoff is the exception, and we say plainly that it isn't anonymous. (The first essay called anonymity
   "the wrong goal"; for most of what a community does, that was wrong.)
2. **Issuance.** Threshold issuance spreads *signing*; it does not hide members from whoever admits them. Nothing hides
   *who* gets admitted: whoever admits you knows they did. *Blind issuance* adds something narrower. The people who
   admitted you can't recognise your credential later, when you use it.
3. **No opening authority.** We previously listed one as an available part. Outside research code it isn't, and we'd
   rather not have one: a small operator holding a key can be compelled to hand it over. For the tool that doesn't come
   back, a deposit scaled to the tool covers the loss without one.
4. **Open problem: sanctions across loans.** A per-loan pseudonym hides a borrower from the *ledger*; the lender sees
   their face. Escalating sanctions across loans means linking them. k-times anonymous authentication and
   Rate-Limiting Nullifiers are related prior art, but not yet a design for counting unreturned tools without letting
   lenders pool ordinary loan records to expose an honest borrower. Unsolved.
5. **Measured, not just read.** Semaphore v4 (4.14.5 packages, 4.13.0 circuits) proved membership with one action per
   scope **with no blockchain**, verified off-chain, in synthetic groups of 50, 300 and 1,000. All 33 checks passed:
   duplicate votes, outsiders, tampered messages and removed members were rejected. A proof took about 90 ms on a server
   (phones unmeasured); verifying took about 5 ms. Two lessons:
   - **`verifyProof()` alone is not a membership check.** A proof for an invented group passes it. The application
     must also check that the proof's root is the community's *current* group, or one in a short window of recent ones.
   - **Proving fetches circuit files from a third-party host on first use.** A real deployment must ship and pin them.
6. **Small groups leak.** In groups of 50–300, *whether* you took part, timing, address, device, writing style and rare
   attributes can each identify you whatever the proof says. Proposed requirements: cover traffic (one message per
   member per poll, with dummies for abstaining), a relay, one uniform client with no exceptions, templated input, no
   address logs, and minimum-turnout release. Real anonymity at this size is unmeasured; we intend to measure it.
7. **Architecture under discussion.** Phones hold the secret and make the proof. Named, community-vouched machines
   verify, track used nullifiers, count and relay. Vouching makes a machine accountable, not private. Dividing what each
   machine can learn (Oblivious HTTP, RFC 9458; Prio) is the open design question. Help wanted.


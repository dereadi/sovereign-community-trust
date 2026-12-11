# Sovereign Community Trust — an open design, early and unfinished

> **STATUS: EARLY-STAGE CONCEPT. This is not a secure system. Do not rely on it for anything real.**
> We are publishing our *thinking*, not a product, because we'd rather be corrected in the open than be
> wrong in private. Tear it apart. Tell us where it's been done before. Help us find where (if anywhere)
> it's actually new.

## The problem we care about
People in under-served and sovereign communities often have to borrow someone else's identity system —
one they don't control, that doesn't understand *who vouches for whom* the way a community actually works.
We want to explore an identity/trust model that a community can **own**, where trust is **relationship-aware**
(the people who know you can attest to you) and **community-attested** (a community can vouch for a stranger),
without that becoming a surveillance graph.

## What this is — and what it is NOT
- **The cryptography is off-the-shelf, on purpose.** We are *not* inventing a cipher. The intended
  primitives are studied, standardized ones: **W3C Decentralized Identifiers (DIDs)** (including pairwise
  DIDs), **Verifiable Credentials**, **anonymous credentials** (Idemix / U-Prove / BBS, Privacy Pass) and
  **anonymous group membership** (Semaphore) — which already do "prove you're allowed without revealing
  who you are." (Dec 11: we no longer list group signatures with an opening authority as an available
  part — see the corrections in `CONCEPT.md`.) Post-quantum, where it matters, via **hybrid / composite certificates**. If we ever
  describe a novel crypto element, treat it as a question to attack, never a claim to trust.
- **The open question is the *governance* layer, not the math.** Who attests whom? How does a community
  vouch for a stranger without a central authority and without doxxing its members? How does it stay
  *sovereign* — owned by the community, not a vendor? That's the part we think might be worth building,
  and the part we're least sure about.

## Honest prior art (please add to this)
This is adjacent to a lot of existing work, and overlaps it more than we first realized:
- **Anonymous credentials** — the crypto for "prove you're allowed without revealing who": Chaum (1980s), Camenisch–Lysyanskaya / Idemix and BBS signatures (IETF CFRG, W3C VC) — unlinkable repeat showings — and U-Prove (single-use tokens: a fresh one per showing), Privacy Pass, and group signatures with an opening authority for the "anonymous yet openable" case (research-grade libraries only, and a design we now avoid — see `CONCEPT.md`). *For the crypto layer, the answer to "does this exist" is largely yes — which is why our open question is governance, not math.*
- **Where it has actually run:** Zuzalu's **Zupass** (Semaphore ZK membership proofs, a 2023 pop-up community); **Signal private groups** (anonymous credentials, Chase–Perrin–Zaverucha, CCS 2020); **Yivi** (formerly IRMA, Idemix-based, in production in the Netherlands). Pop-up, vendor-run, or foundation-run — our question is the *standing* community, in year two.
- **Issuance, not just showing:** anonymous credentials hide the *showing*; the issuer still sees the vouches at admission. **Coconut** (Sonnino et al., NDSS 2019) spreads issuance across several authorities (threshold issuance) — the nearest prior work to "the community vouches." When issuer = verifier (one library), **keyed-verification anonymous credentials** (Chase–Meiklejohn–Zaverucha, CCS 2014) are simpler and cheaper; Signal builds on them.
- **Community governance of commons:** Elinor Ostrom, *Governing the Commons* (1990) — the conditions under which community rules survive.
- **PGP / GnuPG web-of-trust** — the original relationship-attested trust model.
- **SSI / Self-Sovereign Identity** and the **W3C DID / Verifiable Credentials** ecosystem (pairwise DIDs for per-relationship unlinkability).
- **Sybil resistance on social graphs** — SybilGuard, BrightID — and the exclusion problem they run into (a real but isolated person looks like a fake).
- **Cautionary tale — Bridgefy:** a Bluetooth-mesh app for crowds/towers-down, broken by researchers, then broken *again* after adopting the Signal protocol ("Breaking Bridgefy, again: Adopting libsignal is not enough," USENIX Security '22). Established crypto, assembled wrong, still failed — in our exact test setting.
- Keybase-style social-proof attestation; trust-over-IP; various decentralized-identity efforts.
If what we're describing is already solved by one of these, the most useful thing you can do is tell us so.

## How you can help
- **Critique the design** — especially the governance layer (see `CONCEPT.md`). Where does it break?
- **Point us at prior art** we've missed (open an issue titled `prior-art: ...`).
- **Threat-model the governance layer** — studied crypto underneath does NOT make the social/governance
  layer safe; that's exactly where we need adversarial eyes.
- Serious cryptographic review belongs in the open standards venues (IETF LAMPS/PQUIP, IACR/eprint); this
  repo is for the trust/governance model and for finding collaborators.

See `CONCEPT.md` for the current thinking and `CONTRIBUTING.md` for how we work. Licensed Apache-2.0 (open;
we are deliberately not patenting this).

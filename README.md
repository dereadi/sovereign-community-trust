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
  primitives are studied, standardized ones: **W3C Decentralized Identifiers (DIDs) + Verifiable
  Credentials**, and **hybrid / composite post-quantum certificates** (a classical key *and* a
  post-quantum key, so breaking one algorithm doesn't break you). If we ever describe a novel crypto
  element, treat it as a question to attack, never a claim to trust.
- **The open question is the *governance* layer, not the math.** Who attests whom? How does a community
  vouch for a stranger without a central authority and without doxxing its members? How does it stay
  *sovereign* — owned by the community, not a vendor? That's the part we think might be worth building,
  and the part we're least sure about.

## Honest prior art (please add to this)
This is adjacent to a lot of existing work, and may overlap it more than we realize:
- **PGP / GnuPG web-of-trust** — the original relationship-attested trust model.
- **SSI / Self-Sovereign Identity** and the **W3C DID / Verifiable Credentials** ecosystem.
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

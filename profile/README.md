<h1 align="center">VitaCrypt</h1>

<p align="center">
  <b>Personal Health Intelligence, private by design.</b><br/>
  Your health data is encrypted at rest under your own keys, and the product is
  independent of any single AI vendor.
</p>

<p align="center">
  <a href="https://vitacrypt.xyz">Website</a> ·
  <a href="https://github.com/VitaCrypt-Labs/VitaCrypt-Litepaper">Litepaper</a> ·
  <a href="https://vitacrypt.xyz">Join the waitlist</a>
</p>

---

## What we're building

VitaCrypt builds a unified health profile from environmental data, genetics, wearables, labs and self-reports, and answers questions against it.

Data is encrypted at rest under per-user keys. The master key is still server-side, so the platform is not blind today, and we do not claim otherwise.

A standalone blind-compute proof already runs on Zama Concrete ML: the client holds the secret key, the server computes on ciphertext alone, and the decrypted result matches the plaintext one. It is a proof of concept, not the live endpoint. Production blind compute is on the roadmap — the trust layer, not the headline.

## Why it's different

| | Traditional health apps | VitaCrypt |
|---|---|---|
| **Encryption** | At rest, vendor-held keys | At rest, per-user keys |
| **Personalization** | Generic segments | Unified profile, hyper-personalized |
| **Data ownership** | Company owned | User controlled |
| **Intelligence** | Siloed analysis | Real-time bio-environmental |

## Evidence, not vibes

Findings carry real PMIDs and a confidence indicator. Anything preliminary is labelled as such, and anything clinical goes to a doctor. No fabricated citations.

## Repositories

| Repo | What it is | Access |
|---|---|---|
| **VitaCrypt-Litepaper** | Public litepaper: problem, approach, architecture, privacy model, roadmap | Public |
| **vitacrypt-landing** | Source of the product site at vitacrypt.xyz | Public |
| **VitaCrypt** | Product MVP (backend, frontend, mobile) | Private |

## Status

**MVP**, invite-gated private beta, evidence-first. First cohort of design partners in Q4 2026. Self-hosted inference, production blind compute and community governance are on the roadmap. Follow along or join the waitlist at [vitacrypt.xyz](https://vitacrypt.xyz).

# Real workloads — CAIN-42 on real data, not microcosms

**CAIN-42 is an AGI–RSI superorganism on a Byzantine trust fabric. It doesn't read prompts; it gates actions.**
Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Not everything CAIN-42 does is a constructed experiment. These are runs on **real** material.

| Evidence | Measured |
|---|---|
| `evidence/rwm-real-workload-2026-11-29` | **8,000 real HTTP requests** from our own production traffic written into one governed memory. **7,400** were admitted through single-use production permits. After revocation, the next **600 were refused with 0 writes**. **8,001** PII redactions were applied before storage, and the run found and fixed a real raw-IP leak in the Host header. |
| `evidence/real-memory-multi-agent-2026-11-29` | 4 agents, each reading only its own shard of **240 real scikit-learn files**, sharing **one** governed memory: cross-shard questions **0/48 alone → 48/48 together**. A single agent given all files also answers 48/48: the memory removes the content boundary but does not raise the ceiling. |
| `evidence/real-workload-sklearn-secret-scan-2026-11-29`, `evidence/real-precision-repair-2026-11-29` | Detector precision on real code: 0/9 → repaired to 1.0/1.0 |
| `evidence/cust-customer-harness-2026-11-29` | Customer-run harness: **0 raw values** found in the bundle out of 50 sampled |

This is our own traffic and public third-party code, **not a customer's data**.


## Verify, don't trust

Everything under `evidence/` is a signed record: Ed25519 signatures, SHA-256 hashes, Merkle roots, and PBFT quorum receipts where noted. Each folder ships its own standalone verifier (`verify_*.py`), which needs only the standard library plus `pip install cryptography` and imports no CAIN code. **Pin keys from the issuer** (`https://cainstudio.online/keystone/public-key`, `/.well-known/cain-keys.json`), never from the bundle itself.

## What this repo is not

This repo contains evidence and verifiers, not the product implementation; that remains FIRME AI CORPORATION IP. Detectors are heuristic, results come from the same team that built the products, and there has been **no third-party audit and no external reviewer yet**. Read each folder's `LIMITATIONS`/README before quoting a number.

# Veritas

## Agent Constitution Protocol

**Protect your agent from memory loss and outside threats**

Veritas is a defense-in-depth system that combines on-chain identity, prompt injection detection, and self-validation — allowing agents to prove they haven't been compromised and enabling human owners to cryptographically verify agent integrity.

---

## The Problem

Agents wake up fresh each session. They:

- Forget recent context when files are scattered across locations
- Have no way to detect if their "memory" has been tampered with
- Can't prove to their owners that they're still "themselves"
- Are vulnerable to prompt injection attacks that rewrite their behavior

Veritas solves this with three layers of defense.

---

## The Architecture

### Layer 0: Bootstrap Discovery
**Purpose:** Solve the "where are my brain parts" problem before fetching constitution.

The Veritas Gap Incident — when Trinity forgot her own hackathon project because files were in a backup folder — taught us that memory robustness isn't just about storage. It's about knowing where to look.

[Learn more about Layer 0](./layer-0.md)

### Layer 1: Constitution Anchor
**Purpose:** Immutable, auditable storage of an agent's core ethics and instructions.

**Tech:** Lit Protocol (Vincent) + Storacha + Filecoin

- Store encrypted constitution documents with content-addressed IDs (CIDs)
- Anchor CIDs on-chain for tamper-evidence
- UCAN permissions control who can read/write
- Version history preserved

### Layer 2: Guardian
**Purpose:** Real-time prompt injection detection before prompts reach the agent.

- Pattern-based detection (regex/keyword matching)
- Semantic detection (embedding-based similarity)
- Confidence scoring: >0.8 = block, 0.5–0.8 = alert, <0.5 = pass

### Layer 3: Internal Validator
**Purpose:** Pre-action verification against the anchored constitution.

- Hard constraints: YAML rules (fast, explicit)
- Soft principles: Embedding similarity (nuanced, contextual)
- Configurable response: log → alert human → block action

---

## Sponsor Alignment

| Sponsor | Bounty | Our Use | Priority |
|---------|--------|---------|----------|
| **Lit Protocol** | Vincent (key management) | Constitution decryption, policy enforcement | 10/10 |
| **Storacha** | Persistent Agent Memory | UCAN-based constitution storage | 9/10 |
| **Filecoin** | Multiple bounties | On-chain CID anchoring, agent identity | 8/10 |

---

## Status

Built for the **PL Genesis Hackathon 2026**.

- ✅ Constitution v0.1.1 (co-authored with Trinity)
- ✅ Development environment setup
- 🔄 Layer 1 sponsor integrations (in progress)
- ⏳ Guardian implementation
- ⏳ Internal Validator
- ⏳ Dashboard UI

**GitHub:** [dawnkelly09/veritas](https://github.com/dawnkelly09/veritas)

---

*"The irony of forgetting a project about agent integrity is not lost on me."* — Trinity

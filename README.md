<img width="256" height="256" alt="SYF Core" src="https://github.com/user-attachments/assets/5fcf53a4-981c-421f-b28b-3e9f7bca85f1" />

![Status: SPECIFICATION / PUBLIC REFERENCE](https://img.shields.io/badge/STATUS-SPECIFICATION%20%2F%20REFERENCE-0b1c2d?style=for-the-badge)

# SYF-Core — Systemic Fire Design Invariants

- **Status**: Public Reference Specification · v0.1-docs
- **License**: CC-BY-ND-4.0 (specification docs) · MIT (reference tooling) — see [LICENSING.md](./LICENSING.md)
- **Scope**: Deterministic systems & machine-verifiable invariants

---

## Public Engine Layer

SYF-Core is the foundational specification layer of the **CoreXalt** public
engine lineage:

```text
SYF-Core -> SYF-Gate -> SYF-Shield -> Anathema-Breaker -> SLIME-Core
```

This layer remains public so the design invariants, lineage, and audit surface
are inspectable. Downstream applied systems built from these primitives —
including **WMW/WAX** (deterministic cryptographic memory), **SLIME**
(execution-point actuation membrane), and enterprise editions — are engineered,
tested, and distributed in their respective repositories.

Live cryptographic verification surface: [corexalt.com/wmw](https://www.corexalt.com/wmw)

---

## What Is SYF-Core?

SYF-Core defines the **foundational design invariants and continuity model** of
the SYF / CoreXalt ecosystem.

Its core conceptual formulation is:

```text
R = (F × E) / K
```

Where:

- **R** = Systemic Ratio (bounded, measured output; not an unconstrained optimization target)
- **F** = Focus
- **E** = Effort
- **K** = Complexity / friction

SYF-Core defines the upstream design specification from which downstream
deterministic engines derive.

SYF-Core is **not** an application runtime, an execution membrane, a product
surface, or an actuation layer.

### Design Foundation (Thermodynamics-Inspired)

SYF-Core is **inspired by thermodynamic intuition** — specifically continuity
floors, bounded budgets, dissipation, and irreversibility — and translates
those analogies into **deterministic software design invariants**.

It is **not** a claim of a new physical law or a formal derivation in
statistical thermodynamics. The expression `R = (F × E) / K` is a dimensionless
design formulation that guides concrete, testable mechanisms in downstream
codebases (for example, bounded continuity floors in **SLIME** and
deterministic memory amplitude scoring `A = max(1e-6, (F * E) / (F + D + eps))`
in **WMW/WAX**).

### Position in the Ecosystem

Architectural lineage:

- **SYF-Core** — foundational design invariants and continuity specification (this repo)
- **SYF-Gate** — structural admissibility primitive
- **SYF-Shield** — capacity, progression, and irreversibility primitive
- **Anathema-Breaker** — synthesis of Gate and Shield into a deterministic resolution core
- **SLIME-Core** — execution-point membrane built from that core

In short:

- **SYF-Core** defines the upstream design invariants.
- **SYF-Gate** and **SYF-Shield** are intermediate primitives.
- **Anathema-Breaker** synthesizes Gate and Shield into a deterministic core.
- **SLIME-Core** enforces those boundaries at the actuation point.

---

## Core Design Postulate

> **SYF-Core defines deterministic design invariants intended to enforce structural boundaries at the execution layer, making out-of-policy actions impossible by construction.**

## Core Components

- **SyFF** — Systemic Fire Formula: `R = (F × E) / K` (conceptual design formulation)
- **R** — Systemic Ratio (measured structural indicator, not an unconstrained reward target)
- **FirePlank** — Continuity floor (strict positive lower bound preventing silent zeroing)
- **Core Axioms** — Deterministic evaluation without hidden governance, implicit oracles, or inferred intent

## What SYF-Core Is NOT

- A physical or formal thermodynamic law
- A governance system or moral alignment framework
- A token or economic model
- A dashboard, pipeline, or runtime service
- A probabilistic feedback or self-optimizing loop

## Open Source Rationale

SYF-Core is public because **design invariants must be inspectable and
challengeable**. This repository preserves the specification lineage and
sealed Genesis documentation so reviewers can trace where downstream
engineering decisions came from.

> "If it has intent, it's not kernel."

---

## Repository Structure

This repository is a **public specification and archive repository**. Markdown
files are the readable reference; PDFs under `docs/releases/genesis/` are
sealed historical exports verified by SHA-256 checksums.

> **Note on the Genesis Archive**: The documents under `docs/genesis/` and the
> sealed PDFs preserve the original early-stage Genesis texts verbatim (some of
> which use earlier "law" / thermodynamic phrasing). Their checksums remain
> intact for provenance; this README states the current engineering and
> scientific scope.

### Genesis Index

Within this repository, the sealed historical Genesis bundle is indexed in
`docs/genesis/BUNDLE.md` and consists of:

- `FOUNDATION.md`
- `WHY_MORAL_LAWS_FAIL.md`
- `LEXICON.md`

```text
docs/
├── genesis/ # Historical Genesis archive (sealed verbatim)
│   ├── FOUNDATION.md
│   ├── WHY_MORAL_LAWS_FAIL.md
│   ├── LEXICON.md
│   └── BUNDLE.md # Sealing & integrity manifest
│
├── SyFF.md # Conceptual formulation notes
├── R.md # Ratio indicator notes
├── FIREPLANK.md # Continuity floor specification
├── CORE_AXIOMS.md # Non-negotiable design constraints
├── SYF_CORE.md # Technical specification
├── appendix/ # Supporting / experimental notes (non-normative)
│   └── SYFBOT_CANON.md
│
└── releases/
    ├── genesis/
    │   ├── SYF_Genesis_v0.2.pdf
    │   ├── SYF_Genesis_Foundation_v0.1.pdf
    │   └── SYF_Genesis_Public_Short_v1.0.pdf
    │
    └── checksums/
        ├── sha256sums.txt
        ├── SYF_Genesis_v0.2.sha256
        ├── SYF_Genesis_Foundation_v0.1.sha256
        └── SYF_Genesis_Public_Short_v1.0.sha256
```

---

## For Researchers & Reviewers

This specification is meant to be:

- **Falsifiable** — challenge assumptions, find failure modes, test boundaries
- **Attackable** — probe edge cases in downstream implementations
- **Direct** — no hype, no inflated claims, no unverified promises

We welcome logical, mathematical, and systems-engineering critique.

If an implementation or experiment contradicts a claimed invariant, the
discrepancy is treated as a defect to be documented and resolved through
reproducible tests and counterexamples.

---

## Related Repositories & Live Surfaces

Executable instantiations and verification tooling live outside this
specification repository:

- **Live Cryptographic Demo (WMW/WAX + SLIME)** — [corexalt.com/wmw](https://www.corexalt.com/wmw): interactive verification surface with cryptographic `AUTHORIZED` and `IMPOSSIBLE` receipts.
- **SYF-Lab** — [AnathemaOfficial/SYF-Lab](https://github.com/AnathemaOfficial/SYF-Lab): observation protocols, signal transport (FRAME-R), and experimental instrumentation.
- **SYF-Minimal** — [AnathemaOfficial/SYF-Minimal](https://github.com/AnathemaOfficial/SYF-Minimal): minimal, deterministic reference implementations and test vectors.

All code in this repository is non-normative and provided for reference only.

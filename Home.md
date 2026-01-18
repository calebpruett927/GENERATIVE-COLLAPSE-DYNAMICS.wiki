
# UMCP Repository Wiki — Home

Welcome to the Universal Measurement Contract Protocol (UMCP) repository. This repo is the canonical, contract-first implementation companion to the UMCP normative text: it provides a validator, reference CasePacks, schemas, and audit-grade receipts so that “measurement runs” are reproducible, reviewable, and publishable as structured artifacts.

This wiki page serves as the single onboarding and operational reference for the repository.

---

## Repository purpose and scope

UMCP is a contract-first measurement platform. You declare what you observe, how you embed it into a bounded trace, which kernel invariants you compute, and what closures you are using. The validator enforces the structure of those declarations and the presence/shape of required artifacts (contracts, closures, receipts, manifest), so that downstream readers can verify that claims are grounded in an auditable run.

This repository provides:

- A validator (currently implemented in Python).
- JSON schemas for validator outputs and (where applicable) run artifacts.
- A reference CasePack (`casepacks/hello_world`) that demonstrates a minimal conformant layout.
- Repository conventions for receipts, manifests, and continuity-only “seam” claims.

---

## Canon anchors (identifiers; not claims)

These identifiers are used as stable anchors for lineage and seam bookkeeping:

- PRE: “The Episteme of Return” — DOI: `10.5281/zenodo.17756705`
- POST: “The Physics of Coherence: Recursive Collapse & Continuity Laws” — DOI: `10.5281/zenodo.18072852`
- Weld ID: `W-2025-12-31-PHYS-COHERENCE`

---

## What “CONFORMANT” means in this repo

A validation result of `run_status: CONFORMANT` indicates the validator found no structural violations of the repository and CasePack requirements under the selected policy mode. In your latest run, both the repo and the reference CasePack passed with zero errors and zero warnings, which is the correct baseline for packaging and release.

Key point: validator “policy” (e.g., strict vs non-strict) is treated as an explicit mode. A pass in non-strict mode is still meaningful, but strict mode (when enabled) is typically used as a publication-grade lint gate.

---

## Quickstart (recommended): run via the official container image (GHCR)

For UMCP’s goals—reproducibility, auditability, and consistent runtime behavior—the recommended distribution artifact is a container image published to GitHub Container Registry (GHCR). This avoids “works on my machine” drift and makes CI integrations straightforward.

### 1) Authenticate (optional for public images)

- If the image is public, you can pull without authentication.
- If private, authenticate to GHCR with a GitHub token that has `read:packages`.

### 2) Pull the image

Replace placeholders as needed:

- `OWNER` = GitHub org/user  
- `REPO` = repository name or image name  
- `TAG` = release version (e.g., `0.1.0`)

Example:

- `ghcr.io/OWNER/REPO:TAG`

### 3) Validate the repository

Run the container with the repo mounted into the container workspace.

Operational intent:

- Mount the repo into `/work`
- Run validator against `.` and the CasePacks

Expected output:

- A `validator.result.json` (or similar configured output) with `run_status=CONFORMANT`

If you maintain a Makefile or scripts directory, this is where you typically provide:

- `make validate`
- `make validate-strict`
- `make run-casepack CASEPACK=casepacks/hello_world`

---

## Quickstart (local developer mode): run without containers

If you are developing the validator itself (or iterating on schemas), local execution is appropriate.

### Prerequisites

- Python version: align to the repo’s pinned version (document this in `pyproject.toml`, `requirements.txt`, or CI).
- Install dependencies:
  - Use the repo’s pinned dependency mechanism (pip/uv/poetry). The goal is deterministic environments.

### Core workflows

Validate the repo:

- `umcp validate . --out validator.result.json`

Validate a CasePack:

- `umcp validate casepacks/hello_world --out validator.casepack.json`

Notes:

- If you expose `--strict`, treat it as a policy dial:
  - Non-strict: baseline structural validity
  - Strict: publication lint gate (e.g., required provenance fields, additional completeness checks)

---

## Repository layout (reference)

The exact directory names may differ in your repo; the following reflects the intended structure.

Top-level:

- `schemas/`
  - JSON schemas for validator outputs and run artifacts
- `casepacks/`
  - Reference CasePacks (including `hello_world`)
- `contracts/` (repo-level, optional if CasePack-scoped)
  - Contract templates, registry, or defaults
- `closures/` (repo-level, optional if CasePack-scoped)
  - Closure templates and examples
- `receipts/` (repo-level, optional; receipts are usually per CasePack)
  - SS1m receipts, seam receipts, and other audit artifacts
- `tools/` or `src/`
  - Validator implementation, CLI, and supporting code
- `docs/` (optional)
  - Additional long-form documentation and examples
- `README.md`
  - High-level overview (this wiki page is the expanded version)

---

## CasePack standard layout (recommended)

Each CasePack is a self-contained, auditable unit.

Example:

- `casepacks/<name>/`
  - `contracts/`
    - The contract (and/or pointers to standard contracts)
  - `closures/`
    - Closure registry (explicit list of closure choices)
  - `inputs/`
    - Raw measurement inputs (or references)
  - `runs/`
    - Run outputs (optional; often excluded from git, but included in releases)
  - `receipts/`
    - `ss1m_receipt.json` (required: minimum audit record)
    - `seam_receipt.json` (required when making continuity claims)
  - `manifest/`
    - `manifest.json` (hashes, artifact list, identifiers)
  - `README.md`
    - CasePack description and how to reproduce

---

## UMCP run flow (conceptual)

UMCP work is organized as a pipeline that makes “what happened” legible and reproducible:

`Start → ingest → freeze → compute → regime → render → export`

In practical repo terms:

- ingest: define observables, units, sampling, and the embedding into a bounded trace Ψ(t)
- freeze: fix the contract defaults, weights, and closure registry (no compute before this)
- compute: compute kernel invariants on Ψ(t) under frozen settings
- regime: assign regime labels using kernel-only gates (no diagnostic relations used as gates)
- render: produce human-readable summaries (optional)
- export: emit receipts and manifest with hashes (required for audit-grade runs)

---

## Kernel invariants (Tier-1; stable symbols)

This repo treats the kernel invariants as reserved and stable. Overlays, heuristics, and diagnostics may exist, but must not redefine the kernel symbols.

Core invariants:

- `ω, F, S, C, τ_R, IC, κ`

Practical note: the validator does not “prove the math”; it enforces that your run declares the contract, embedding domain, return settings, and closure registry, and that your receipts/manifests are present, well-formed, and internally consistent.

---

## Receipts (why they exist and what’s required)

Receipts are small, human-checkable tokens that force claims to cite a row.

### SS1m receipt (required for every run)

Purpose:
- Minimum audit record for a run (the “receipt” that a run happened under a declared contract, with computed invariants and key provenance metadata).

Typical contents:
- schema name/version
- case_id
- tz + emitted_at
- contract identifier and frozen parameters
- closure registry identifiers
- key outputs (kernel invariants at minimum)
- manifest pointer (or hash)

### Seam receipt (required for continuity claims)

Purpose:
- Continuity-only receipt used when asserting seam continuity across PRE→POST or across a change in framing that needs explicit audit.

Typical contents:
- Weld ID reference
- κ0, κ1, IC0, IC1, and derived checks
- residual checks against tolerances (as applicable)
- manifest pointer (or hash)

Operational rule:
- If you make a continuity claim, you must cite a seam receipt row/token.

---

## Validator output: how to read it

A typical `validator.result.json` includes:

- `run_status`: CONFORMANT / NONCONFORMANT / NON_EVALUABLE (depending on your schema)
- `summary.counts`: errors/warnings/info totals
- `policy`: strict mode and warning-fail behavior
- `targets`: each validated unit (repo, CasePack) with its own counts
- `notes`: short human note for the run

Release hygiene recommendation:

- Store the validator output as an artifact (and record its sha256 in your manifest).
- Ensure the validator records implementation provenance (git commit, dependency lock, runtime version). If `git_commit` is currently “unknown,” make addressing that part of your next release-hardening pass.

---

## Packaging and releases (recommended strategy)

Primary distribution artifact: GHCR container image

- Publish a container image per release tag.
- Use semantic version tags (e.g., `0.1.0`) and optionally also push a git-sha tag for forensic provenance.

Suggested tag scheme:

- `ghcr.io/<owner>/umcp-validator:0.1.0`
- `ghcr.io/<owner>/umcp-validator:sha-<shortsha>`
- `ghcr.io/<owner>/umcp-validator:latest` (optional; only if you have disciplined release automation)

What goes in the image:

- Validator CLI + pinned runtime + pinned dependencies
- Entry point that supports:
  - `umcp validate <path>`
  - `umcp run <casepack>`

Secondary artifacts (optional but useful):

- Release bundle (GitHub Releases):
  - schemas
  - example CasePacks
  - a “known good” `validator.result.json`
  - a manifest with sha256 for all included files

---

## CI recommendations

At minimum:

- On every PR: run validator against repo + `casepacks/hello_world`
- On release tags: build and publish GHCR image; attach schema and receipts to the release

A standard CI gate should fail on:

- any validator errors
- any warnings (if your policy is strict in CI)
- missing or malformed schemas/receipts/manifests in reference CasePacks

---

## Contributing

Contributions are welcome, but the project is intentionally contract-first and audit-first. The most valuable PRs typically fall into:

- Validator provenance hardening (commit hash, dependency lock capture)
- Additional reference CasePacks (carefully minimal, each demonstrating one concept)
- Schema improvements with backwards-compatible versioning
- Documentation improvements that reduce misimplementation risk

Contribution expectations:

- Do not redefine kernel symbols.
- Any new diagnostic or overlay logic must be explicitly labeled as non-kernel and must not be used as a gate unless formally promoted with explicit governance.
- New artifacts must be schema’d and added to the validator target set.

---

## FAQ

### Why containers as the primary “package”?

Because UMCP is a method plus a validator toolchain, and reproducibility is a first-class requirement. Containers allow you to freeze the exact runtime, dependency set, and CLI behavior so that “CONFORMANT” means the same thing across machines and time.

### Can we also publish language-specific packages (npm/Maven/NuGet/RubyGems)?

Yes, but only when there is a true first-class SDK in that ecosystem. Until then, containers + schemas provide the most value with the least drift risk. A small npm package for schemas/types can be useful later if you want front-end/Node integrations.

### What is the difference between the repo validation and a CasePack validation?

Repo validation checks repository-wide invariants (presence/shape of schemas, tools, reference casepacks, etc.). CasePack validation checks that a specific CasePack is complete and structurally valid as a portable audit unit.

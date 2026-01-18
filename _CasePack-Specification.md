# CasePack Specification

A CasePack is the smallest portable unit of UMCP work. It must be self-describing, structurally auditable, and reproducible. A CasePack may be “minimal” (hello world) or “full” (publication-ready), but it must always satisfy the same structural invariants.

This page defines the standard CasePack layout, required files, and validation expectations used by this repository.

---

## CasePack identity and portability

A CasePack must be:

- **Self-contained:** all contract/closure declarations required to interpret outputs are included or referenced through an explicit, versioned registry mechanism.  
- **Portable:** a third party can validate it without repo-specific context beyond the validator itself.  
- **Auditable:** every claim about a run must be citeable to a receipt row/token and traceable to a manifest hash list.

CasePack naming:

- **Path:** `casepacks/<casepack_name>/`  
- `<casepack_name>` should be filesystem-safe and stable.

Recommended stable ID:

- **case_id:** `UMCP-<namespace>-<slug>-<4digit>`  
  - Example: `UMCP-REF-HELLO-0001`

---

## Standard directory layout

Minimum conformant layout (recommended):

- `casepacks/<name>/`
  - `README.md`
  - `contracts/`
    - `contract.json` (or equivalent contract artifact)
  - `closures/`
    - `closures.json` (closure registry; explicit choices)
  - `receipts/`
    - `ss1m_receipt.json` (required for each run you publish)
    - `seam_receipt.json` (required only when asserting continuity)
  - `manifest/`
    - `manifest.json` (required for publication-grade; strongly recommended always)

Optional but common:

- `inputs/` (raw measurements, small fixtures, or pointers)  
- `outputs/` (rendered summaries, tables, plots; keep small or exclude via release bundles)  
- `runs/` (run output bundles; often excluded from git but included in release artifacts)  
- `schemas/` (only if CasePack carries special schemas; generally avoid duplicating repo schemas)  
- `notes/` (human notes; not part of formal audit unless hashed and listed)

If your repo uses different names, the validator must codify the mapping. The CasePack is judged by its declared structure and manifest content, not by convention alone.

---

## Required files and their minimum intent

### 3.1 `README.md` (required)

Must include:

- What the CasePack measures (observables and units).
- How to validate it (one-liner or short steps).
- What artifacts are expected after running (receipts, manifest, outputs).

### 3.2 `contracts/contract.json` (required)

Must include enough information to reconstruct the frozen measurement contract, including:

- Embedding domain and clipping/OOR policy.
- Frozen parameter defaults (or explicit overrides).
- Return settings (tolerance, horizon, domain generator family).
- Any weights required for invariant computation (or reference to a standard weight spec).

### 3.3 `closures/closures.json` (required)

A closure registry is an explicit list of closure choices. This is not a narrative. It is a declarative record that prevents hidden degrees of freedom.

Must include:

- The chosen form and parameters for Γ (drift dissipation closure) if used.
- The curvature neighborhood definition (or “C computed as …” if that’s the fixed definition).
- The return-domain generator (window/cycle/etc) and its parameters.
- Any estimator choice for R (if you compute continuity budgets).

### 3.4 `receipts/ss1m_receipt.json` (required for each published run)

The SS1m receipt is the minimum audit record for a run. It is required if you are claiming results.

Must include:

- schema name/version
- case_id
- timestamps (including TZ)
- pointers (or hashes) linking the receipt to the manifest
- run_status / conformant flags
- the kernel invariants (or a link to the run artifact that contains them)

### 3.5 `manifest/manifest.json` (strongly recommended; required for publication-grade)

The manifest is the hash ledger of the CasePack’s relevant artifacts. Without it, you can validate structure but you cannot do strong provenance.

---

## Validation expectations (repo standard)

A CasePack is **CONFORMANT** if:

- All required paths exist.
- Required JSON artifacts validate against their schemas.
- Identifiers are present and consistent (case_id, schema versions).
- Receipts reference the manifest (by id/hash) and not vice versa in a circularly ambiguous way.
- Hashes are correctly computed and match the referenced files (if hashing is enforced in policy mode).

Strict policy mode may additionally require:

- Non-“unknown” implementation provenance for the validator and run toolchain.
- No missing recommended fields (e.g., explicit TZ, explicit closure parameters).
- No stale receipt references.

---

## Minimal CasePack: normative “hello world” set

A minimal CasePack that demonstrates conformity without expanding scope should:

- Contain a tiny input fixture (or inline declared measurement) in `inputs/`.
- Declare a bounded embedding into Ψ(t) in the contract.
- Declare closures explicitly (even if trivial).
- Emit one SS1m receipt and a manifest.

This CasePack’s value is onboarding speed, reducing misimplementation risk, and serving as a CI canary.

---

## CasePack versioning rules

- CasePack schema versions should be explicit and stable.
- Any change that affects interpretation of the kernel invariants, contract, or closure registry should bump the CasePack version (and, if used, update the manifest id).
- Minor changes (typos in README) may be version-neutral, but should still update the manifest if the README is hashed.

---

## Nonconformance examples (common)

A CasePack should be flagged **NONCONFORMANT** if:

- Missing contract or closure registry.
- Receipts exist but do not link to a manifest (or hashes don’t verify).
- Kernel symbols are redefined or conflated in closure fields.
- Continuity claims are made without a seam receipt.
- Run artifacts exist but cannot be tied to a specific validator/toolchain provenance.

---

## Implementation note

This specification is a repo standard. The validator is the executable expression of this standard. If the wiki and validator ever disagree, update one so they converge, and record that convergence as part of your release notes.

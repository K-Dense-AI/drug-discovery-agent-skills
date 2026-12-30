---
name: litmus-bio
description: Pre-wet-lab hit triage and virtual-screening benchmark auditing with litmus-bio. Check ranked hits from Boltz-2, Chai-1, AutoDock Vina, GNINA, or DiffDock against raw PubChem BioAssay (including negative and inconclusive qHTS records omitted by ChEMBL), target-centric BindingDB, ChEMBL, biological-assembly RCSB PDB contacts, and 26 NIH/NCGC direct assay-interference counter-screens; run offline 10-check 3D pose geometry checks; and audit active/inactive benchmarks for physicochemical or 2D ECFP4 shortcuts, pre-cutoff PDB leakage, and paired protein-swap specificity. Also trigger on litmus, litmus-bio, litmus triage, litmus audit, litmus check-pose, litmus check-shortcut, litmus check-leakage, swap-plan, score-swap, or NIH/NCGC assay interference. Use chembl for standalone SAR extraction, medchem for bulk rule filtering, and uniprot-rcsb for standalone structure downloads.
license: MIT
allowed-tools: Read Write Edit Bash
compatibility: CPU-only Python package (pip install litmus-bio; Python 3.11-3.13, no GPU or PyTorch). Local checks (check-pose, check-shortcut, score-swap, medchem) work offline. Online commands (triage, audit, interference, check-leakage, swap-plan, selectivity, buyability, patents, audit-lit) query public APIs (PubChem, ChEMBL, BindingDB, UniProt, RCSB PDB, SureChEMBL) with SQLite caching; no API keys required. Do not send proprietary structures to online commands.
metadata:
  version: "1.0"
  skill-author: Joe Petrich
  openclaw:
    emoji: "🧪"
    homepage: https://github.com/jpetrich/litmus-bio
  hermes:
    category: research
---

# Litmus Bio

Pre-wet-lab hit triage and virtual-screening benchmark validation on CPU, before paying for synthesis or assays.

Docking and cofolding skills (`boltz`, `autodock-vina`, `diffdock`) make it cheap to generate ranked hit lists. `litmus-bio` covers the validation step right after candidate generation: checking whether hits already failed in raw PubChem qHTS screens, profiling 26 NIH/NCGC assay-interference counter-screens, verifying 3D pose geometry offline, and testing whether a virtual-screening benchmark can be solved without ever seeing the protein.

**Checked against:** `litmus-bio` **0.5.1** (PyPI, released December 2026), Python 3.11–3.13, CPU-only (no PyTorch or GPU required).
**Repo:** [github.com/jpetrich/litmus-bio](https://github.com/jpetrich/litmus-bio) | **PyPI:** [pypi.org/project/litmus-bio](https://pypi.org/project/litmus-bio/)

## When to Use This Skill

- After `boltz`, `autodock-vina`, or `diffdock`, to check top hits against raw PubChem BioAssay (including negative and inconclusive qHTS records), target-centric BindingDB, ChEMBL, biological-assembly RCSB PDB contacts, and 26 NIH/NCGC interference counter-screens before ordering compounds.
- To run offline 10-check 3D physical/stereochemical pose plausibility (`litmus check-pose`) on `.cif`, `.pdb`, or `.sdf` complexes.
- Before trusting or reporting an active/inactive virtual-screening benchmark (`litmus check-shortcut`, `litmus check-leakage`, `litmus swap-plan` + `litmus score-swap`).
- **Sibling skills:** Use `chembl` for standalone SAR extraction, `medchem` for bulk rule/catalog filtering, `uniprot-rcsb` for sequence/structure downloads, and `patent-landscape` for bulk patent mining.

## Installation

```bash
pip install litmus-bio                 # or: uv pip install litmus-bio
pip install "litmus-bio[parquet]"      # optional Parquet input support
litmus --help
```

Set `LITMUS_CACHE_DIR` to isolate the local SQLite response cache.

## Data Privacy Warning

Online checks send queries to public services — confirm data policy before submitting proprietary structures:
- `audit` / `triage` can send target accessions, full InChIKeys to PubChem, and connectivity prefixes to ChEMBL. **BindingDB is queried target-centrically by UniProt accession and matched locally.**
- Keep structures in a `smiles` column and local labels in a separate `id` column; pass `--name-col` only for public names you intend to look up.
- `patents` sends **full SMILES** to SureChEMBL.
- `check-pose`, `check-shortcut`, `score-swap`, and `medchem` run **100% offline**.

## Command Map

| Task | Command | Network? |
|---|---|---|
| Triage a ranked hit list (CSV/TSV/SMI/SDF/Parquet) into CSV + offline HTML | `litmus triage --uniprot <ACC> --input hits.csv --output out.csv --html report.html` | Yes |
| Deep evidence & interference audit on one `(human UniProt, compound)` | `litmus audit --uniprot <ACC> --compound "name:pirfenidone" --json` | Yes |
| Check 26 NIH/NCGC direct assay-interference counter-screens | `litmus interference --compound "name:pirfenidone"` | Yes |
| 10-check 3D physical/stereochemical pose plausibility on `.cif`/`.pdb`/`.sdf` | `litmus check-pose --pose complex.cif --smiles '<SMILES>' --json` | **Offline** |
| Lint a labeled benchmark CSV for MW/cLogP bias and 2D ECFP4 shortcuts | `litmus check-shortcut --input data.csv --smiles-col smiles --label-col label` | **Offline** |
| Check pre-cutoff RCSB PDB ligand memorization / sequence-homolog leakage | `litmus check-leakage --uniprot <ACC> --input candidates.csv` | Yes |
| Lock a paired intended-vs-control protein-swap manifest | `litmus swap-plan --input data.csv --id-col id --label-col label --intended-uniprot <A> --control-uniprot <B> --output swap_manifest.json` | Yes |
| Score paired intended-vs-control predictions (Boltz-2, Chai-1, GNINA, Vina) | `litmus score-swap --manifest swap_manifest.json --predictions paired.csv --higher-is-better --output comparison.json` | **Offline** |
| Offline RDKit med-chem, Pfizer CNS MPO, targeted vs. indiscriminate warheads | `litmus medchem --compound '<SMILES>' --json` | **Offline** |
| Cross-target selectivity, tested analogs, vendor buyability, patents, lit notices | `litmus selectivity`, `litmus analogs`, `litmus buyability`, `litmus patents`, `litmus audit-lit` | Yes |

## Core Workflows

### 1. Post-docking / post-cofolding hit-list triage

Accepts CSV, TSV, SMI, SDF, `.sdf.gz`, or Parquet. Keep SDF when you have 3D coordinates (Litmus uses the mol block for identity and preserves conflicting tags under `sdf_tag_*`).

```bash
litmus triage \
  --uniprot P15428 \
  --input hits.csv \
  --cns-mpo \
  --selectivity \
  --output audited_hits.csv \
  --html triage_report.html
```

Inspect `litmus_verdict`, `litmus_coverage_complete`, and `litmus_rationale` in `audited_hits.csv`, or open `triage_report.html` (self-contained, works offline).

Key fail-closed verdicts:
- `CONFIRMED_ACTIVE` / `KNOWN_INACTIVE` — prior experimental evidence exists (including raw PubChem qHTS inactives absent from ChEMBL).
- `PRIMARY_SCREEN_ACTIVE_UNCONFIRMED` — single-tier screen hit still needing confirmatory follow-up.
- `PRIOR_INCONCLUSIVE_UNRESOLVED` — ambiguous curves; inspect interference counter-screens before trusting or discarding.
- `CONFLICTING_EXPERIMENTAL_EVIDENCE` — comparable positive and negative records disagree; inspect assay protocols.
- `INCOMPLETE_COVERAGE` — an upstream query failed or hit a cap (`coverage.failed_queries`); **never** treat as "untested".
- `GENUINELY_UNTESTED_IN_SEARCHED_SOURCES` — zero single-API records across all searched sources with complete coverage.

Always read `functional_activity_confirmed`, `biophysical_binding_confirmed`, and `structural_direct_contact_confirmed` independently. Litmus quarantines multi-API fixed-dose mixtures sharing a connectivity block (so a co-formulation cannot masquerade as single-drug activity) and maps PDB heavy-atom contacts at residue level in the biological assembly.

### 2. Offline 3D pose plausibility check

Verify docked or cofolded poses before trusting predicted affinity scores:

```bash
# Combined complex (.cif / .pdb) from Boltz-2 / Chai-1 / AF3
litmus check-pose --pose complex.cif --smiles 'Cc1ccc(=O)n(-c2ccccc2)c1' --json

# Separate docked pose (.sdf) + receptor (.pdb / .cif) from Vina / GNINA / DiffDock
litmus check-pose --pose docked.sdf --receptor receptor.pdb --smiles '<SMILES>' --json
```

Checks connectivity/bond-order preservation against the input SMILES, stereochemistry, steric clashes, internal ligand strain (local `< 5.0` kcal/mol, global `< 10.0` kcal/mol defaults), and optional covalent warhead geometry (`--covalent-residue A:CYS797`).

### 3. Virtual-screening benchmark audit & paired protein swap

```bash
# 1. Offline property-null (MW/cLogP/TPSA/RotB), PAINS balance, and 5-fold scaffold-CV ECFP4 check
litmus check-shortcut --input candidates.csv --smiles-col smiles --label-col label

# 2. Pre-cutoff RCSB PDB ligand similarity and sequence-homolog leakage
litmus check-leakage --uniprot Q96KQ7 --input candidates.csv

# 3. Lock a paired intended-vs-control protein-swap manifest (checks control inactivity & PDB overlap)
litmus swap-plan --input candidates.csv --id-col id --label-col label \
  --intended-uniprot Q96KQ7 --control-uniprot P15428 \
  --output swap_manifest.json

# 4. Score intended vs. control model predictions (paired ΔAUROC + bootstrap 95% CI)
#    Use --lower-is-better for Vina/Glide kcal/mol; --higher-is-better for Boltz-2/GNINA probabilities.
litmus score-swap --manifest swap_manifest.json \
  --predictions paired.csv --higher-is-better --output comparison.json
```

Inspect both Intended AUROC and Control AUROC alongside paired ΔAUROC (a positive ΔAUROC from an inverted control AUROC `< 0.5` is not target selectivity). Use `--allow-exploratory` only when explicitly documenting an exploratory run on an `ON_HOLD` manifest.

### 4. Python API and MCP server

```python
from litmus_bio import audit_compound_target, check_benchmark_shortcuts

result = audit_compound_target("P15428", "pirfenidone")
print(result.verdict, result.coverage.direct_evidence_complete)
for failure in result.coverage.failed_queries:
    print(failure.source, failure.error)
```

For MCP clients, `pip install litmus-bio` exposes an 11-tool server via `litmus-mcp` (`{"mcpServers": {"litmus-bio": {"command": "litmus-mcp"}}}`).

## Caveats and Scope

- Target-scoped online commands (`audit`, `triage`, `selectivity`, `analogs`, `swap-plan`, `check-leakage`) target **human single-protein UniProt accessions**; offline commands (`check-pose`, `check-shortcut`, `score-swap`, `medchem`) work on any small-molecule dataset regardless of organism.
- `litmus patents` surfaces patent prior-art leads for review; it does not establish freedom to operate.
- `litmus buyability` reports PubChem vendor listings and SA score; it does not guarantee stock availability.

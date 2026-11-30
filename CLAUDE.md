# ProteinModelling1 — orientation for a new session

Computational study of the JAK family (JAK1, JAK2, JAK3, TYK2): domain conformational states, and
classification of every possible missense variant.

## Read before doing anything

**[`archive/PROJECT_HANDOVER.md`](archive/PROJECT_HANDOVER.md)** — the timeline, approaches, key
findings, and the traps that cost real time. If you read one file, read that one.

Then, depending on the task:

| task | read |
|---|---|
| anything structural | [`reference_states.md`](reference_states.md) — state definitions and reference values |
| anything about ΔΔG | [`data/ddg/survey/DDG_METHODS_SURVEY.md`](data/ddg/survey/DDG_METHODS_SURVEY.md) |
| installing or running a ΔΔG method here | [`data/ddg/survey_claudesci/ddg_build_review.md`](data/ddg/survey_claudesci/ddg_build_review.md) |
| building an HTML report | [`JAK2/clustering/jak2_build_html.md`](JAK2/clustering/jak2_build_html.md) |
| one protein's clustering | that protein's `clustering/README.md` |
| molab, marimo, background jobs | [`archive/session_memory/`](archive/session_memory/) — the operational lessons, one per file |

## Five things that will bite you

1. **"Open/closed" means three different things** in this literature. We *always* mean the
   ~80 Å JH2–JH1 domain arrangement — never the G-loop, never DFG-in/out. See
   [`open_close/open_close_inf.md`](open_close/open_close_inf.md).
2. **Structure filenames lie.** `selected_open.pdb` / `selected_closed.pdb` were chosen with a
   weak metric: 41 of 71 JAK2 files and 14 of 30 JAK3 files are mislabelled. **Always re-measure**
   — superpose JH2 and take the JH1 RMSD; centroid distance alone admits compact-but-wrong
   structures.
3. **ΔΔG signs are opposite.** Ours is `ΔΔG = ΔG_WT − ΔG_mut`, so **negative = destabilising**.
   FoldX, ThermoMPNN and every published method use the opposite. This has caused an inverted
   AUC once already.
4. **`ddg_delta` does not work** — chance AUC on four proteins, and it does not reproduce between
   model pairs (r = 0.074). Do not add it to anything.
5. **dbNSFP has a hard ~31% ceiling** on amino-acid substitutions (it is keyed on nucleotides),
   and the covered subset is not random. Use the AlphaMissense / ESM-1b source releases for full
   coverage, and stratify any enrichment analysis by reachability.

## Conventions in this repo

- Every feature or pipeline script has a `*_info.md` beside it recording **the errors hit, the
  alternatives considered, timings and sizes** — not just the happy path. Keep that up.
- Reports are **self-contained HTML**: libraries and images inlined, no CDN, no sibling
  dependency. Verify by rendering from an unrelated directory before committing.
- Numbers in prose come from a committed JSON, never typed by hand.
- Commit messages carry the reasoning, not just the change.

## Machine and environment

- **PyRosetta 2026.39 is installed** at `/opt/anaconda3` — `import pyrosetta` works from the
  default `python3`. Do not re-download.
- `~/protvar/foldx_energy_2025.02.10.csv.gz` — the full 1.5 GB ProtVar FoldX dump, **outside the
  repo**. `ftp.ebi.ac.uk` is unreachable from this host, so it cannot be re-fetched.
- `~/.env` holds `ALPHAGENOME_API_KEY`. Verify credentials with `grep -sq "^NAME=" ~/.env` —
  never print them.
- **macOS TCC blocks `~/Downloads`** (and originally `~/Documents`, which is why the repo lives
  at `~/ProteinModelling1`). Ask the user to move a file out if you need to read it.
- Roughly **2.4 GB of raw run outputs live outside the repo** (`~/JAK*_*`, `~/ddg_*`). They are
  **not in git** and are not recoverable from it; the repo holds the derived results and the
  scripts that produced them.

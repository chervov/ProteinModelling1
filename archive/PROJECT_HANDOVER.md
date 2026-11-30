# Project handover — JAK family computational campaign

*Written 30 November 2026, for a Claude session starting cold. Everything here is reconstructed
from the repository's own record (1,802 commits, 9 Oct – 5 Nov 2026) plus direct memory of
3–5 November. Nothing is remembered from before the repo began.*

**Read this first, then the three files named in §8.** The numbers themselves are in §9, and
[`handover_bundle.zip`](handover_bundle.zip) carries 103 scripts, 27 result files and 42 reports —
everything needed to rerun or re-derive any of it.

---

## 1. What the project is

Two questions about the JAK family (JAK1, JAK2, JAK3, TYK2), pursued in that order:

1. **Conformational** — can structure prediction recover the open and closed (autoinhibited)
   arrangements of the FERM–SH2–JH2–JH1 domains, and do disease variants shift the balance?
2. **Variant classification** — reproduce the Jeanpierre/Debeaupuis clustering of all possible
   missense variants, then extend it to the other three paralogs.

The two meet at one feature: **dual-state ΔΔG**, the stability change computed in each
conformation. That feature is why the structural work mattered to the clustering — and §4 is the
story of it not working.

**Critical terminology.** "Open/closed" means at least three different things in this literature:
the G-loop (~few Å), DFG-in/out (~10 Å), and **the JH2–JH1 domain arrangement (~80 Å)**. *This
project always means the third.* `open_close/open_close_inf.md` sets this out; getting it wrong
makes published numbers look comparable when they are not. 4OLI is autoinhibited in our sense yet
`DFGin-BLAminus` — active — in the DFG sense.

---

## 2. Timeline

| period | commits | phase |
|---|--:|---|
| 9–12 Oct | 7 | repo set up |
| 13–19 Oct | 227 | **OpenFold conformational campaign** begins: MSA-depth scans, templates, variants |
| 20–26 Oct | 882 | peak: 60-hour autonomous runs, the family-wide re-scoring, dual-state ΔΔG for TYK2 and JAK1 |
| 27 Oct – 2 Nov | 498 | top-10 protein reports, JAK2 24-variant panel, AlphaGenome |
| 3–5 Nov | 188 | **clustering for all four proteins**, ΔΔG for JAK2/JAK3, method survey |
| 5–30 Nov | 0 | nothing |

---

## 3. Approaches used

**Structure prediction.** OpenFold with *guided recycling*, run on molab CPU/GPU sandboxes. The
two knobs that mattered: **MSA depth** (32/64 up to 512/8192) and **templates**. AF3 via the
public server for some pairs. AlphaFold DB models as references.

**Conformational scoring.** Started with **domain-centroid distances** (FERM–JH1, JH2–JH1), moved
to **JH1 RMSD after superposing JH2** — the measure that says *which* arrangement rather than how
extended. This change was decisive and is the single most important methodological lesson
(see §5.1).

**Variant clustering.** Gower distance (handles missingness without imputation) + semi-supervised
K-means with pinned seeds, 11 features: ESM-1b, AlphaMissense, CADD, SIFT, ClinPred, PolyPhen-2,
BLOSUM62, FoldX, and the three dual-state ΔΔG columns.

**ΔΔG.** PyRosetta dual-state, `ΔΔG = ΔG_WT − ΔG_mut` so **negative = destabilising** — the
opposite of FoldX and every published method. ~25 min FastRelax per state, ~40 min for a whole
protein at 30,000 variants/h.

---

## 4. Key findings

### 4.1 Conformational (October)

- **The closed state is template-induced, not predicted.** 2 of 276 template-free structures land
  within 15 Å of a closed reference, against **47 of 47** when 4OLI is supplied.
- **pLDDT is blind to the arrangement.** Median pLDDT 80.2 closed / 80.4 open / 80.1 for
  structures >15 Å from anything known — an interquartile width of 0.7 points across 323
  structures spanning 39–95 Å. The pooled correlation with distance-to-reference is **Simpson's
  paradox**: depth drives both. Consequence: the pLDDT-based objective at the heart of "guided
  recycling" contributes nothing to the conformational result. The honest description of the
  method is *MSA subsampling plus external-reference classification*.
- **The variant effect is real and large.** TYK2 V678F takes wild type from 8% to 75% canonical
  open at 64/256; V678A and V678I survive correction too.
- **JAK1 produced a third arrangement** — neither open nor closed, 4.9 Å from **7T6F**, the
  cryo-EM *active dimer*, against 47 Å from open and 83 Å from closed. Only at shallow MSA
  (64/256, 96/384); it vanishes at 128/512 and deeper. A **positive control** — 7T6F is itself a
  JAK1 structure — not a discovery. See `JAK1/third_structure/`.
- **There is no experimental multi-domain structure for JAK2, JAK3 or TYK2 at all.** 7T6F and
  8EWY are mouse **JAK1** (98.0% identity to JAK1_MOUSE vs 43.1% to JAK2); an earlier note had
  them as JAK2. Every closed-state number for the other three is against a prediction or a
  cross-paralogue JAK1 structure.
- **AlphaFold's default state is not constant across the family**: AFDB is **open** for JAK1 and
  JAK2, **closed** for JAK3 and TYK2. Never reuse an AFDB model as a reference for a given state
  without measuring it.

### 4.2 Clustering (November)

| | variants | external validation |
|---|--:|---|
| JAK1 | 21,926 | ARI 0.49 vs the paper's EV1 |
| JAK2 | 21,508 | 19/21 ClinVar · gnomAD MH OR 1.54 |
| TYK2 | 22,553 | **DMS, AUC 0.64–0.68** — the only real calibration |
| JAK3 | 21,356 | 40/41 ClinVar |

- **gnomAD depletion is 1.52–1.54 on all three** where measured — same scale, strikingly
  consistent, and *modest*.
- **TYK2's DMS is the honest calibration**: AUC 0.64–0.68 against 22,536 measurements. The
  clustering carries genuine signal and is **not** a sharp predictor. Abundance (0.683) beats
  interferon signalling (0.636), so the features track folding better than function.
- **JAK3's 40/41 is an easier question, not a better method.** JAK3's pathogenic variants are
  *loss* of function (SCID); JAK2's are *gain*. Every feature asks "does this break the protein".
- **AlphaMissense systematically misses gain-of-function variants** — median 0.332 for known-GOF
  JAK2 equivalents against 0.684 for all substitutions; V617F sits at the 37th percentile. Any
  screen for activating variants built on it misses roughly half.

### 4.3 ΔΔG (the negative result that matters most)

- **`ddg_delta` does not work.** AUC vs the clustering: JAK1 0.4966, JAK2 0.499, TYK2 0.502,
  JAK3 0.527 — chance on four proteins. And on JAK2, computed on **two independent model pairs**,
  the values do not reproduce: **r = 0.074**, while `ddg_closed` and `ddg_open` reproduce at
  r ≈ 0.88. It is a difference of two large, nearly identical numbers, so it is numerical noise,
  and noise does not survive a change of structures. **Do not use it.**
- Adding all three ΔΔG features to the JAK2 clustering changes **192 of 21,508 labels**
  (ARI 0.964). Switching which model pair supplies them changes **21**.
- **RSA alone beats every ΔΔG method** at separating the clusters, on all four proteins
  (AUC 0.765–0.816 vs 0.711–0.791), and correlates with ThermoMPNN at 0.59 where PyRosetta
  manages 0.54. Consistent with RSALOR (Tsishyn/Pucci/Rooman 2025) — but **our RSA is downloaded,
  not computed**, so this is not an independent reproduction.
- **The four-residue outlier tail resolved.** Proline is a **Rosetta-only wholesale shift**
  (median X→P is +20.28 IQR from its own median, with 0.0% beyond its own p99 — an offset, not a
  tail). W/Y/F are a **genuine shared tail** — 6.0/4.4/3.0% above Rosetta's own p99 against
  6.0/4.5/2.2% above FoldX's. I/V/L were a false positive of an absolute threshold.
  **Use medians for Rosetta, never means** (overall −4.16 vs −54.97).
- Against the TYK2 DMS, **sequence predictors beat the stability methods even on the abundance
  arm**: AlphaMissense 0.42, ThermoMPNN 0.30, RSA 0.29, FoldX 0.28, Rosetta 0.26.
- A **parallel session reached the same conclusion independently** on the 24-variant JAK2 panel
  with six methods: inter-method Spearman **0.47–0.70** (ours, proteome-wide: 0.52–0.70), and only
  **2 of 23 variants exceed the error bar of the method that produced them**. Two surveys, two
  scopes, same answer: these methods agree moderately and resolve little at the single-variant
  level.

---

## 5. Bottlenecks, traps and dead ends

### 5.1 Measurement traps — the expensive ones

- **Domain-centroid distance alone cannot classify a conformation.** JH2–JH1 separates closed
  (38–40 Å) from open (45–46 Å) by only ~7 Å. FERM–JH1 is better (~42 vs ~93) but admits
  *compact-but-wrong* structures: 21 JAK2 and 3 JAK3 models are compact yet 15–30 Å from the
  autoinhibited arrangement. **Always superpose JH2 and measure JH1.**
- **Filenames lie.** `selected_open.pdb` / `selected_closed.pdb` were chosen with the weak JH2–JH1
  metric: **41 of 71 JAK2 files and 14 of 30 JAK3 files are mislabelled.** Re-measure everything.
- **Simpson's paradox twice.** In the pLDDT/arrangement correlation (depth drives both) and in the
  gnomAD enrichment (dbNSFP reachability drives both; pooled OR 2.89 → MH 2.32 for JAK1,
  1.96 → 1.54 for JAK2). Always stratify.
- **Circular validation.** Per-feature AUCs against a clustering built from those features
  describe the split, they do not test it. ARI stratified by AlphaMissense was circular for the
  same reason (0.786 → 0.639/0.679 on external splits).

### 5.2 Data traps

- **dbNSFP is keyed on nucleotides**, so most amino-acid substitutions have no row: a hard
  **~31% ceiling**, not a fetching failure, and the covered subset is *not random*. Use the
  AlphaMissense and ESM-1b source releases for full coverage.
- **ΔΔG sign conventions are opposite** between our Rosetta and everything else. Getting it
  backwards once produced AUC 0.26 instead of 0.74.
- **Python's falsy-zero trap**: `ex.af or ge.af` silently drops a legitimate 0.0.
- One source file carries **wt→wt rows**, one per position — these inflated a JAK1 count from
  21,926 to 23,080.
- **S755R, not R755S** — position 755 is already S. **Shan and D.E. Shaw are different papers.**

### 5.3 Infrastructure

- **molab sandboxes expire at ~4 h with HTTP 410**, and at most 2 (possibly 4) notebooks run at
  once — opening a third silently kills the oldest. Every long run needs incremental collection to
  git; two sandboxes were lost before that was in place.
- **An open molab browser tab renames the marimo session and detaches a running controller.**
- **Probing a busy marimo kernel kills the running cell.**
- **PyRosetta is installed locally** (`/opt/anaconda3`). For runs over ~3 h this beats molab
  outright: 6 workers instead of 18, but no 4-hour death. This was discovered late.
- **macOS `multiprocessing` defaults to spawn, not fork.** `pipeline/ddg/worker.py` had only ever
  run on Linux; on the Mac the child processes never inherited the pose globals and the first
  JAK2 ΔΔG run produced **0 variants from 2,264 positions while reporting success**. Fixed with a
  Pool initializer, plus a guard so a job producing nothing no longer writes its DONE flag.
- **`ftp.ebi.ac.uk` is unreachable from this machine** while `www.ebi.ac.uk` returns 200. The full
  1.5 GB ProtVar FoldX file was downloaded 28 Oct and lives at `~/protvar/` — outside the repo.
- **macOS TCC blocks `~/Downloads` and (originally) `~/Documents`.** The repo was moved to
  `~/ProteinModelling1` for this reason. Sandbox reach differs between sessions: `~/ddg_jak2`,
  `~/ddg_jak3` and `~/ddg_overnight` were readable from one session and blocked from another.
- **Installing packages may be blocked.** `pip install rsalor` was refused by the sandbox
  classifier, which is why RSA was never reproduced locally. The ThermoMPNN, RaSP and `rsalor`
  source trees that once existed on this host are **gone** and would need reinstalling.

### 5.4 Abandoned

- **A hand-built biophysical ΔΔG approximation** (`data/ddg/ddg_approximation.md`) — reviewed and
  **rejected**: it cannot predict a stabilising mutation and carries no stability information
  against four established methods. Nothing depends on it.

---

## 6. What is still open

1. **`ddg_delta` is dead** — the conformational feature does not work. The one untested variant:
   a difference restricted to the **JH1–JH2 and JH1–FERM interface residues**, where the
   environment actually changes between states. That is a different feature from the paper's.
2. **Reproduce RSA and run RSALOR ourselves.** Both are currently downloaded or of unverified
   provenance. This is the one headline resting on provenance we cannot check.
3. **Consider replacing Rosetta with ThermoMPNN** in the feature set: better AUC, no outlier tail,
   100% coverage, no compute.
4. **No PAE for our OpenFold runs** — `model_1` emits none; `model_1_ptm` would.
5. **The gnomAD enrichment is not CpG-mutability controlled** (CpG sites mutate ~10× faster).
6. **PolyPhen-2 HumVar vs HumDiv was never resolved** — they disagree on 23.4% of JAK2 variants
   and the paper does not say which it used.

---

## 7. Where things live

| path | what |
|---|---|
| `{JAK1,JAK2,JAK3,TYK2}/clustering/` | one complete pipeline each: `build_*.py` per feature, `cluster_*.py`, analysis, figures, HTML + md reports |
| `*/clustering/protein_models/` | structures, geometry, PAE, self-contained 3Dmol viewers |
| `JAK1/third_structure/` | the 7T6F match, with its own page |
| `data/ddg/` | raw ΔΔG for all five runs, the runbook, the approximation and its rejection |
| `data/ddg/survey/` | **the cross-method ΔΔG survey** — proteome-wide, four proteins: correlations, RSA, the outlier analysis |
| `data/ddg/survey_claudesci/` | **companion survey from a parallel session** — the 24-variant JAK2 panel scored by *six* methods, including three the other survey lacks (mCSM-Stability, DDMut, RSALOR) and an independent Rosetta `cartesian_ddg` run. Also `ddg_build_review.md`, which records how to install and run each method **on this exact machine** |
| `pipeline/ddg/worker.py` | the ΔΔG worker |
| `open_close.md`, `open_close/`, `reference_states.md` | how to tell the states apart, with reference values |
| `conclusions_*.md`, `summary_*.md` | the October running log, chronological |
| `literature/`, `external_data/ddg_literature.md` | reading list; 33 CrossRef-resolved DOIs |
| `archive/session_memory/` | **16 operational lessons** copied from Claude's persistent memory, which normally lives outside the repo — molab/marimo traps, background-job handling, dbNSFP, PyRosetta |
| `*/clustering/jak2_build_html.md` | **how to build the reports, and seven ways it went wrong** |
| `~/protvar/` (outside repo) | the 1.5 GB ProtVar FoldX download |

---

## 7b. What is NOT in the repository

A restart on **this** machine is fine. A restart elsewhere is not, and the difference is worth
knowing:

| not in git | where | recoverable? |
|---|---|---|
| ~2.4 GB of raw run outputs | `~/JAK*_*`, `~/ddg_jak2`, `~/ddg_jak3`, `~/ddg_overnight` | **no** — the repo holds the derived results and the scripts, not the raw model outputs |
| ProtVar FoldX dump, 1.5 GB | `~/protvar/foldx_energy_2025.02.10.csv.gz` | **no** — `ftp.ebi.ac.uk` is unreachable from this host; a JAK extract (89,927 rows) *is* committed |
| `ALPHAGENOME_API_KEY` | `~/.env` | yes, from the AlphaGenome account |
| PyRosetta install | `/opt/anaconda3` | yes, but it is a large download and a licence |
| ThermoMPNN / RaSP / `rsalor` source trees | — | **already gone**; reinstall per `survey_claudesci/ddg_build_review.md` |

The repo itself is **9.7 GB**, mostly committed run data under `*/runs/`.

## 8. If you are a new session, read these three first

1. **`reference_states.md`** — the state definitions, reference values and the "vs AF2 means
   opposite things in different proteins" trap. Without it you will mis-classify structures.
2. **`data/ddg/survey/DDG_METHODS_SURVEY.md`** — what every ΔΔG method is worth here, and why
   `ddg_delta` was abandoned.
3. **`summary_20261022.md`** — the October campaign at its peak, including the three
   "not what we thought" findings and the corrections made.

If your task is ΔΔG specifically, add **`data/ddg/survey_claudesci/ddg_build_review.md`**: it is a
verified install-and-run guide for this host, and it records what is *gone* (ThermoMPNN, RaSP and
`rsalor` source trees) as well as what is present.

Then, for whichever protein you are working on, that protein's `clustering/README.md`.

**Two habits this project learned the hard way:** measure rather than trust a filename or a
remembered number, and write down the errors alongside the results — most of the `*_info.md` files
exist because a plausible-looking answer turned out to be wrong, and the record of *how* is worth
more than the answer.

---

## 9. Results appendix — the numbers themselves

Everything below is in [`handover_bundle.zip`](handover_bundle.zip) as machine-readable JSON, and
in the repository in full. Reproduced here so the handover stands alone.

### 9.1 The four clusterings

| | JAK1 | JAK2 | JAK3 | TYK2 |
|---|--:|--:|--:|--:|
| variants | 21,926 | 21,508 | 21,356 | 22,553 |
| C1 tolerant / C2 damaging | — | 7,910 / 13,598 | 9,436 / 11,920 | 9,144 / 13,409 |
| iterations | — | 10 | 10 | 8 |
| seed sensitivity | — | 0.9996–1.0000 | 0.9996–0.9999 | 0.9999 |
| gnomAD pooled OR | — | 1.97 | 1.70 | 1.84 |
| **gnomAD Mantel–Haenszel OR** | — | **1.54** | **1.53** | **1.52** |
| ClinVar correct | — | 20/21 | 40/41 | 20/23 |
| ClinVar, excluding seeds | — | 10/11 | 30/31 | — |

Seeds are ClinVar-derived, so they inflate the raw ClinVar score; the excluding-seeds row is the
honest one. JAK1 is measured against the paper's EV1 instead (ARI ≈ 0.49).

### 9.2 Per-feature AUC against the clustering (circular — these built it)

| feature | JAK1 | JAK2 | JAK3 | TYK2 |
|---|--:|--:|--:|--:|
| CADD | 0.928 | 0.955 | 0.957 | 0.973 |
| PolyPhen-2 | — | 0.964 | 0.959 | 0.979 |
| ClinPred | — | 0.951 | 0.972 | 0.980 |
| AlphaMissense | 0.886 | 0.942 | 0.925 | 0.935 |
| ESM-1b | 0.892 | 0.921 | 0.860 | 0.895 |
| SIFT | — | 0.898 | 0.904 | 0.908 |
| **RSA** *(not a feature)* | **0.782** | **0.765** | **0.767** | **0.816** |
| ThermoMPNN *(not a feature)* | 0.745 | 0.764 | 0.762 | 0.791 |
| FoldX | 0.719 | 0.742 | 0.749 | 0.752 |
| ΔΔG closed | 0.744 | 0.713 | 0.712 | 0.746 |
| ΔΔG open | 0.742 | 0.717 | 0.714 | 0.742 |
| **ΔΔG delta** | **0.497** | **0.499** | **0.527** | **0.502** |

**RSA — which is not a clustering feature — outranks every ΔΔG method on every protein.**

### 9.3 Method agreement (Spearman, oriented so + = more damaging)

| | JAK1 | JAK2 | JAK3 | TYK2 |
|---|--:|--:|--:|--:|
| Rosetta ↔ ThermoMPNN | 0.517 | 0.539 | 0.533 | 0.539 |
| Rosetta ↔ FoldX | 0.527 | 0.544 | 0.558 | 0.555 |
| FoldX ↔ ThermoMPNN | 0.690 | 0.697 | 0.702 | 0.689 |
| **RSA ↔ ThermoMPNN** | **0.589** | **0.595** | **0.582** | **0.608** |
| RSA ↔ Rosetta | 0.488 | 0.495 | 0.486 | 0.514 |

A parallel session scored the 24-variant JAK2 panel with six methods and got inter-method
Spearman **0.47–0.70** — same answer from a different scope.

### 9.4 ΔΔG delta does not reproduce (JAK2, two independent model pairs)

| quantity | Pearson r | Spearman ρ | median \|diff\| |
|---|--:|--:|--:|
| ΔΔG closed | 0.893 | 0.928 | 0.73 |
| ΔΔG open | 0.870 | 0.906 | 1.02 |
| **ΔΔG delta** | **0.074** | **0.155** | 1.39 |

Median `delta` is **−0.003**: it is a difference of two large, strongly correlated numbers, so it
is numerical noise — and noise does not survive a change of structures.

### 9.5 The per-residue outlier tail (JAK2)

Raw means, no clipping. **Rosetta: negative = destabilising. FoldX/ThermoMPNN: positive.**

| alt | Rosetta mean | Rosetta median | FoldX mean | TMPNN mean |
|---|--:|--:|--:|--:|
| **P** | −198.51 | **−215.10** | 3.47 | 1.88 |
| **W** | −197.45 | −7.78 | 4.07 | 0.70 |
| **Y** | −164.51 | −6.23 | 3.35 | 0.71 |
| **F** | −130.33 | −5.73 | 2.32 | 0.64 |
| *overall* | *−54.97* | *−4.16* | *2.17* | *0.97* |

Scale-free (share above each method's **own** 99th percentile; 1.0% is flat):

| alt | Rosetta | FoldX | ThermoMPNN |
|---|--:|--:|--:|
| W | 6.0% | **6.0%** | 0.0% |
| Y | 4.4% | **4.5%** | 0.0% |
| F | 3.0% | **2.2%** | 0.0% |
| P | 0.0% ← *z = +20.28, the whole distribution has moved* | 0.0% | 4.2% |

**Aromatics are a shared, genuine steric tail. Proline is a Rosetta-only offset, not a tail.**

### 9.6 Against the only experimental data (TYK2 DMS, 22,516 variants)

| method | abundance \|ρ\| | IFN 100 U \|ρ\| |
|---|--:|--:|
| **AlphaMissense** | **0.418** | **0.341** |
| CADD | 0.375 | 0.253 |
| ESM-1b | 0.362 | 0.291 |
| PolyPhen-2 | 0.339 | 0.256 |
| ThermoMPNN | 0.295 | 0.268 |
| RSA | 0.288 | 0.262 |
| FoldX | 0.275 | 0.275 |
| Rosetta closed | 0.261 | 0.230 |
| ΔΔG delta | 0.010 | 0.006 |

**Sequence predictors beat the stability methods even on the abundance arm** — which is close to a
direct readout of folding stability, i.e. exactly what ΔΔG computes.

### 9.7 Structures: the three states

| | FERM–JH1 | JH1 vs closed ref, after JH2 fit |
|---|--:|--:|
| closed / autoinhibited | 40–45 Å | 0 |
| **active dimer (7T6F-like)** | **~84 Å** | 81–83 Å |
| open | 92–94 Å | 80–82 Å |

Open and closed are ~81 Å apart on the arrangement metric; the active dimer is **46 Å from open**
and 81–83 Å from closed — a genuinely third state. Two independent closed references (a homology
model and the 4OLI crystal of a different paralogue) agree to **4.1 Å**, which calibrates the
metric.

**AlphaFold DB:** open for JAK1 (92.2 Å) and JAK2 (93.8 Å), **closed** for JAK3 (41.5 Å) and TYK2
(39.7 Å). AFDB FERM–JH1 PAE: JAK3 18.5 → JAK2 21.0 → TYK2 23.1 → JAK1 25.8 Å, against a ~31 Å
ceiling.

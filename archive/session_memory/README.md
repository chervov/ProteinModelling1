# Session memory — operational lessons

Claude's persistent memory files for this project, copied here on 30 November 2026 so they travel
with the repository. They normally live outside it, in
`~/.claude/projects/-Users-chervov/memory/`, where a session on another machine would never see
them.

**Kept readable rather than zipped on purpose** — these are short, and they are only useful if
someone greps them.

Each is one fact, with a `**Why:**` and `**How to apply:**`. Most exist because something went
wrong once. Two memories on this machine are *not* copied here because they belong to an unrelated
project (a CayleyPy/Kaggle combinatorics codebase).

The condensed version of what matters most is in
[`../PROJECT_HANDOVER.md`](../PROJECT_HANDOVER.md) §5.

### molab / marimo infrastructure

| memory | what it says |
|---|---|
| [`marimo-cell-ids-not-stable-across-sessions`](marimo-cell-ids-not-stable-across-sessions.md) | Marimo cell IDs are reassigned fresh each session, so never assume an ID from a previous session still maps to the same cell |
| [`marimo-notebook-globals-persist-across-experiments`](marimo-notebook-globals-persist-across-experiments.md) | A molab/marimo notebook keeps config globals from the previous experiment; a controller must rewrite EVERY config key each run, not only the ones that |
| [`molab-agent-token-is-account-scoped`](molab-agent-token-is-account-scoped.md) | A molab agent token works for ANY sandbox on the account, so recovering a dead molab notebook never needs the \"Connect your agent\" dialog or a rende |
| [`molab-browser-tab-breaks-controller-session`](molab-browser-tab-breaks-controller-session.md) | Keeping a molab tab open while a controller runs renames the marimo session and detaches the controller from its running job |
| [`molab-gpu-free`](molab-gpu-free.md) | Molab provides GPU compute for free, so cost is not a concern there |
| [`molab-sandbox-lifetime-and-recovery`](molab-sandbox-lifetime-and-recovery.md) | molab sandboxes expire at ~4h with HTTP 410; Claude CAN create replacement notebooks itself via Chrome at molab.marimo.io |
| [`molab-two-running-notebooks-limit`](molab-two-running-notebooks-limit.md) | molab allows only 2 running notebooks per account; opening/duplicating/creating a third silently shuts down the oldest running one |
| [`never-probe-busy-marimo-kernel`](never-probe-busy-marimo-kernel.md) | Running execute-code against a busy molab/marimo kernel raises MarimoInterrupt and kills the running cell |

### background jobs

| memory | what it says |
|---|---|
| [`background-checks-must-be-tracked-tasks`](background-checks-must-be-tracked-tasks.md) | Monitoring loops must be launched as tracked background tasks, never detached with &, or they run silently and never wake Claude |
| [`background-job-result-reporting`](background-job-result-reporting.md) | Don't report a background job's outcome from mid-run logs or read files it's still writing |
| [`background-job-timeout-heuristics`](background-job-timeout-heuristics.md) | A fixed retry-count/timeout heuristic for declaring a background job \"crashed\" is a guess, not ground truth — defer to the user's direct correction |

### data and tooling

| memory | what it says |
|---|---|
| [`colab-ok-for-cpu-molab-for-gpu`](colab-ok-for-cpu-molab-for-gpu.md) | Colab is allowed for CPU-only work (it is free there); the \"no new experiments on colab\" rule applies to GPU work, which goes on molab |
| [`dbnsfp-single-nucleotide-only`](dbnsfp-single-nucleotide-only.md) | dbNSFP only holds substitutions reachable by one nucleotide change; any value present on a 2-3 nt substitution is a mis-assigned join and must be blan |
| [`pyrosetta-installed-locally`](pyrosetta-installed-locally.md) | PyRosetta is installed in the local anaconda on this Mac, so ddG runs do not need a molab sandbox |

### working practice

| memory | what it says |
|---|---|
| [`keep-top-level-summary-current`](keep-top-level-summary-current.md) | In the ProteinModelling1 (JAK1/JAK2 OpenFold) project, refresh the top-level dated summary on GitHub as soon as a notable new result arrives, not only |
| [`verify-per-record-provenance`](verify-per-record-provenance.md) | When attributing which source produced a specific data point, check that record's own source field directly — never infer it from what else was proces |

---
name: marimo-notebook-globals-persist-across-experiments
description: "A molab/marimo notebook keeps config globals from the previous experiment; a controller must rewrite EVERY config key each run, not only the ones that experiment uses"
metadata:
  node_type: memory
  type: feedback
  originSessionId: e920d48f-8dd6-4bb0-8f29-c67e766e588d
  modified: 2026-10-21T23:05:43.318Z
---

In the TYK2/JAK molab controllers, `configure(exp)` rewrote `TEMPLATE_RECYCLES` only when
`exp["release"]` was set. The notebook `.py` persists across sandboxes, so once a release run had
been ported, the config cell kept `TEMPLATE_RECYCLES = 3` forever. A later template-free run then
reported `template_recycles: 3`, `matches()` rejected the run's *own finished result*, and the
controller aborted after three attempts — while the inference had in fact completed and written every
PDB. It looked exactly like an inference failure for hours.

**Why:** the notebook is long-lived state, not a fresh process. Any key the controller leaves
unwritten silently inherits the previous experiment's value, and a result-matching check then fails
on a field nobody changed on purpose.

**How to apply:** a controller must write every config key on every experiment. Make keys that may be
absent on a fresh notebook tolerate `n == 0` substitutions rather than skipping them conditionally.
When a run's result is "missing", check the sandbox for `INFERENCE_DONE.json` and the output PDBs
before concluding the computation failed — see [[background-job-result-reporting]] and
[[never-probe-busy-marimo-kernel]] for probing it safely.

Related failure from the same night: each aborted attempt minted a new `RUN_DIR` and re-pushed the
same inference, so 200 run folders held only 138 distinct computations. Dedupe pushed structures by
geometric identity before counting them as independent samples.

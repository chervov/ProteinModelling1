---
name: pyrosetta-installed-locally
description: "PyRosetta is installed in the local anaconda on this Mac, so ddG runs do not need a molab sandbox"
metadata:
  node_type: memory
  type: project
  originSessionId: e920d48f-8dd6-4bb0-8f29-c67e766e588d
  modified: 2026-11-04T08:01:23.091Z
---

PyRosetta is installed locally at `/opt/anaconda3/lib/python3.13/site-packages/pyrosetta`
(PyRosetta-4 2026.39, Apple silicon build) and `import pyrosetta` works from the default
`python3`. The machine has 8 cores / 16 GB.

**Why:** the JAK1/TYK2 dual-state ddG runs were all done on molab CPU boxes, so the reflex is to
reach for a sandbox. For long runs that is the worse option — molab sandboxes expire at ~4 h with
HTTP 410 (see [[molab-sandbox-lifetime-and-recovery]]), which forces the whole collect-and-resume
supervisor machinery. Locally there are 6 usable workers instead of 18, but the run cannot die at
4 hours and needs no browser.

**How to apply:** for a PyRosetta job, check `python3 -c "import pyrosetta"` locally first. Prefer
local for anything expected to run longer than ~3 h; prefer molab only when the parallelism
genuinely matters and the job can be sharded with incremental collection. Reuse
`pipeline/ddg/worker.py` — only `W` and `NPROC` need changing.

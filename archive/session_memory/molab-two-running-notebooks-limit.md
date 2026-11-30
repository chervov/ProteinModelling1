---
name: molab-two-running-notebooks-limit
description: molab allows only 2 running notebooks per account; opening/duplicating/creating a third silently shuts down the oldest running one
metadata:
  node_type: memory
  type: reference
  originSessionId: e920d48f-8dd6-4bb0-8f29-c67e766e588d
  modified: 2026-10-16T10:34:27.606Z
---

On molab (molab.marimo.io), at most 2 notebooks can run at once ("Running N" filter on the notebooks list). Opening, duplicating or creating a third starts its sandbox and silently kills the oldest running sandbox (it returns HTTP 410 Gone). On 2026-10-16 duplicating JAK3_newV2_mutants this way killed the JAK3_newV1 WT run mid-inference.

**How to apply:** before Duplicate / Create / opening any molab notebook, check the Running count on https://molab.marimo.io/notebooks; if it is 2, shut one down first (row "..." menu → "Shutdown notebook") or ask the user. Related: [[molab-gpu-free]].

Also seen the same day: in duplicated or newly created notebooks, Claude-in-Chrome clicks inside the notebook editor iframe (☰ Actions, "Take over") did not register, so the agent token ("Connect your agent") could not be obtained without the user clicking it.


**Correction (2026-10-23):** 4 notebooks were observed Running simultaneously on the molab
dashboard, so the 2-notebook limit stated above is wrong or has since changed. Treat the real
ceiling as unknown and avoid creating notebooks while several are live, since an eviction would
destroy work in progress. See [[molab-sandbox-lifetime-and-recovery]].

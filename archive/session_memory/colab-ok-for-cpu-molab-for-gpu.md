---
name: colab-ok-for-cpu-molab-for-gpu
description: "Colab is allowed for CPU-only work (it is free there); the \"no new experiments on colab\" rule applies to GPU work, which goes on molab"
metadata:
  node_type: memory
  type: feedback
  originSessionId: e920d48f-8dd6-4bb0-8f29-c67e766e588d
  modified: 2026-10-22T12:50:31.631Z
---

The standing instruction "Make all new experiments on molab, do not start new on colab" is about
**GPU** work. On 2026-10-22 the user clarified: *"CPU is free on colab. So for CPU notebooks it is
okay to use colab."*

**Why:** molab gives free GPU but only 2 concurrent notebooks and ~4 h sandbox lifetime, so GPU
capacity is the scarce resource and must not be spent on CPU jobs. Colab's CPU tier is free and
unmetered, so CPU-bound work belongs there and leaves both molab slots free for inference.

**How to apply:** route CPU-bound jobs (PyRosetta ddG, structure analysis, large table builds) to
Colab; keep OpenFold inference and anything GPU-bound on molab. See
[[molab-two-running-notebooks-limit]] and [[molab-sandbox-lifetime-and-recovery]].

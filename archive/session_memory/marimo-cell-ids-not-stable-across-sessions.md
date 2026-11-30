---
name: marimo-cell-ids-not-stable-across-sessions
description: "Marimo cell IDs are reassigned fresh each session, so never assume an ID from a previous session still maps to the same cell"
metadata: 
  node_type: memory
  pinned: false
  originSessionId: bcf7465a-f8a6-4003-8b8e-9ad9b8f93d9f
  modified: 2026-08-19T10:09:38.291Z
---

When pairing with a marimo notebook via the marimo-pair skill (e.g. against a molab sandbox), a notebook's cell IDs (like `Hbol`, `MJUe`) are session-local, not persisted identifiers. Molab (and likely marimo generally) persists the notebook's saved source document, but reopening it in a fresh compute session/sandbox reassigns cell IDs from scratch based on that session's own state and edit history. Two notebook sessions loading the exact same underlying source file can and do end up with different ID-to-content mappings, especially for cells that were inserted or moved (via `create_cell`/`move_cell`) after the notebook's original authoring — the further into the file, the more likely the mapping has drifted from what a prior session used.

The practical failure mode: assuming a memorized cell ID (e.g. "the install cell is `Xref`" from yesterday's session) still refers to the same code in today's fresh session leads to silently running or editing the wrong cell. This caused real bugs — e.g. an ID believed to be a harmless print statement was actually the multi-gigabyte weights-download step, and vice versa.

The fix: in any new session, never trust a memorized ID-to-purpose mapping. Always re-derive it fresh by reading `ctx.cells[cid].code` (or searching cell content for a distinctive string) before running or editing a cell whose identity matters, even if the same notebook was worked on in a prior session. When operating across many cells, prefer iterating `ctx.cells` in order and inspecting each cell's actual code rather than hardcoding IDs from memory.

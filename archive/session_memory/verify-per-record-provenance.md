---
name: verify-per-record-provenance
description: "When attributing which source produced a specific data point, check that record's own source field directly — never infer it from what else was processed in the same batch or cycle"
metadata: 
  node_type: memory
  pinned: false
  originSessionId: 7bb7a0e7-f91e-4167-a365-4934ed632cef
  modified: 2026-08-21T17:47:55.183Z
---

When a pipeline merges records from several sources in one pass (e.g. checking several remote job outputs in one cycle, each tagging its contributions with a `_source_version` field) and the user asks which specific source produced a specific improved data point, always look up that exact record's own source field before answering. Don't reason "notebook X was processed in this cycle, so the improvement probably came from notebook X" — multiple sources can be merged in the same pass, and the one that happens to be under discussion is not necessarily the one that produced the specific record in question.

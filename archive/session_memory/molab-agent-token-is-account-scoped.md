---
name: molab-agent-token-is-account-scoped
description: "A molab agent token works for ANY sandbox on the account, so recovering a dead molab notebook never needs the \"Connect your agent\" dialog or a rendering notebook UI"
metadata:
  node_type: memory
  type: reference
  originSessionId: e920d48f-8dd6-4bb0-8f29-c67e766e588d
  modified: 2026-10-16T14:01:27.719Z
---

molab's agent token (from Actions → "Connect your agent") is **account-scoped, not notebook-scoped**. Verified 2026-10-16: the token saved from one notebook connected successfully to `sb-6017012f3a8e348b`, a sandbox created minutes earlier for a *different* notebook copy.

**How to apply:** to recover after a sandbox returns HTTP 410, do not fight the browser for a new token. Duplicate the notebook from the row menu, open the copy (the page often stays blank — irrelevant), read the sandbox id from the page with `[...document.querySelectorAll('iframe')].map(f=>new URL(f.src).host)` (strip the `-session` suffix), check `/health` returns 200, then reuse any existing `.mtok` with the new URL. Recovery takes ~7 minutes.

Related: [[molab-two-running-notebooks-limit]] — still check the Running count before duplicating, since a third notebook silently kills the oldest.

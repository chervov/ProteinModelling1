---
name: molab-sandbox-lifetime-and-recovery
description: molab sandboxes expire at ~4h with HTTP 410; Claude CAN create replacement notebooks itself via Chrome at molab.marimo.io
metadata:
  type: project
---

molab sandboxes die after roughly 4 hours and then answer every request with **HTTP 410**.

**Claude can create replacements itself.** On 2026-10-23 the user corrected an earlier belief that
"the notebook UI won't render for me, so the user must supply the new URL". That was wrong and cost
~8 hours of idle capacity overnight on 2026-10-22. `https://molab.marimo.io/notebooks` loads fine in
Chrome, the account is signed in, and a **"Create a notebook"** button is available.

**Why:** an overnight run that loses its sandboxes stalls until morning unless Claude can either
create new ones or escalate. Both are available; neither was used.

**How to apply:**
- When boxes die mid-run, create replacements via Chrome rather than waiting. This is *safest*
  exactly when it is needed: if every box is already dead there is nothing to evict.
- Do **not** create a notebook while several are running - the account ceiling is unknown and a
  new notebook may evict a live one, destroying work in progress.
- The remaining unknown: a notebook created this way gives an `nb_...` URL, while workers connect
  to `sb-*.sb.molab.run` with a token. Confirm how to read the sandbox URL + token out of a
  self-created notebook before relying on this unattended.
- Also escalate with PushNotification, which reaches the user's phone. See
  [[background-job-result-reporting]] and [[molab-two-running-notebooks-limit]].

**Correction to the old "max 2 notebooks" note:** 4 were observed running simultaneously on
2026-10-23, so that limit is wrong or has changed.

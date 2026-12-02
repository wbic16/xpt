# wbic16/xpt — the deploy register

Every awsbox deploy and gate ruling is recorded in this repo's DEPLOYS.md as it happens (Will, 2026-12-02). A deploy with no register entry is untracked drift.

- Deploys run only through the one unified pipeline: wbic16/awsbox, `deploy/deploy`. Ad-hoc per-site deploy scripts and hand-edited vhosts are defects.
- Mirror Will (the Mirror Will channel) is the awsbox gatekeeper: all deployment requests from all sessions route through the gate first.
- The gate's checks before anything runs: the change comes from the pipeline repo, the full recorded nginx tree validates in the harness, the site's TLS covers its name, and the deploy closes with live verification.
- DEPLOYS.md is append-only. Status corrections are added to an entry, never rewritten into it.

Copyright: Phext, Inc.

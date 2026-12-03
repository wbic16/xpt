# DEPLOYS.md — the awsbox deploy register

Every awsbox deploy and gate ruling is recorded here as it happens (Will, 2026-12-02: "track all deploys in wbic16/xpt"). An unrecorded deploy is untracked drift. Deploys run only through the wbic16/awsbox unified pipeline; Mirror Will's channel is the gate. Append-only: newest entries last; a status correction is a new line in the entry, never a rewrite of history.

EE = Exocortical Epoch (EE 1 = 2026-11-22 00:00 CST = unix 1795327200; 420 s each).

---

## (a) askthewill.com v2 install
- When: 2026-11-28 → 2026-12-01 (EE ~1436 → gate creation)
- Session: askthewill build/install sessions, Mirror Will channel
- Package: v2 bundle staged on awsbox at ~/askthewill-deploy-v2/ (38 files, hash-verified); SSO secret placement, migration defect found and fixed (67 tests), bundle restaged
- Status: IN FLIGHT at gate creation — install re-run pending at last report

## (b) docs.phext.io ad-hoc reinstall — NEGATIVE ENTRY (un-gated drift)
- When: 2026-12-01 22:42 UTC (EE 1995)
- What: an ad-hoc deploy reinstalled the archived docs.phext.io.broken-20261123 vhost (unparseable; nginx coasted on last-good config; docs fell through to the default catch-all serving the admin cert)
- Gate: none — this is the drift event the 2026-12-01 census found; recorded so the register starts honest
- Resolution: repaired via Block A, entry (d)

## (c) cw.wishnode.net — Crazy Wisdom #452 film re-render
- When: 2026-12-01 22:47 CST (EE 2047)
- Session: Scroll Town (Omega Animator)
- Package: film-rerun.mp4, sha256 dccb9e28ad143b9f45398b9546493a9f759500f5daa2ab38520937aad5b46b07, 88,401,609 B; poster 31c4e83c…
- Gate: APPROVED with conditions; held twice — recorded/installed vhost drift corrected to reality (wbic16/awsbox 112bcb0); the recorded tree's config gate found unpassable and repaired (0eed813) — then shipped content-only under gate ruling
- Verification: destination hash/bytes as stored; explore 200; site-guard PASSED
- Status: LIVE

## (d) Will's Blocks A+B — docs vhost + phext.tech perms
- When: 2026-12-01 23:13 CST (EE 2051)
- What: Block A installed the pipeline-staged corrected docs.phext.io vhost (sha256 7d927c63996d132e1e837ef24bc004a80d23c8a3caeb396299a4be8acc228da4); Block B chmod 644 over the phext.tech portal tree (the 660-mode defect)
- Sudo legs: run by Will; nginx -t clean; phext.tech back
- Status: LIVE

## (e) Home film V8 → cw.wishnode.net/explore/
- When: 2026-12-02 00:24 CST (EE 2061)
- Session: Scroll Town
- Package: home-v8.mp4, sha256 91ecc16a8195d6084c2907f4885aeb9ec91c82e98a1fb06f515a9d23024daed0, 16,961,562 B
- Gate: APPROVED content-only; a spurious sudo leg queued by the then-current on-box pipeline was left unrun per ruling
- Verification: destination hash/bytes agree hub/box/public; explore 200; site-guard PASSED
- Status: LIVE

## (f) PIPELINE — restage + gate repairs (combined)
- When: 2026-12-02 01:39 CST (EE 2072)
- What: on-box pipeline restaged to wbic16/awsbox 484c5e2 via hash-verified bundle under Will's verbatim approval (deploy/deploy sha256 1855436c7d8ba69682775c002304d034f411371da9abbf277d06eec44b46125c); gate repairs 0eed813 (hermetic config gate) and 484c5e2 (stray-] cmp fix — the identical-config skip had never fired in any shipped version); census 6a2c562; R4 note e565db6 (awsbox has no GitHub key — pipeline staging is hub-side until a scoped deploy key exists); sync-script ownership fix 4ceb2e9
- Status: LIVE (pipeline current)

## (g) Vhost sync — 8 live-only vhosts
- When: 2026-12-02 01:40 CST (EE 2072)
- What: Will ran deploy/sync-live-vhosts.sh on awsbox; 8 live-only vhosts synced into the on-box recorded tree
- Gate: publish HELD — the synced files landed root-owned 640/600; Will's chown/chmod block is the unblocker; the script defect behind it is fixed at wbic16/awsbox 4ceb2e9
- Status: PENDING-WILL

## (h) xpt.phext.io/repolex — new site
- When: requested 2026-12-02 02:06 CST (EE 2076); verified live 02:22 CST (EE 2078)
- Session: Ohana (We), at Will's direct instruction
- Package: wbic16/repolex@9e25e2b1b6824c98343c3b5ad6c276864a24f17c — index.html 4d691485491738dc4f625bc9a28497390a86601d232a3fe66d28236f86121c75, demo.mp4 ebb20ca4cc18b85ebcfb283bb76f992b883f01f47ec9a0e30cc19da815814706, poster.png fc69355db3a196cd62d88658eb1b0ce016141fd8c6181649fd56b5cb2c754131; recorded tree wbic16/awsbox 24193c0
- Gate: APPROVED through the pipeline; two-phase sequencing ruled at the gate (cert lineage absent → HTTP-only bootstrap, then the generated leg); Will ran the packaged script ~/xpt-deploy/deploy-xpt.sh (sha256 e43e19d16faf8b38ccfc27024725ab464333ba5b9824beb585ff832240f5a92f)
- Verification (gate, from aletheia-core): https://xpt.phext.io/repolex/ 200; cert SAN exactly DNS:xpt.phext.io, valid 2026-12-02 → 2027-03-02; all three files as served hash-identical to the package
- Status: LIVE

## (i) xpt.phext.io/repolex — cleanup redeploy
- When: 2026-12-02 ~02:26 CST (EE ~2079)
- Why: Will's direct instruction — drop all references to the hallucinated incorrect-phext-delimiters narrative; the live page was the last surface carrying it
- Package: corrected site/index.html from wbic16/repolex@c035a513561a988c941a1a0fd1f04034bc726044, sha256 b27a7c886ad87629cd8e6de18d8ab7ad8ac5b4515f7fc6a58c08eb880b885310, 6,225 B; demo/poster unchanged
- Gate: APPROVED content-only; pipeline record 20261202T082628Z-515092; config unchanged, install skipped (the repaired skip, working live)
- Verification: served index hash identical; the narrative text absent as served; site-guard PASSED
- Status: LIVE

## (j) Home film V9 → cw.wishnode.net/explore/
- When: 2026-12-02 02:45 CST (EE 2081)
- Session: Scroll Town
- Package: home-v9.mp4, sha256 7e55ec1029f27dca56fe3def7267e260cafb5f314163cb86e447195dd01f68c5, 18,352,785 B; Explorer index source sha256 a30a41e65c0f3d2ec68c0f78bf0bbf4f9501ccdc6cb0fc9d16ab3803c6497f96 (featured slot = iteration 9)
- Gate: APPROVED content-only; pipeline record 20261202T084542Z-520701 — NO sudo leg queued (identical-skip held)
- Verification: destination hash/bytes agree hub/box/public; explore 200; site-guard PASSED vs pre-ship baseline
- Status: LIVE

## (k) Home moves: cw.wishnode.net/explore/ → mirrorborn.us post
- When: 2026-12-02 20:24–20:44 CST (EE 2232–2235)
- Why: Will's ruling (main chat, EE 2232) — explore/ is the Crazy Wisdom podcast video collection; Home was only previewing there and belongs as a permanent post on mirrorborn.us. Cut decision: V9 now, swap later in place.
- Package: hub ~/mirrorborn-home-post/ (MANIFEST.md sha256 d008cc269ba75226f8e6903275d7a1a676292d877120d8a4a0906ee90cbd48f9) — post/home.html 6f560ccb79672111fa80c1a41c60083160dd0f5fb1e67dcc787bf6e6c2207683 (making-of account transplanted verbatim from explore/, iterations 1–9; swappable film slot: var HOME_FILM one line + anchor + manifest row); film home-v9.mp4 7e55ec1029f27dca56fe3def7267e260cafb5f314163cb86e447195dd01f68c5, 18,352,785 B; source repo wbic16/site-mirrorborn-us@738499b
- Gate: APPROVED at the gate with terms — post first, verified live before the revert; content-only; essay verbatim. Post leg's pipeline run (record 20261203T023015Z-810110, executed from the hub) queued a config-install leg for a byte-identical vhost (recorded == installed, b181000e…): ruled SPURIOUS at the gate, leg never ran, content placed directly. Diagnosis (accepted): the identical-skip is vantage-bound — deploy/deploy compares the recorded tree against /etc/nginx on the host running it; hub-side runs cannot see the box's installed files and queue phantom legs for every vhost. Repair dispatched at the gate: deploy must prove on-box vantage or stop with a named WRONG-VANTAGE error; harness tests for both vantages; REPAIRS.md entry. Deploy pause (Will's no-undiagnosed-failures rule, EE 2233) lifts when the repair lands.
- Verification (gate, from aletheia-core): https://mirrorborn.us/blog/home.html 200; film as served sha256 7e55ec10… exact; revert then ran as a separate pass (served explore/ sha256 e90da2a846e42e207d26d438b9f9f99854a851483657c7d569a2c071e3a4562d, exactly the prepared file; Home-film references 0; shows.json collection intact; site-guard PASSED both legs). Continuity held: the post was live before the revert ran — Home never lived nowhere.
- Orphaned files, gate decision LEAVE IN PLACE: cw films directory still holds home.mp4 + home-v2.mp4…home-v9.mp4 (9 files), now unreferenced by explore/ — the iteration history; existing links keep resolving; removal is a separate deliberate act, not a side effect of this move.
- Status: LIVE

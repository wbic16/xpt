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

## (m) FLEETFIX item 1 — HTTPS repairs in the recorded tree
- When: 2026-12-04 ~01:20–01:40 CST (EE 2479–2480)
- Why: Will's order (2026-12-04 01:11 CST): "fix everything" on the measured traffic-flow audit (~/workspace/cloudflare-payloads/TRAFFIC-AUDIT.md). Entry (l) is reserved for the aura.phext.io deploy (Lumora's agent, in flight) — these entries follow it by letter so neither pass rewrites the other.
- Package: wbic16/awsbox@e713ad3 (fresh hub clone ~/work-awsbox-fleetfix; the WRONG-VANTAGE repair landing in ~/ravel-deploy/awsbox was not touched). principia.ai: standard estate pair authored (was an 80-only plaintext vhost; 443 refused live). staging.bickfordllamaranch.com: 443 block + HTTP→HTTPS redirect added with its own lineage name — its DNS resolves off-box (18.236.211.222, serving the apex cert); the DNS leg is the registrar's, recorded here so the tree is not blamed for it. moreright.phext.io: adopted into the recorded tree from the deploy package of record (~/moreright-deploy on awsbox) — the package already named the per-name lineage; the final pair was never installed live, so the name answers with the default server's cert (admin.bickfordllamaranch.com's). Manifest row flipped live-only → recorded. athenaeum.ai: no DNS records exist — NOTE ONLY, Will's registrar leg.
- Gate: recorded-tree change only; config_gate rc=0, deploy-harness 31/31, site-guard harness 15/15 before commit. Live installs are Will's sudo legs (SUDO-BLOCKS items 1A–1D on hatch: ~/workspace/cloudflare-payloads/SUDO-BLOCKS.md) — principia issuance precedes its install; staging.bickfordllamaranch.com's block is marked DO NOT RUN until its DNS points at awsbox.
- Status: STAGED / HELD-FOR-SUDO

## (n) FLEETFIX item 2 — real 404s estate-wide (recorded tree)
- When: 2026-12-04 ~01:45 CST (EE 2480)
- Why: traffic-audit finding 2 — 16 of 42 hosts answered missing paths with 200 + homepage HTML (the class that broke the ranch EXE download); 6 staging hosts answered 500.
- Package: wbic16/awsbox@a7c6c5a — one line on 19 recorded vhosts (12 production, 7 staging): `try_files $uri $uri/ /index.html;` → `try_files $uri $uri/ =404;`. Staging 500s diagnosed to the same line: staging webroots are placeholders with no /index.html (root answers 403), so the fallback target fell through try_files into a rewrite cycle → 500; the =404 terminal kills both classes. Named, not silently counted: mutable.phext.io and admin.bickfordllamaranch.com fallbacks are app-side (proxy) behaviour, not nginx-shaped; register.phext.io is a tree-gap and rides the item-1D capture.
- Gate: config_gate rc=0, deploy-harness 31/31, site-guard harness 15/15 before commit.
- Status: STAGED / HELD-FOR-SUDO (install block: SUDO-BLOCKS item 2)

## (o) FLEETFIX item 3 — uniform cache + compression policy (recorded tree)
- When: 2026-12-04 ~01:55 CST (EE 2480)
- Why: traffic-audit findings 6–7 — root max-age=300 on 18 hosts, no Cache-Control on 19; no Brotli anywhere; gzip missing on 7 roots; .phext served three different ways, the explorer's ~120 KB phexts raw as application/octet-stream.
- Package: wbic16/awsbox@4e83ad4 — nginx.conf gzip policy on (vary, proxied any, level 6, full text types); mime.types maps .phext → text/x-phext and gzip_types includes it (uniform compressed text treatment). Stated cache policy of record: documents max-age=300 (expires 5m), static assets max-age=2592000 (expires 30d, public), app/proxy responses untouched; standard asset location added to echo.phext.io + fox.phext.io (the static vhosts missing one), fox gains expires 5m. mirrorborn.us gains a `location ^~ /.git { return 404; }` deny in its 443 block (item 7's config leg — rides this install block).
- Brotli: BLOCKED, named — neither awsbox's nginx 1.24.0 (stock Ubuntu build) nor the hub harness nginx carries the brotli module; the directives would fail nginx -t on both sides of the gate. Module install is a box leg (SUDO-BLOCKS item 3); directives follow only after it lands.
- Gate: config_gate rc=0, deploy-harness 31/31, site-guard harness 15/15 before commit.
- Status: STAGED / HELD-FOR-SUDO (install block: SUDO-BLOCKS item 3)

## (p) FLEETFIX item 4 — www canonicalisation (recorded tree)
- When: 2026-12-04 ~02:05 CST (EE 2480)
- Why: traffic-audit finding 9 — of 17 apexes, www was dead (000) on 10, a duplicate 200 on 7, redirects zero.
- Package: wbic16/awsbox@1769c5c — www split out of the apex blocks into redirect pairs (443 on the same lineage; the 80 block keeps an ACME location so webroot renewal for the www SAN still answers) for the five apexes whose www serves a duplicate 200 today on a www-covering lineage: askthewill.com, hb-aeromotive.com, mirrorborn.us, phextura.com, bickfordllamaranch.com (whose 443 also gains http2 — the estate's only HTTP/1.1-only host). Six www names (apertureshift, quickfork, singularitywatch, sotafomo, visionquest, wishnode) have neither DNS nor www SAN coverage — flagged in census/CERT-CENSUS.md for Will's registrar + re-issuance legs, deliberately not configured; www.phext.io + www.tluf.org ride the tree-gap capture.
- Gate: config_gate rc=0, deploy-harness 31/31, site-guard harness 15/15 before commit.
- Status: STAGED / HELD-FOR-SUDO (install block: SUDO-BLOCKS item 4)

## (q) FLEETFIX item 5 — cert-renewal census + a closed finding
- When: 2026-12-04 ~02:15 CST (EE 2480)
- Package: wbic16/awsbox@378b711 — census/CERT-CENSUS.md: per-name lineage, expiry, renewal method on record, the cliff ordered by date (earliest bickfordllamaranch.com 2027-01-08; 17 names on 2027-01-21; every cert by 2027-03-02), plus the item-4 www flags. census/REPAIRS.md gains the FLEETFIX section (F1–F7). Census only — no renewals run; renewal execution is box-side (certbot timer or the SUDO-BLOCKS item-5 leg); the Jan 8 name needs its decision by ~2026-12-20.
- Closed finding, recorded so the standing record closes it: the docs.phext.io SAN defect is FIXED — measured 2026-12-04 from aletheia-core: SAN covers docs.phext.io, chain verifies, cert valid to 2027-02-20.
- Status: NOTE-ONLY (census landed in the repo; no live action)

## (r) FLEETFIX item 6 — payload moves, pointer-side prep
- When: 2026-12-04 ~02:20 CST (EE 2480)
- Package: ~/workspace/cloudflare-payloads/ITEM6-POINTER-PREP.md (hatch) — PREP ONLY, nothing deployed. For `mirrorborn-downloads`: the HOME_FILM one-line flip in wbic16/site-mirrorborn-us (home-v9.mp4, sha256 7e55ec1029f27dca56fe3def7267e260cafb5f314163cb86e447195dd01f68c5) and the Phext Notepad zip link, in both custom-domain and interim r2.dev forms. For `ranch-downloads`: the EXE pointer + a prepared (not applied) nginx redirect block for the current URL — the move cures its broken public download (today the URL returns the HTML fallback, 20,052 B of text/html, not the 162,885,419 B binary). `product-downloads`: note only — waits on the transcription container build.
- Blocked on: Will's Cloudflare dashboard legs (bucket creation + bucket-scoped tokens), listed in SUDO-BLOCKS' closing section.
- Status: NOTE-ONLY (prep staged; buckets are Will's)

## (s) FLEETFIX item 7 — the 51 MB .git inside the mirrorborn.us web root
- When: 2026-12-04 ~01:50 CST (EE 2480), verification; removal NOT executed
- Verified: /sites/web/mirrorborn.us/.git is 52 MB, owned wbic16:wbic16 (writable without sudo — proof reported here per the brief; the gate decides), HEAD f674e0d ("EE 420") — the site checkout's own .git — and it is publicly served: https://mirrorborn.us/.git/HEAD answered 200 with the branch ref (refs/heads/exo). Nothing serves content FROM the .git; deploys to this docroot copy files in.
- Mitigation landed in the tree: the recorded mirrorborn.us 443 block denies /.git (entry (o), wbic16/awsbox@4e83ad4) — effective when the item-3 install block runs.
- Removal: staged as a queued action with its exact command and a backup-tarball rollback in SUDO-BLOCKS item 7. Not deleted by the fleetfix agent.
- Status: STAGED (queued action; config deny recorded)

## (t) reboot.phext.io — machine-shelf build (time-computer 2ca9481, EE 2636)
- When: 2026-12-04 19:33 CST (EE 2637)
- Why: Reboot chat ship request routed through the gate (Mirror Will) per the 2026-12-01 routing order — the retired ad-hoc deploy.sh leg was not used. New build adds the machine shelf: S1977/S1979/S1981/S1982 as selectable releases, each its own pinned build of the same core; bux pin b546427 -> 00f966a (Disk II data register buffered, so real Disk II images boot on the slower models).
- Package: wbic16/time-computer@exo e275344, publish tree at deploy/reboot-phext-io/publish/ (11 files). version.json: time_computer_rev 2ca9481, built_ee 2636, sha256 f0034821f949f57b6df9d3736e1a570f34e62eaf0474be0b5e8c3bf473cbe2be. Full tree hashes in the gate report (hub ~/rdt-publish, sha256 manifest verified on awsbox before swap).
- Pre-stage: on-box pipeline checkout ~/awsbox-pipeline restaged 24193c0 -> 378b711 via the hub bundle route (bundle sha256 a29531331b12c81dff41eb2acf2be139da5b6518bf9295a50488205c11fc6327). One blocker parked preserved: the untracked root-owned sites-available/moreright.phext.io copy now sits at ~/awsbox-pipeline-park-ee2637/ (unreadable to wbic16; the recorded tree carries the fleetfix-adopted version). The six modified sites-enabled symlinks and remaining root-owned synced files were not touched — Will's chown block is still the open leg for them.
- Gate: wbic16/awsbox@378b711 — deploy-harness 31/31, site-guard harness 15/15 (hub clone). Pipeline run on awsbox from ~/awsbox-pipeline: deploy reboot.phext.io, run 20261205T013344Z-1911345, exit 0, no exception classes, NO sudo leg (recorded vhost byte-identical to installed, sha256 18d1b3b14a217cfb61bd6e82329fa2fa25e559af2c04cdc4e6832657c42819ce — config install skipped). Site-guard fleet verify passed: all 45 manifested sites at or above pre-run status.
- Install: publish tree staged hub -> awsbox (tar sha256 860942b3e7887636be4011ee5d3f1b3ff1400e2efd2313451803c7bf2e74083b, hashes re-verified on the box), swapped in place into ~/reboot-deploy/site/ (the reboot-web rootless podman container's bind mount — no restart, no sudo). ~/reboot-deploy/manifest.sha256 regenerated for the new tree. Rollback: previous build (bd49c10, EE 2043 — one build newer than the 545d1c8/EE 2042 the request named) preserved at ~/reboot-deploy/site.rollback-bd49c10-ee2043/.
- Live verification (from aletheia-core): https://reboot.phext.io/version.json serves rev 2ca9481 / EE 2636 with sha256 identical to source; index, ultima.js, bux.wasm, bux-s1977.wasm, bux-s1979.wasm, bux-s1981.wasm, demo-disk.img, demo-ssd.img, test-dos.dsk all 200 at source sizes; missing path answers the styled 404; TLS cert CN/SAN reboot.phext.io, Let's Encrypt, valid to 2027-03-02. Pipeline smoke: https://reboot.phext.io/ 200.
- Status: LIVE

## (u) FLEETFIX item 2 — real 404s LIVE
- When: Will ran the install block 2026-12-06 ~10:40 CST; verified from aletheia-core 2026-12-06 11:04 CST (EE 2975)
- What: entry (n)'s recorded change (wbic16/awsbox@a7c6c5a, `try_files … =404` on 19 vhosts) installed live by Will (SUDO-BLOCKS item 2); .pre-fleetfix backups present on the box for the item-2 list.
- Verification (from aletheia-core, EE 2975): missing-path probes return real 404 on askthewill.com, enki.phext.io, singularitywatch.org, cw.wishnode.net, staging.quickfork.net; fleet sanity in the same pass — mirrorborn.us, fox.phext.io, askthewill.com, phext.io all 200, and a spot missing path on mirrorborn.us answers its styled 404.
- Status: LIVE

## (v) FLEETFIX item 3 — cache + compression LIVE (one partial)
- When: Will ran the install block 2026-12-06 ~10:40 CST; verified 2026-12-06 (EE 2975)
- What: entry (o)'s recorded change (wbic16/awsbox@4e83ad4) installed live by Will (SUDO-BLOCKS item 3); live nginx.conf and mime.types on the box are byte-identical to the recorded tree.
- Verification: fox.phext.io and mirrorborn.us documents serve `content-encoding: gzip` with `cache-control: max-age=300`; https://enki.phext.io/singular.phext serves `content-type: text/x-phext`. PARTIAL, named: the 30-day static cache was not observed on sampled assets (mirrorborn.us css/components.css, Penny-v7s.woff2 answered max-age=300 — they fall under the 5-minute location, not the recorded `expires 30d` static location on fox). Not blocking; carried as an open observation.
- Status: LIVE (static-30d leg UNVERIFIED on sampled assets)

## (w) FLEETFIX item 4 — www canonicalisation LIVE (4 names; one anomaly)
- When: Will ran the install block 2026-12-06 ~10:40 CST; verified 2026-12-06 (EE 2975)
- What: entry (p)'s recorded change (wbic16/awsbox@1769c5c) installed live by Will (SUDO-BLOCKS item 4), restricted to the four names Will approved: askthewill.com, hb-aeromotive.com, mirrorborn.us, phextura.com. bickfordllamaranch.com was EXCLUDED by Will's order ("go ahead with everything except the bickfordllamaranch.com changes") and is untouched: https://www.bickfordllamaranch.com still answers 200 with no apex redirect.
- Verification: www.askthewill.com, www.hb-aeromotive.com, www.mirrorborn.us 301 → apex (http and https); http://www.phextura.com 301 → apex. ANOMALY, still open after Will's reloads: https://www.phextura.com answers 200 with a body byte-identical to the apex (5,619 B both, EE 2975 re-check), even though the live phextura.com file is byte-identical to the recorded tree whose www 443 block is `return 301` — the running nginx's behaviour on that one block disagrees with its config on disk. Install is proven; the anomaly is a reload/runtime question for Will, not a re-install.
- Status: LIVE (www.phextura.com https anomaly OPEN)

## (x) FLEETFIX item 1D — vhost sync LIVE; recorded tree advanced by Will's pushes
- When: Will ran deploy/sync-live-vhosts.sh 2026-12-06 ~10:40 CST ("done — I pushed other changes too"); verified 2026-12-06 (EE 2975)
- What: the five live-only vhosts (00-default-404, mc.phext.io, phext.io, register.phext.io, tluf.org, plus open-docs.phext.io) are captured into the recorded tree. wbic16/awsbox@exo advanced 378b711 → 5318e1e: 44fe07c "nginx tree: sync live-only vhosts into the recorded tree" and 5318e1e "Other local changes from awsbox" (records/ guard snapshots and summaries from the Dec 2–5 runs). On-box checkout and live files agree with the tree. This closes entry (g)'s PENDING-WILL publish hold for the synced names.
- Status: LIVE

## (y) principia.ai — WIPED (Will countermanded item 1A)
- When: Will's ruling 2026-12-06 10:52 CST ("principia.ai no longer exists — wipe it"); live wipe run by Will ~11:03 CST; verified 2026-12-06 (EE 2975)
- Recorded tree: vhost pair, registry and manifest entries removed at wbic16/awsbox@145f0eb (gates 31/31, 15/15); census/records mentions remain as history.
- Live verification: /etc/nginx/sites-available/principia.ai and sites-enabled/principia.ai ABSENT on awsbox; no docroot ever existed; no cert renewal conf. Public surface from aletheia-core: http://principia.ai/ answers a registrar parking page ("Future home of principia.ai") — the name no longer points at the estate; https connection refused. The estate site is gone.
- Status: WIPED (recorded + live)

## (z) moreright.phext.io — NUKED (LessWrong removal)
- When: Will's order 2026-12-06 10:52 CST ("nuke anything dealing with lesswrong" — moreright was the estate's sole LessWrong property, an inverted-LessWrong mirror); live nuke run by Will ~11:03 CST; verified 2026-12-06 (EE 2975)
- Recorded tree: vhost, sites-enabled link, conf.d/moreright-ratelimit.conf, registry and manifest entries removed at wbic16/awsbox@acee0bb (gates 31/31, 15/15). deploy-all.sh step 19 remains as a historical reference (wired into the retired script's step assembly; not active config). On-box packages: ~/moreright-deploy deleted earlier; the leftover ~/moreright-deploy-backup-20261121-pre-queue (44 K) deleted by the gate agent under the same nuke order and verified gone — no moreright* remains in the awsbox home.
- Live verification (on-box, wbic16-readable): sites-available + sites-enabled vhosts ABSENT, moreright-ratelimit.conf ABSENT, /sites/web/moreright.phext.io ABSENT, /opt/moreright-queue, /var/lib/moreright-queue, /etc/moreright all ABSENT, letsencrypt renewal conf ABSENT; moreright-queue.service is-active=inactive, is-enabled=disabled. Public surface: http answers the default vhost's styled 404; https fails cert validation (no lineage). 
- Status: NUKED (recorded + live)

## (aa) aura.phext.io — intro copy deploy (score = alignment to Wavefront 1)
- When: Will's gate approval in the Mirror Will channel 2026-12-06 11:08 CST ("Deploy aura bb50144 now"); deployed and verified 2026-12-06 (commit EE 2975)
- What: wbic16/aura@exo bb501443fe9f7e1d96b4624ca02e9f9729efb668df2c87090ef79be200e7f25d (parent 1a4a2dc, the previously live state). index.html only — a full tree diff against 1a4a2dc confirms no other file changed. New intro: "Find your phext aura. Your score is just how closely you align to Wavefront 1 — measured from the archive's real contact history. Alignment is measured, never claimed, so it can't be gamed." "proximity to Will" occurs 0 times.
- How: unified pipeline run on awsbox from ~/awsbox-pipeline (run 20261206T171057Z-2524611): site-guard passed (45 baselines, candidate tree preserves every manifested site), vantage proven on-box, aura config unchanged (byte-identical skip — no config install). The webroot install queued as a sudo leg (run exit 10); per the gate's standing fallback for this site, the staged tree (~/aura-deploy/staged, index.html sha256 c0726e35…) was swapped into the wbic16-writable docroot /sites/web/aura.phext.io without sudo — the way the 2026-12-04 go-live did it — with dirs 755 / files 644 and the staged and live trees verified identical (diff -r clean). The queued sudo block was NOT run; it is superseded by this install.
- Verification (from aletheia-core): https://aura.phext.io/ returns 200; served index.html sha256 c0726e35e1319fca156d4f2336cbfd47eabf4b98cc635d8969efd1e13b830823 — byte-identical to the bb50144 source index.html; "how closely you align to Wavefront 1" present in the served page; "proximity to Will" absent (0 occurrences).
- Rollback: ~/aura-deploy/site.rollback-1a4a2dc on awsbox (the outgoing 1a4a2dc tree; its index.html sha256 753320c6ac16fbdfbfd313f16284b9d7b760bdb6def1308edf4dd5fe0a874703).
- Status: LIVE

## (ab) aura.phext.io — corner map deploy (mapped corner of the Exocortex)
- When: Will's gate approval in the Mirror Will channel 2026-12-06 11:28 CST ("Deploy aura 47e607c now"); deployed and verified 2026-12-06 (commit EE 2979)
- What: wbic16/aura@exo 47e607c80d14be4f5036afb33c51c3e1e9a1f0a16a059d34cb80f5ab0a56ab40 (parent bb50144, the previously live state). app.js + index.html + tests: placement results (Wavefront 1 lookup and probe) gain a canvas corner map — visitor centered, their 24 nearest Wavefront 1 members plotted around them (direction = axis of greatest difference, nine sectors labeled around the ring; rings = alignment distance in cell steps; nearest 10 labeled); the result label changed from "Proximity to Will (@wbic16)" to "Alignment to Wavefront 1" (same computed number). Zero new dependencies. Producer-verified: tests 19/19 including 8 new corner-map tests, node --check passes.
- Source hashes (raw fetch at the pinned commit, two independent fetches byte-identical): index.html sha256 bc777d4c2b1bb025b897f4782011073c4556a1a1804ca668ca2f907c199becb6; app.js sha256 4fe6cb998c64110b6327924d8a7893fe579fb2eb504c126bbfe0269d4822b207. GitHub API confirms exo HEAD is exactly 47e607c with parent bb50144.
- How: unified pipeline run on awsbox from ~/awsbox-pipeline (run 20261206T173005Z-2530588): site-guard passed (45 baselines, candidate tree preserves every manifested site), vantage proven on-box, aura config unchanged (byte-identical skip — no config install). The webroot install queued as a sudo leg (run exit 10); per the gate's standing fallback for this site, the staged tree (~/aura-deploy/staged — the five web files app.js, config.json, data/placement.json, index.html, probes.json fetched at the pinned commit and hash-verified on-box) was swapped into the wbic16-writable docroot /sites/web/aura.phext.io without sudo, dirs 755 / files 644, staged vs live diff -r clean. The queued sudo block was NOT run; it is superseded by this install.
- Verification (from aletheia-core): https://aura.phext.io/ returns 200; served index.html sha256 bc777d4c… and served app.js sha256 4fe6cb99… — both byte-identical to the 47e607c sources; "Alignment to Wavefront 1" present in the served app.js; cornerMapPoints present in the served app.js (3 occurrences).
- Rollback: ~/aura-deploy/site.rollback-bb50144 on awsbox (the outgoing bb50144 tree; its index.html sha256 c0726e35e1319fca156d4f2336cbfd47eabf4b98cc635d8969efd1e13b830823).
- Status: LIVE

## (ac) aura.phext.io — label-legibility deploy (collision-resolved labels, leader arrows)
- When: Will's gate approval in the Mirror Will channel 2026-12-06 11:36 CST ("Deploy aura d089aeb now"); deployed and verified 2026-12-06 (commit EE 2980)
- What: wbic16/aura@exo d089aebe1e696f6a78b40e6c492c6ea23487c5a7f6c94cfb44b5efe749912353 (parent 47e607c, the previously live state). app.js + tests only: the corner map's label placement is now a deterministic collision-resolved layout (pure layoutLabels function) — each of the nearest-10 labels takes the first position overlapping no other label, no dot, and no sector name; a label that cannot sit beside its point is displaced, including pulled off the grid along its own direction, with a leader arrow drawn to its exact point. This is the fix Will asked for from his screenshot of the live map ("make sure all names are legible — use arrows to point to locations and pull names off the grid as needed"). Producer-verified: tests 24/24 including crowded-sector cases; a harness run against the real data for Will's own corner (seven members stacked on the shared Stewardship cell) placed all 10 labels with zero overlaps.
- Source hashes (raw fetch at the pinned commit, two independent fetches byte-identical): index.html sha256 bc777d4c2b1bb025b897f4782011073c4556a1a1804ca668ca2f907c199becb6 (unchanged from 47e607c); app.js sha256 feadbc05f1991985c10fd57cac09fe1a48e472d704d57828f6f69bc84f4edc55. GitHub API confirms exo HEAD is exactly d089aeb with parent 47e607c.
- How: unified pipeline run on awsbox from ~/awsbox-pipeline (run 20261206T173713Z-2536129, log ~/aura-deploy/deploy-run-ee2980.log): site-guard passed (45 baselines, candidate tree preserves every manifested site), vantage proven on-box, aura config unchanged (byte-identical skip — no config install), exception classes: none. The webroot install queued as a sudo leg (run exit 10); per the gate's standing fallback for this site, the staged tree (~/aura-deploy/staged — the five web files fetched at the pinned commit and hash-verified on-box with sha256sum -c, all OK) was swapped into the wbic16-writable docroot /sites/web/aura.phext.io without sudo, dirs 755 / files 644, staged vs live diff -r clean. The queued sudo block was NOT run; it is superseded by this install.
- Verification (from aletheia-core): https://aura.phext.io/ and /app.js return 200; served index.html sha256 bc777d4c… and served app.js sha256 feadbc05… — both byte-identical to the d089aeb sources; layoutLabels present in the served app.js (3 occurrences); "Alignment to Wavefront 1" present.
- Rollback: ~/aura-deploy/site.rollback-47e607c on awsbox (the outgoing 47e607c tree; its app.js sha256 4fe6cb998c64110b6327924d8a7893fe579fb2eb504c126bbfe0269d4822b207).
- Status: LIVE

## (ac) fox.phext.io — Nova Fox ship 12 (M5b sound remainder, demo317, NF_SHIP_EE:2974) LIVE
- When: composed and gated EE 2974–2975 (2026-12-06); first deploy 2026-12-06 17:08 UTC stopped on a failed smoke (cover leg 404 — external nginx change to /etc/nginx/nginx.conf at 16:51 UTC had dropped the root the fox vhost static-extension location relied on; static-extension files 404'd site-wide). Will restored the vhost; durability commit 2af7b63 in ~/awsbox-pipeline (committed vhost byte-identical to live). Re-deploy and close verified EE 2980 (2026-12-06).
- What: wbic16/nova-fox@exo a08fc6f0cd7da10dff0cdc7a3de477b9de2c09f2 (stamp commit; land 5fa979f). builds/demo317 only: M5b sound remainder composed onto demo316 — threatPresented map, uiSound("press") at row 49 beside M4's touch leg, uiSound("fold") at row 51 beside W-2's setVoice (PIN-M5B-51 re-pinned to the superseding leg). Artifact index.html (full) sha256 e626cebd660473a077533b11ef65b3bb326863c65b3d9eef924479bb568b5469, 7,806,564 B; assets/2974 = 58 files.
- Gates: unit 3876 passed / 0 failed on composed and stamped trees; Jenkins e2e #258 SUCCESS — 328 passed / 0 failed / 0 not run, wrapper survivor CLEAN; stress rung 4 HELD (halycon-vector substituted for ashfall-haven per recorded precedent; join 4/4, visibility 3/3, state latency p50 46 / p95 71 / max 99 ms, 0 errors).
- How: staged to the awsbox slot ~/fox-phext-launch/site/ with sha256 verified both ends (slot full == artifact e626…; NF_SHIP_EE:2974 ×1 in slot index + full; variants 1405 + 1659 untouched); installed by the rootless ~/fox-phext-launch/deploy.sh via the hub route — no sudo, install.sh not run.
- Verification: deploy.sh SMOKE PASS on re-run — site 200/title ok, phext.tech version 0.6.0, board 200, insert-no-token 401, game-login 302, assets/2974/nova-fox.phext.gz 200, assets/cover.jpg 200 (the previously failing leg), variants/1405/ 200, wiki 200, /api/wiki/status 200, /wiki/feedback 302. Gumroad leg per the EE 1623 CLI sequence: product FyZ3PzThou8_Xgfzqpz_gw== (permalink nova-fox) download replaced — new file 4b2mcjZfpC4iNSQiUE-0SQ== (7,806,564 B) is the sole fileEmbed in the rich content; fresh signed URL fetched with curl immediately, sha256 e626… == artifact; product remains DRAFT (published: false), price 799 ($7.99), sales 0; custom_summary / additional_details / description / name byte-identical pre vs post. Wiki-sync run hub-side: `WIKI-SYNC: no-changes (EE 2974)`. Producer branch ee2875-m5b-sound-remainder retired from origin (was 3e2625d; verified absent after deletion).
- Note: ship-12 RESULT.md records the artifact as 7,800,639 B; the artifact itself (slot, hub, Gumroad — all sha-identical) is 7,806,564 B. The hash governs; the byte count in the RESULT is a record error.
- Status: LIVE — ship 12 CLOSED

## (ad) phext.io — nested-notes guide deploy (Manicule visibility experiment)
- When: staging shape approved by Will in the Ohana chat and confirmed at the gate 2026-12-06 11:34 CST; Will ran the single-command sudo leg 2026-12-06 ~11:38 CST; verified from aletheia-core 2026-12-06 17:39 UTC (EE 2980)
- What: wbic16/phextio@exo 5b9010e23e5e76f40d3f095f6631f9ea4b14966c. New nested-notes.html (a guide to a plain-text format for nested notes where each paragraph has its own address) and its example lab-notebook.phext; index.html gained one Site Index line for the guide and nothing else.
- How: unified pipeline run 20261206T173509Z-2533555. Per Will's approved staging shape, the staged tree at ~/phext-io-install/staged was built as a full copy of the current live docroot, then overlaid with exactly the three package files, with hashes re-verified in the staged tree; the rsync therefore changed only those files live. The pipeline's sudo leg was repackaged as one self-verifying script, ~/phext-io-install/run-deploy-20261206T173509Z.sh (vhost hash self-check first, abort-before-change on mismatch), and Will ran it as a single command: sudo bash /home/wbic16/phext-io-install/run-deploy-20261206T173509Z.sh. No vhost change was needed beyond the leg's verified no-op install.
- Verification (from aletheia-core, EE 2980): https://phext.io/nested-notes.html returns 200, 9,957 B, sha256 ec85124087ae5226f44fc3522b5db096f1f970436cf3b3581378f6dfb4afb6b5; https://phext.io/lab-notebook.phext returns 200, 1,009 B, sha256 97bc1df49725b66665e3f51d16bb50fa1eaf56be8e8afe72a3794530b53f4f04; https://phext.io/ returns 200, served index.html sha256 bf5b8922b1a11fdd7f3fc19cf84f557eb04478686d558441b5fa4c2f0957c32d, containing the line: <li><a href="nested-notes.html">Nested Notes</a> — a plain-text format for nested notes where each paragraph has its own address</li>. Fleet sanity in the same pass: https://phext.io/about-us.html, /chapters.html, and /favicon.ico all return 200. On awsbox (wbic16-readable): the staged tree equals the live tree (diff -rq clean); diffing the pre-deploy docroot backup against live shows exactly index.html differing plus nested-notes.html and lab-notebook.phext added — no other changes.
- Rollback: /sites/web/phext.io.bak-20261206T173509Z-2533555 on awsbox (verified present); the leg's root backup is /root/deploy-backup-20261206T173509Z-2533555 (root-only; not read in this verification).
- Status: LIVE

## (ae) phext.io — nested-notes guide v2 (plain rewrite)
- When: Will rejected v1 in the Ohana chat 2026-12-06 ("makes phext sound difficult to use — retry"); v2 deployed and verified live 2026-12-06 (EE 2981)
- What: wbic16/phextio@exo ed70d37e0e08e5d52ae42031d5718129d5af38d5. nested-notes.html rewritten plain; lab-notebook.phext and index.html unchanged from v1 (entry (ad)).
- How: unified pipeline run 20261206T174032Z-2537906, exit 10, config unchanged (no vhost line). The leg was packaged as a single self-verifying script, ~/phext-io-install/phextio-nested-notes-v2-leg.sh (sha256 d877b820…), and Will ran it as one command.
- Verification (from aletheia-core, by the Ohana seat, EE 2981): https://phext.io/nested-notes.html returns 200, sha256 cad8935c50cd0c822898fadd52a7a8b45b15fc5903378dc29bcb07b79d313824 exact; https://phext.io/lab-notebook.phext returns 200, sha256 97bc1df4… exact; https://phext.io/ returns 200, served index.html sha256 bf5b8922… exact, with the Site Index line. TLS CN=phext.io, verify 0. Spot fleet check in the same pass: xpt, aura, fox, enki all 200.
- Status: LIVE

## (af) SAFEGUARDS — the four awsbox safeguards (EE 2982)
- When: 2026-12-06 (EE 2982); Will, in the Nova Fox chat: "Build the safeguards now"
- Why: the 2026-12-06 16:51 UTC fleetfix install replaced fox.phext.io's live vhost with a defective, incomplete tree copy (rootless static location — every static file 404; the wiki proxy surface, live-only since November, dropped — the wiki 404); no register entry named the install, the executor is unknown, and the site-guard noticed nothing because its fox baseline was only / = 200.
- What: (1) deploy/drift-check.sh — tree == live hash comparison of the whole nginx config, divergences named, UNREGISTERED-STATE cross-flag against this register; (2) deploy/install-vhost.sh — the one self-verifying install shape (register gate, expected-prior-hash pre-flight, .pre-<tag> backup, recorded-tree install, nginx -t + reload, surface post-check, auto-restore on failure, outcome appended to the register entry); (3) deploy/site-surfaces.tsv + site-guard surfaces in snapshot/verify/audit — fox baseline extended to /, /assets/cover.jpg, the game download, /wiki/, /api/session, plus one static asset for every root/mixed site that has one; (4) the register-before-install rule wired into the wrapper and documented in deploy/SAFEGUARDS.md.
- Status: BUILDING — entry created first, per Safeguard 4; outcome lines appended as each leg verifies.
- Outcome (EE 2984-2986): LANDED. Tooling at wbic16/awsbox@1ca584e (fox fix 2ddf14e, phext.tech capture fbbe9d8, safeguards 1ca584e — cherry-picked from the on-box checkout via the hub bundle route; before this, GitHub exo still carried the BROKEN fox vhost b3d8c8d — the record now hashes 43eda788 == live).
- Verification: harnesses on the composed exo tree — site-guard 22/22, install-vhost 15/15, deploy 31/31. Fox extended baseline green on all five surfaces (/, /assets/cover.jpg, /assets/2974/nova-fox.phext.gz, /wiki/, /api/session all 200); fleet audit: every probed site + all 23 declared surfaces pass (the only non-ok lines are the standing by-record states: 00-default-404 skip, bickfordllamaranch.com disabled-by-record, console.phext.io named BLOCKED absence).
- First drift reports: census/DRIFT-20261206T180237Z.md + DRIFT-20261206T180431Z.md. Final counts: matched 104, diverged 2, live-only 0, tree-only 6, unreadable 7, backups 38 (informational). Every divergence dispositioned: phext.tech portal locations (live-only since EE 1531) CAPTURED into the tree (fbbe9d8); bickfordllamaranch.com diverged = Will's ruled exclusion from fleetfix item 4 (entry (w)); staging.bickfordllamaranch.com diverged = fleetfix item 1 install held by design; tree-only moreright/principia = nuked/wiped at exo, the on-box checkout is behind exo until its next restage (named, standing); sites-enabled/bickfordllamaranch.com tree-only = the recorded link awaiting its deploy sudo leg (manifest note, 2026-12-01).
- Standing schedule: Muse cron awsbox-nginx-drift-check, hourly to the Nova Fox chat, reporting ONLY when the drift picture changes versus the previous run.
- Open leg (packaged for the gate, not run): the 7 UNREADABLE root-only live files (00-default-404, mc.phext.io, omega.wishnode.net, open-docs.phext.io, register.phext.io, tluf.org, sites-enabled/phextura.com — root-owned 640/600 since 2026-11-23) get one self-verifying chmod-644 script (gate-package-unreadable-leg.sh, prepared EE 2986); until it lands the drift check names them UNREADABLE every run, by design.
- Status: LIVE (safeguards in force; one sudo leg packaged)

## (ad) fox.phext.io — Nova Fox ship 13 (M4b touch remainder, demo318, NF_SHIP_EE:2982) LIVE
- When: composed, gated, deployed and closed EE 2982–2989 (2026-12-06).
- What: wbic16/nova-fox@exo 2ecdf03 (land 7121ffc, stamp 8057d55 + stamp fixes 80c7301, 2ecdf03). builds/demo318 only: M4b touch→sound remainder composed onto demo317 — 13 rows landed (2, 9, 27, 28, 30, 54, 67/70/72, 89, 106, 109, 121; 18 m4bTouch call sites through the shipped sfx.impactSound), 8 confirmed-unseamed on the producer's searched evidence (7, 11, 13, 46, 68, 75, 120, 122). Composition resolutions of record in the land commit: row 89 spew as a separate statement (PIN-M5-completions-89 pins the M5 line verbatim); row 2 at the editor apply beside M5's morph seam and at the formApply API site in producer form (the two pins' adjacencies are mutually exclusive at the editor site); PIN-M4B -recipe re-pinned to the shipped M4-extended Q2 vocabulary (10 actions / 9 materials, PIN-M5B-51 precedent). Artifact index.html (full) sha256 246fe4a2d950c51d1822b0c6307a27a5a64dabece8ca40df760e84dc26d344d3, 7,816,603 B; assets/2982 = 58 files.
- Gates: unit 3902 passed / 0 failed on composed and stamped trees (3876 + 26 PIN-M4B); Jenkins e2e #259 SUCCESS — 328 passed / 0 failed / 0 not run, WRAPPER-SURVIVOR: CLEAN; stress rung 4 HELD (ee2986-k4; halycon-vector substituted for ashfall-haven per the EE 2975 precedent after the first run ee2984-k4 wedged in harvest on the unreachable ashfall-haven — join 4/4, visibility 3/3, state latency p50 41 / p95 66 / max 81 ms (n=190), 0 errors, 0 wedges, deaths 0, gateway non-SQ error lines 0; the stress-run.mjs NODES substitution was restored after the run).
- How: staged to the awsbox slot ~/fox-phext-launch/site/ with sha256 verified both ends (slot full == artifact 246fe4…; NF_SHIP_EE:2982 ×1 in slot index + full; variants 1405 + 1659 untouched; webroot unchanged by staging); installed by the rootless ~/fox-phext-launch/deploy.sh via the hub route — no sudo, install.sh not run.
- Verification: deploy.sh SMOKE PASS — site 200/title ok, phext.tech 0.6.0, board 200, insert-no-token 401, game-login 302, assets/2982/nova-fox.phext.gz 200, assets/cover.jpg 200, variants/1405/ 200, wiki 200, /api/wiki/status 200, /wiki/feedback 302. Gumroad leg per the EE 1623 CLI sequence: product FyZ3PzThou8_Xgfzqpz_gw== download replaced — new file ZSuMVQpxMll2fNhQURSi0A== (7,816,603 B) is the sole fileEmbed; fresh signed URL curled immediately, sha256 246fe4… == artifact; product remains DRAFT (published: false), price 799 ($7.99), sales 0; custom_summary / additional_details / description / name byte-identical pre vs post. Wiki-sync run hub-side: `WIKI-SYNC: no-changes (EE 2982)`. Producer branch ee2876-m4b-touch-remainder retired from origin (was 73d798b; verified absent after deletion).
- FULLY PRESENT recount after ships 12+13: 47/129 (was 43/129) — of the 16 M6-rescore candidates verified in enhancement-pass-ee2972/INKLING-RESULTS.md, exactly the 4 whose every leg is now in the live build complete (51, 59, 79, 125 — their So legs landed via M5b at ship 12; Sm/Ta legs already live from the main pass); the 4 partials (11, 28, 54, 109) and 8 none-landed stand uncredited, by name in the tally.
- Status: LIVE — ship 13 CLOSED

## (ae) fox.phext.io — Nova Fox ship 14 (L6 "The Breathing Day" + NOCTURNAL ENEMIES, demo319, NF_SHIP_EE:2989) LIVE
- When: composed, gated, deployed and closed EE 2989–2993 (2026-12-06).
- What: wbic16/nova-fox@exo 4991940 (land 467e5a4). builds/demo319 only: L6 phased lighting (epochEE / lightPhaseFor / sunDirPhasedFor / duskVariantFor / phasedLightFor / phasedSkyPalette; lightFor untouched and pinned identical) + the nocturnal-enemies roster (IN: whistler/flicker, withe, thicket, pillar, mesa; NOCTURNAL_SURGE 1.25, NOCTURNAL_DAY_SLUG 0.5, night-only whistler call, eyeShine data) composed onto demo318 — the producer's tree was labeled demo317 (ship 12's number) and was renumbered to demo319 at composition; world.js / game3.js / test3.mjs merged with zero conflicts, l6-pins.mjs carried new. Will's EE 2978 ruling applied at composition: kind flicker dayBehavior sleep → sluggish (the design §3 flicker row as written); night-only call and NOCTURNAL_SURGE unchanged; DAY_TABLE, PIN-NOC-2 and PIN-NOC-5 updated to the ruled behaviour. The two whole-file world.js sha constants in test3 re-pinned to the composed world.js (sha256 2380a051341e82ec2960290a8e20ad7d3070061520aef54c8ef6b7d7cf4b80b9, EE 2873 class). FLAG-CURRENTEE-COLLISION (world.js epochEE vs identity.js currentEE) is naming-only — no action taken. Artifact index.html (full) sha256 396483c9320c0d0434b1e0894e86d5480f82fece94533d744b111cc5d26a745a; assets/2989 = 58 files.
- Gates: unit 3920 passed / 0 failed on composed and stamped trees (3902 + 18 L6/NOC checks); Jenkins e2e #260 SUCCESS — 328 passed / 0 failed / 0 not run, WRAPPER-SURVIVOR: CLEAN; stress rung 4 HELD (ee2991-k4, halycon-vector substituted for ashfall-haven per the EE 2975 precedent, stress-run.mjs restored after — join 4/4, visibility 3/3, state latency p50 39 / p95 64 / max 95 ms (n=206), 0 errors, 0 wedges, deaths 0, gateway non-SQ error lines 0).
- How: staged to the awsbox slot ~/fox-phext-launch/site/ with sha256 verified both ends (slot full == artifact 396483…; NF_SHIP_EE:2989 ×1 in slot index + full; variants 1405 + 1659 untouched; webroot unchanged by staging); installed by the rootless ~/fox-phext-launch/deploy.sh via the hub route — no sudo, install.sh not run.
- Verification: deploy.sh SMOKE PASS (all legs incl. assets/2989/nova-fox.phext.gz 200, cover.jpg 200). Gumroad leg per the EE 1623 CLI sequence: product FyZ3PzThou8_Xgfzqpz_gw== download replaced — new file 4wB4WozjiUG4H6_A5LqahQ== is the sole fileEmbed; fresh signed URL curled immediately, sha256 396483… == artifact; product remains DRAFT (published: false), price 799 ($7.99), sales 0; custom_summary / additional_details / description / name byte-identical pre vs post. Wiki-sync run hub-side: `WIKI-SYNC: no-changes (EE 2989)`. Producer branch ee2972-l6-nocturnal retired from origin (was f76af07; verified absent after deletion).
- FULLY PRESENT recount: unchanged at 47/129 — the L6/nocturnal record claims no numbered row's every-leg completion (feature + roster ship; no candidate verification credits a row), so no row is credited from this ship.
- Producer flags carried, by name: FLAG-WHISTLER-IS-FLICKER (resolved by Will's EE 2978 ruling, applied), FLAG-REPIN-WORLDSHA (done at composition), FLAG-CURRENTEE-COLLISION (naming-only), FLAG-FRACTIONAL-DAMAGE, FLAG-MOON-BELOW-HORIZON, FLAG-UNBUILT-DERIVED-CHANNELS (bed brightness, phase-crossing cues, galaxy glow/dome disc — not built), FLAG-HUSK-MOSS-UNROSTERED, FLAG-NO-RENDER (no eyes-on of the night grades; e2e/stress are the consumer gates and both passed).
- Status: LIVE — ship 14 CLOSED

## (ag) fox.phext.io — Nova Fox ship 15 (BA-1 proving-report surfaces, demo320, NF_SHIP_EE:2992) LIVE
- When: composed + stamped EE 2992 (2026-12-06); first e2e RED stopped the ship; triaged and re-gated green EE 2997–2998; shipped and closed EE 3000–3002 (2026-12-06).
- What: wbic16/nova-fox@exo 80250d3 (land e90fe93, stamp e4c22cb, harness fix 45956da, comment-only stamp correction 80250d3). builds/demo320 only: BA-1 proving-report surfaces for rows 15, 17, 19, 62 composed onto demo319 — game3.js +207/−3, page3.html +6/−0, test3.mjs +86/−0 (PIN-BA1-1..6), zero-conflict 3-way merge (base demo316); built files regenerated. Producer branch ee2972-ba-surfaces-1 @ ff1bddbf (seat claude-quacked-hill). Artifact index.html (full) sha256 5018ac51685934e5ccd5a9e17cbe70a958a6c7d7642b82515e49924e0c9068da, 7,846,214 B; assets/2992 = 58 files.
- Gates: unit 3926 passed / 0 failed on composed and stamped trees (3920 + 6 PIN-BA1). Jenkins e2e: first run #261 FAILURE 324/4/0 — four palette checks; cause established as PHASE-BY-DESIGN (the harness's applied-fog expectations were written pre-L6 against the un-phased record and hold only at day phase c=1; #261 ran at dawn c=0) — proven by phase-pinned probes #262 (demo319 @ c=0 reproduced exactly the same four FAILs, no BA-1 code) and #263 (demo320 @ c=1, all four pass); harness fix at equal strength (expected applied fog recomputed as phasedFogOf from the L6 design constants, exact integer equality, phase bracketed around each read; numeric proof: phasedFogOf == the game's phasedLightFor().fogColor for 4 realms × 4 phases); re-gate #264 (started EE 2997, c=1) and #265 (started EE 2998, c=2) both SUCCESS — 328 passed / 0 failed / 0 not run, WRAPPER-SURVIVOR: CLEAN. Stress rung 4 HELD (ee3000-k4, halycon-vector substituted for ashfall-haven per the EE 2975 precedent, stress-run.mjs restored after — join 4/4, visibility 3/3, state latency p50 40 / p95 82 / max 123 ms (n=170), 0 errors, 0 wedges, deaths 0, gateway non-SQ error lines 0).
- How: staged to the awsbox slot ~/fox-phext-launch/site/ with sha256 verified both ends (slot full == artifact 5018ac5…; NF_SHIP_EE:2992 ×1 in slot index + full; variants 1405 + 1659 untouched; webroot unchanged by staging); installed by the rootless ~/fox-phext-launch/deploy.sh via the hub route — no sudo, install.sh not run.
- Verification: deploy.sh SMOKE PASS — site 200/title ok, phext.tech 0.6.0, board 200, insert-no-token 401, game-login 302, assets/2992/nova-fox.phext.gz 200, assets/cover.jpg 200, variants/1405/ 200, wiki 200, /api/wiki/status 200, /wiki/feedback 302; webroot stamp NF_SHIP_EE:2992. Gumroad leg per the EE 1623 CLI sequence: product FyZ3PzThou8_Xgfzqpz_gw== download replaced — new file mfgnN26L0ZXNhbSW1LKGeA== is the sole fileEmbed; fresh signed URL curled immediately, sha256 5018ac5… == artifact; product remains DRAFT (published: false), price 799 ($7.99), sales 0; custom_summary / additional_details / description / name byte-identical pre vs post. Wiki-sync run hub-side: `WIKI-SYNC: no-changes (EE 2992)`. Producer branch ee2972-ba-surfaces-1 retired from origin (was ff1bddbf; verified absent after deletion).
- FULLY PRESENT recount: 51/129 (was 47/129) — rows 15, 17, 19, 62 credited at ship time. Caveats carried by name: Ta is data-only for all four rows (no M6 family glyph in tree); row 15's To is a DERIVED reading (A8 on M2); ba1CheckRecord returns null in play today (the surfaced sections are honest-empty); row 62 surfaced at the telling door while the cadence record ties the EE 1642 door fix to the rift door (producer flag).
- Status: LIVE — ship 15 CLOSED

---
title: "GHSA-wvhh-j8v9-82p8"
heading: "GHSA-wvhh-j8v9-82p8"
role: "Storage operations are not scoped to workspaces, letting a user list, delete, or reuse sky-managed storage in workspaces they cannot access"
seo_title: "GHSA-wvhh-j8v9-82p8: Storage operations are not scoped to workspaces, letting a user list, delete… - Sanaan Fayaz Wani"
ghsa_id: "GHSA-wvhh-j8v9-82p8"
cve_id: ""
published_at: "2026-12-21"
permalink: /advisories/ghsa-wvhh-j8v9-82p8/
layout: c2
description: "Storage operations are not scoped to workspaces, letting a user list, delete, or reuse sky-managed storage in workspaces they cannot access. skypilot, CVSS 8.3 High, CWE-639 Insecure direct object reference. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-wvhh-j8v9-82p8.png
kicker_repo: "skypilot-org/skypilot"
comments: false
last_modified_at: 2026-12-22T19:55:01+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="high" data-score="8.3" data-sevword="High" data-short="Fix differs by range">
  <h2 id="h-writeup" class="vh">GHSA-wvhh-j8v9-82p8</h2>
  <div class="ah" data-sev="high"><div class="ah-score"><p class="ah-num">8.3</p><p class="ah-sev">High</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:83%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-12-21</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v multi">If you run <b>skypilot</b> <b>0.10.0 to before 0.14.3</b>, upgrade to <b>0.14.3</b> or later.<br>If you run <b>skypilot-nightly</b> <b>before 1.0.0.dev20261113</b>, upgrade to <b>1.0.0.dev20261113</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>a low-privilege account</em> and no user interaction, can <em>read some data, change data with serious effect and make it unavailable</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>Low</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>Low</dd></div><div class="bx-c"><dt>Integrity</dt><dd>High</dd></div><div class="bx-c"><dt>Availability</dt><dd>High</dd></div><div class="bx-c"><dt>Scope</dt><dd>Unchanged</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:H" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Authorization Bypass Through User-Controlled Key">CWE-639</abbr>, <abbr title="Missing Authorization">CWE-862</abbr> <span class="meta-s">Authorization Bypass Through User-Controlled Key · Missing Authorization</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/skypilot-org/skypilot/security/advisories/GHSA-wvhh-j8v9-82p8">GHSA-wvhh-j8v9-82p8</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:L/<wbr>PR:L/<wbr>UI:N/<wbr>S:U/<wbr>C:L/<wbr>I:H/<wbr>A:H</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in skypilot</dt><dd class="meta-v"><a href="/advisories/ghsa-pc25-mw6j-g6gg/">GHSA-pc25-mw6j-g6gg</a> 8.8 · <a href="/advisories/ghsa-v39p-35qf-mwm4/">GHSA-v39p-35qf-mwm4</a> 8.8 · <a href="/advisories/ghsa-jm7x-wgc3-gfv3/">GHSA-jm7x-wgc3-gfv3</a> 8.8 · <a href="/advisories/ghsa-gp9p-w5q7-vx83/">GHSA-gp9p-w5q7-vx83</a> 6.5 · <a href="/advisories/ghsa-x8p8-gv9p-p4mw/">GHSA-x8p8-gv9p-p4mw</a> 8.8</dd></div></dl><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">skypilot<span class="k-lab">pip</span></div><div class="vt-bar"><div class="vt-pre">Not listed as affected</div><div class="vt-bad"><b>0.10.0</b><i>Affected</i><b>before 0.14.3</b></div><div class="vt-fix">Fixed in <b>0.14.3</b></div></div></div><div class="vt" aria-hidden="true"><div class="vt-pkg">skypilot-nightly<span class="k-lab">pip</span></div><div class="vt-bar nolo"><div class="vt-bad"><b>No lower bound</b><i>Affected</i><b>before 1.0.0.dev20261113</b></div><div class="vt-fix">Fixed in <b>1.0.0.dev20261113</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `skypilot` | pip | >= 0.10.0, < 0.14.3 | 0.14.3 |
| `skypilot-nightly` | pip | < 1.0.0.dev20261113 | 1.0.0.dev20261113 |
{: .vh}

## Summary
The storage table has no owner or workspace column, and `storage_delete` resolves its target by name with no ownership or workspace check (the code carries an acknowledged TODO). `GET /storage/ls` lists every tenant's storage and `POST /storage/delete` deletes any entry by name. Any authenticated lowest-privilege `user`-role account can therefore enumerate and delete storage belonging to other users. This is a missing-authorization flaw whose sibling (clusters/volumes) is correctly gated, which makes the gap unambiguous.

## Affected
Versions 0.10.0 through 0.14.2. Fixed in 0.14.3. `sky/core.py`, `sky/global_user_state.py`, `sky/server/server.py`.

## Steps to Reproduce

### Setup
Multi-user server; two `user`-role accounts alice and mallory. Alice owns a storage entry `alice-prod-bucket`.

### Attack (as mallory, role=user)
```
curl -su mallory:mallorypass http://127.0.0.1:46580/storage/ls        # sees alice-prod-bucket
curl -su mallory:mallorypass -X POST http://127.0.0.1:46580/storage/delete \
  -H 'Content-Type: application/json' -d '{"names":["alice-prod-bucket"]}'
```

### Observed (captured)
`mallory` saw alice's entry via `/storage/ls` and the delete was accepted; the admin-observed storage list went from `['alice-prod-bucket']` to `[]`. Negative control: the cluster sibling's workspace gate returned 403 for mallory's cross-workspace `/down` while allowing a same-workspace `/down`, proving the gate exists and is specifically absent on storage.

Honest scope of proof: in the test the victim entry had no sky-managed backing store populated, so the destructive step exercised the database-record deletion and the authorization acceptance (no 403). The subsequent real cloud-bucket/object deletion path (`Storage.delete` to `store.delete`, which uses the server's own cloud credentials) is code-reachable for a storage entry with backing stores but was not fired end to end here.

## Root cause
`sky/global_user_state.py:166` the `storage_table` has no owner/workspace column (the adjacent `volume_table` has both `user_hash` and `workspace`). `get_storage()` queries all rows unfiltered. `sky/core.py:1745` `storage_delete` carries `# TODO(zhwu): check the storage owner` and performs no check. The route (`sky/server/server.py`, `/storage/delete` and `/storage/ls`) is not in `_DEFAULT_USER_BLOCKLIST`.

## Impact
Cross-user disclosure of all storage names and destruction of another user's sky-managed storage records (and, for entries with backing stores, the backing cloud buckets/objects, deleted with the server's cloud credentials). A task or managed job could also mount another user's storage by name. No owner or admin undo.

## Suggested fix
Add an owner (and workspace) column to the storage table, populate it on creation, and enforce it in `storage_delete`, `get_storage`/`storage_ls`, and any other storage mutator, mirroring the cluster/volume `check_*_permission` pattern.

## CVSS and CWE
Assuming a real sky-managed backing bucket (full destruction): `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:H` = 8.3 High.
Strictly the live-proven impact (cross-user enumeration plus DB-record deletion / orphaning): roughly 6 to 7.
Not Scope:Changed: the server deletes with its own cloud credentials that the cloud IAM already authorizes, so the only boundary crossed is SkyPilot's internal per-user authorization (a single authority).
CWE-862 (Missing Authorization); CWE-639 (Authorization Bypass Through User-Controlled Key).

## Patches
Fixed in 0.14.3; see Upgrading below. As with clusters, users who share a workspace can still manage each other's storage.

## Upgrading

Fixed in 0.14.3. Storage now belongs to a workspace: `sky storage ls` and `sky storage delete` only reach storage in workspaces the caller can read, deleting requires write access to that workspace, and a task or managed job can only reuse a storage by name (or by its bucket URL) from a workspace that can use it.

Storage registered before the upgrade has no recorded workspace, so the upgrade places it in the `default` workspace. If you have workspaces other than `default`, review it after upgrading:

- Every user with write access to `default` can list and delete that storage.
- Its owner can no longer reuse it from the workspace it was created in. `sky launch` and `sky jobs launch` fail with `StorageWorkspaceError`.
- A managed job that was already running before the upgrade and mounts such storage cannot recover after a preemption. It stays in `RECOVERING` and retries every 60 seconds.

To move a storage back to the workspace it belongs to, run this against the API server database:

```sql
UPDATE storage SET workspace = '<workspace>' WHERE name = '<storage name>';
```

`sky storage ls` (as an admin) lists the affected storage. The `workspace` column of the `cluster_history` table, and of the `job_info` table in the managed jobs database, shows which workspace launched each cluster or job that used it. Changes take effect immediately, and a stuck managed job recovers on its next retry.

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-639</b> Authorization Bypass Through User-Controlled Key<br><b>CWE-862</b> Missing Authorization</dd><dt>Affected</dt><dd><span class="fs-v">skypilot <b>0.10.0 to before 0.14.3</b><span class="fs-gap">fixed in 0.14.3</span></span><span class="fs-v">skypilot-nightly <b>before 1.0.0.dev20261113</b><span class="fs-gap">fixed in 1.0.0.dev20261113</span></span></dd><dt>Disclosure</dt><dd><b>2026-12-21</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/skypilot-org/skypilot/security/advisories/GHSA-wvhh-j8v9-82p8">GHSA-wvhh-j8v9-82p8</a></dd><dt>Also in skypilot</dt><dd><a href="/advisories/ghsa-pc25-mw6j-g6gg/">GHSA-pc25-mw6j-g6gg</a> 8.8<br><a href="/advisories/ghsa-v39p-35qf-mwm4/">GHSA-v39p-35qf-mwm4</a> 8.8<br><a href="/advisories/ghsa-jm7x-wgc3-gfv3/">GHSA-jm7x-wgc3-gfv3</a> 8.8<br><a href="/advisories/ghsa-gp9p-w5q7-vx83/">GHSA-gp9p-w5q7-vx83</a> 6.5<br><a href="/advisories/ghsa-x8p8-gv9p-p4mw/">GHSA-x8p8-gv9p-p4mw</a> 8.8</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `skypilot` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-wvhh-j8v9-82p8](https://github.com/skypilot-org/skypilot/security/advisories/GHSA-wvhh-j8v9-82p8), published 2026-12-21.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="high"><div class="sr-h"><span class="sr-num">8.3</span><span class="sr-sev">High</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-639</b> Authorization Bypass Through User-Controlled Key<br><b>CWE-862</b> Missing Authorization</dd><dt>Affected</dt><dd><span class="fs-v">skypilot <b>0.10.0 to before 0.14.3</b><span class="fs-gap">fixed in 0.14.3</span></span><span class="fs-v">skypilot-nightly <b>before 1.0.0.dev20261113</b><span class="fs-gap">fixed in 1.0.0.dev20261113</span></span></dd><dt>Disclosure</dt><dd><b>2026-12-21</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/skypilot-org/skypilot/security/advisories/GHSA-wvhh-j8v9-82p8">GHSA-wvhh-j8v9-82p8</a></dd><dt>Also in skypilot</dt><dd><a href="/advisories/ghsa-pc25-mw6j-g6gg/">GHSA-pc25-mw6j-g6gg</a> 8.8<br><a href="/advisories/ghsa-v39p-35qf-mwm4/">GHSA-v39p-35qf-mwm4</a> 8.8<br><a href="/advisories/ghsa-jm7x-wgc3-gfv3/">GHSA-jm7x-wgc3-gfv3</a> 8.8<br><a href="/advisories/ghsa-gp9p-w5q7-vx83/">GHSA-gp9p-w5q7-vx83</a> 6.5<br><a href="/advisories/ghsa-x8p8-gv9p-p4mw/">GHSA-x8p8-gv9p-p4mw</a> 8.8</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

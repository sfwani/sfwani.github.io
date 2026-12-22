---
title: "GHSA-pc25-mw6j-g6gg"
heading: "GHSA-pc25-mw6j-g6gg"
role: "Missing creator check on SkyServe service and pool operations lets any authenticated user read details of, modify, and tear down other users' services"
seo_title: "GHSA-pc25-mw6j-g6gg: Missing creator check on SkyServe service and pool operations lets any… - Sanaan Fayaz Wani"
ghsa_id: "GHSA-pc25-mw6j-g6gg"
cve_id: ""
published_at: "2026-12-21"
permalink: /advisories/ghsa-pc25-mw6j-g6gg/
layout: c2
description: "Missing creator check on SkyServe service and pool operations lets any authenticated user read details of, modify, and tear down other users' services. skypilot, CVSS 8.8 High, CWE-639 Insecure direct object reference. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-pc25-mw6j-g6gg.png
kicker_repo: "skypilot-org/skypilot"
comments: false
last_modified_at: 2026-12-22T19:55:01+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="high" data-score="8.8" data-sevword="High" data-short="Fix differs by range">
  <h2 id="h-writeup" class="vh">GHSA-pc25-mw6j-g6gg</h2>
  <div class="ah" data-sev="high"><div class="ah-score"><p class="ah-num">8.8</p><p class="ah-sev">High</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:88%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-12-21</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v multi">If you run <b>skypilot</b> <b>0.9.0 to before 0.14.3</b>, upgrade to <b>0.14.3</b> or later.<br>If you run <b>skypilot-nightly</b> <b>before 1.0.0.dev20261113</b>, upgrade to <b>1.0.0.dev20261113</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>a low-privilege account</em> and no user interaction, can <em>read and change sensitive data and make it unavailable</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>Low</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>High</dd></div><div class="bx-c"><dt>Integrity</dt><dd>High</dd></div><div class="bx-c"><dt>Availability</dt><dd>High</dd></div><div class="bx-c"><dt>Scope</dt><dd>Unchanged</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Authorization Bypass Through User-Controlled Key">CWE-639</abbr>, <abbr title="Missing Authorization">CWE-862</abbr> <span class="meta-s">Authorization Bypass Through User-Controlled Key · Missing Authorization</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/skypilot-org/skypilot/security/advisories/GHSA-pc25-mw6j-g6gg">GHSA-pc25-mw6j-g6gg</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:L/<wbr>PR:L/<wbr>UI:N/<wbr>S:U/<wbr>C:H/<wbr>I:H/<wbr>A:H</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in skypilot</dt><dd class="meta-v"><a href="/advisories/ghsa-wvhh-j8v9-82p8/">GHSA-wvhh-j8v9-82p8</a> 8.3 · <a href="/advisories/ghsa-v39p-35qf-mwm4/">GHSA-v39p-35qf-mwm4</a> 8.8 · <a href="/advisories/ghsa-jm7x-wgc3-gfv3/">GHSA-jm7x-wgc3-gfv3</a> 8.8 · <a href="/advisories/ghsa-gp9p-w5q7-vx83/">GHSA-gp9p-w5q7-vx83</a> 6.5 · <a href="/advisories/ghsa-x8p8-gv9p-p4mw/">GHSA-x8p8-gv9p-p4mw</a> 8.8</dd></div></dl><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">skypilot<span class="k-lab">pip</span></div><div class="vt-bar"><div class="vt-pre">Not listed as affected</div><div class="vt-bad"><b>0.9.0</b><i>Affected</i><b>before 0.14.3</b></div><div class="vt-fix">Fixed in <b>0.14.3</b></div></div></div><div class="vt" aria-hidden="true"><div class="vt-pkg">skypilot-nightly<span class="k-lab">pip</span></div><div class="vt-bar nolo"><div class="vt-bad"><b>No lower bound</b><i>Affected</i><b>before 1.0.0.dev20261113</b></div><div class="vt-fix">Fixed in <b>1.0.0.dev20261113</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `skypilot` | pip | >= 0.9.0, < 0.14.3 | 0.14.3 |
| `skypilot-nightly` | pip | < 1.0.0.dev20261113 | 1.0.0.dev20261113 |
{: .vh}

## Summary
SkyServe service operations (`status`, `down`, `terminate-replica`, `update`, logs) resolve a service by name with no ownership or workspace check, although the services table records the owner (`user_hash`). The resolver ignores that column, and the routes schedule work with only `auth_user` and no per-resource authorization. Any authenticated lowest-privilege `user`-role account can read another user's service status and issue a terminate that writes the real teardown signal for a service it does not own. One shared, server-wide controller holds all tenants' services, so there is no workspace boundary to fall back on.

## Patches
Fixed in 0.14.3. Service and pool operations require the caller to be the creator of the service or an admin.

## Affected
Versions 0.9.0 through 0.14.2. Fixed in 0.14.3. `sky/serve/serve_utils.py`, `sky/serve/serve_state.py`, `sky/serve/server/server.py`.

## Steps to Reproduce

### Setup
Multi-user server; two `user`-role accounts alice and mallory. Alice owns a service `alice-svc`.

### Attack (as mallory, role=user)
```
curl -su mallory:mallorypass -X POST http://127.0.0.1:46580/serve/status  -d '{"service_names":["alice-svc"]}'
curl -su mallory:mallorypass -X POST http://127.0.0.1:46580/serve/down    -d '{"service_names":["alice-svc"]}'
curl -su mallory:mallorypass -X POST http://127.0.0.1:46580/serve/terminate-replica -d '{"service_name":"alice-svc", ...}'
```

### Observed (captured)
`mallory`'s status/down/terminate on alice's service were all accepted at the boundary (200, no 403); the controller-side `terminate_services(['alice-svc'])` returned "Service 'alice-svc' is scheduled to be terminated." and wrote the real TERMINATE signal file for alice's service. Negative control: the cluster sibling's workspace gate returned 403 for a cross-workspace `/down`, proving the gate exists and is absent on serve.

Honest scope of proof: the proof exercised the cross-owner status read and the terminate-signal write. The actual replica-VM teardown is performed later by the live controller consuming that signal; it was not fired end to end here (no running controller/cloud creds in the test).

## Root cause
`sky/serve/serve_state.py:73` the services table has a `user_hash` column, but `get_glob_service_names` (`:658`) selects by name and ignores it. `sky/serve/serve_utils.py:1387` / 1459 to 1468 `terminate_services` writes the terminate signal unconditionally. The serve routes (`sky/serve/server/server.py:54` onward) schedule on only `auth_user` with no ownership/workspace gate, and none are in `_DEFAULT_USER_BLOCKLIST`. The controller is a single server-wide instance (`sky/utils/common.py:53` to 55, `SERVER_ID`), so all tenants' services coexist on it.

## Impact
Cross-user disclosure of service configuration/status (`status` returned the full task YAML, including env vars and secrets, the entrypoint and replica handles), replacement of another user's service through `update`, and availability destruction of another user's SkyServe services (and their replica VMs once the controller consumes the signal). No owner or admin undo.

## Suggested fix
Enforce the recorded `user_hash` (and workspace) in `get_glob_service_names` and in every serve mutator (`down`, `terminate_services`, `terminate-replica`, `update`), mirroring the cluster `check_*_permission` pattern, before the terminate signal is written.

## CVSS and CWE
Assuming a live controller and existing service (replica-VM teardown): `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:H` = 8.3 High.
Strictly the live-proven impact (cross-owner read plus terminate-signal write): somewhat lower.
Not Scope:Changed: one shared controller under a single SkyPilot authority; cross-tenant but not cross-authority.
Maintainer assessment: `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` = 8.8 High. Confidentiality is High because `status` returns the stored task YAML, which holds the service's env vars and inline secrets in plain text.
CWE-862 (Missing Authorization); CWE-639 (Authorization Bypass Through User-Controlled Key).

## Upgrading

Services with no recorded creator can only be managed by an admin. Other users' services still appear in `sky serve status` with their name, status and endpoint; their task YAML, entrypoint and replica handles are withheld.

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-639</b> Authorization Bypass Through User-Controlled Key<br><b>CWE-862</b> Missing Authorization</dd><dt>Affected</dt><dd><span class="fs-v">skypilot <b>0.9.0 to before 0.14.3</b><span class="fs-gap">fixed in 0.14.3</span></span><span class="fs-v">skypilot-nightly <b>before 1.0.0.dev20261113</b><span class="fs-gap">fixed in 1.0.0.dev20261113</span></span></dd><dt>Disclosure</dt><dd><b>2026-12-21</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/skypilot-org/skypilot/security/advisories/GHSA-pc25-mw6j-g6gg">GHSA-pc25-mw6j-g6gg</a></dd><dt>Also in skypilot</dt><dd><a href="/advisories/ghsa-wvhh-j8v9-82p8/">GHSA-wvhh-j8v9-82p8</a> 8.3<br><a href="/advisories/ghsa-v39p-35qf-mwm4/">GHSA-v39p-35qf-mwm4</a> 8.8<br><a href="/advisories/ghsa-jm7x-wgc3-gfv3/">GHSA-jm7x-wgc3-gfv3</a> 8.8<br><a href="/advisories/ghsa-gp9p-w5q7-vx83/">GHSA-gp9p-w5q7-vx83</a> 6.5<br><a href="/advisories/ghsa-x8p8-gv9p-p4mw/">GHSA-x8p8-gv9p-p4mw</a> 8.8</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `skypilot` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-pc25-mw6j-g6gg](https://github.com/skypilot-org/skypilot/security/advisories/GHSA-pc25-mw6j-g6gg), published 2026-12-21.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="high"><div class="sr-h"><span class="sr-num">8.8</span><span class="sr-sev">High</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-639</b> Authorization Bypass Through User-Controlled Key<br><b>CWE-862</b> Missing Authorization</dd><dt>Affected</dt><dd><span class="fs-v">skypilot <b>0.9.0 to before 0.14.3</b><span class="fs-gap">fixed in 0.14.3</span></span><span class="fs-v">skypilot-nightly <b>before 1.0.0.dev20261113</b><span class="fs-gap">fixed in 1.0.0.dev20261113</span></span></dd><dt>Disclosure</dt><dd><b>2026-12-21</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/skypilot-org/skypilot/security/advisories/GHSA-pc25-mw6j-g6gg">GHSA-pc25-mw6j-g6gg</a></dd><dt>Also in skypilot</dt><dd><a href="/advisories/ghsa-wvhh-j8v9-82p8/">GHSA-wvhh-j8v9-82p8</a> 8.3<br><a href="/advisories/ghsa-v39p-35qf-mwm4/">GHSA-v39p-35qf-mwm4</a> 8.8<br><a href="/advisories/ghsa-jm7x-wgc3-gfv3/">GHSA-jm7x-wgc3-gfv3</a> 8.8<br><a href="/advisories/ghsa-gp9p-w5q7-vx83/">GHSA-gp9p-w5q7-vx83</a> 6.5<br><a href="/advisories/ghsa-x8p8-gv9p-p4mw/">GHSA-x8p8-gv9p-p4mw</a> 8.8</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

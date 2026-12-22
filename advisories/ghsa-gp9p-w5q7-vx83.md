---
title: "GHSA-gp9p-w5q7-vx83"
heading: "GHSA-gp9p-w5q7-vx83"
role: "Non-admin users, including the read-only viewer role, can read plaintext SSH Node Pool passwords"
seo_title: "GHSA-gp9p-w5q7-vx83: Non-admin users, including the read-only viewer role, can read plaintext SSH… - Sanaan Fayaz Wani"
ghsa_id: "GHSA-gp9p-w5q7-vx83"
cve_id: ""
published_at: "2026-12-21"
permalink: /advisories/ghsa-gp9p-w5q7-vx83/
layout: c2
description: "Non-admin users, including the read-only viewer role, can read plaintext SSH Node Pool passwords. skypilot, CVSS 6.5 Medium, CWE-200 Information disclosure. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-gp9p-w5q7-vx83.png
kicker_repo: "skypilot-org/skypilot"
comments: false
last_modified_at: 2026-12-22T19:55:01+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="medium" data-score="6.5" data-sevword="Medium" data-short="Fix differs by range">
  <h2 id="h-writeup" class="vh">GHSA-gp9p-w5q7-vx83</h2>
  <div class="ah" data-sev="medium"><div class="ah-score"><p class="ah-num">6.5</p><p class="ah-sev">Medium</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:65%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-10-24</b><span>Reported privately</span></li><li><span class="tlv-d">58 days later</span><b>2026-12-21</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v multi">If you run <b>skypilot</b> <b>0.10.0 to before 0.14.2</b>, upgrade to <b>0.14.2</b> or later.<br>If you run <b>skypilot-nightly</b> <b>before 1.0.0.dev20261028</b>, upgrade to <b>1.0.0.dev20261028</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>a low-privilege account</em> and no user interaction, can <em>read sensitive data</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>Low</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>High</dd></div><div class="bx-c"><dt>Integrity</dt><dd>None</dd></div><div class="bx-c"><dt>Availability</dt><dd>None</dd></div><div class="bx-c"><dt>Scope</dt><dd>Unchanged</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Exposure of Sensitive Information to an Unauthorized Actor">CWE-200</abbr>, <abbr title="Insufficiently Protected Credentials">CWE-522</abbr> <span class="meta-s">Exposure of Sensitive Information to an Unauthorized Actor · Insufficiently Protected Credentials</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/skypilot-org/skypilot/security/advisories/GHSA-gp9p-w5q7-vx83">GHSA-gp9p-w5q7-vx83</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:L/<wbr>PR:L/<wbr>UI:N/<wbr>S:U/<wbr>C:H/<wbr>I:N/<wbr>A:N</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in skypilot</dt><dd class="meta-v"><a href="/advisories/ghsa-wvhh-j8v9-82p8/">GHSA-wvhh-j8v9-82p8</a> 8.3 · <a href="/advisories/ghsa-pc25-mw6j-g6gg/">GHSA-pc25-mw6j-g6gg</a> 8.8 · <a href="/advisories/ghsa-v39p-35qf-mwm4/">GHSA-v39p-35qf-mwm4</a> 8.8 · <a href="/advisories/ghsa-jm7x-wgc3-gfv3/">GHSA-jm7x-wgc3-gfv3</a> 8.8 · <a href="/advisories/ghsa-x8p8-gv9p-p4mw/">GHSA-x8p8-gv9p-p4mw</a> 8.8</dd></div></dl><div class="tl" role="group" aria-label="Disclosure timeline"><div class="tl-n"><b>2026-10-24</b><span>Reported privately</span></div><div class="tl-seg"><span>58 days</span></div><div class="tl-n"><b>2026-12-21</b><span>Published by the maintainer</span></div></div><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">skypilot<span class="k-lab">pip</span></div><div class="vt-bar"><div class="vt-pre">Not listed as affected</div><div class="vt-bad"><b>0.10.0</b><i>Affected</i><b>before 0.14.2</b></div><div class="vt-fix">Fixed in <b>0.14.2</b></div></div></div><div class="vt" aria-hidden="true"><div class="vt-pkg">skypilot-nightly<span class="k-lab">pip</span></div><div class="vt-bar nolo"><div class="vt-bad"><b>No lower bound</b><i>Affected</i><b>before 1.0.0.dev20261028</b></div><div class="vt-fix">Fixed in <b>1.0.0.dev20261028</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `skypilot` | pip | >= 0.10.0, < 0.14.2 | 0.14.2 |
| `skypilot-nightly` | pip | < 1.0.0.dev20261028 | 1.0.0.dev20261028 |
{: .vh}

## Summary
`GET /ssh_node_pools` returns the stored pool records verbatim, including plaintext `password` (sudo/SSH) and `identity_file` path fields, to non-admin callers. The `user` role can call it since 0.10.0, because the route is not on its blocklist. The read-only `viewer` role can call it since 0.13.0, because the route is on its allowlist. Non-admin users can therefore read infrastructure credentials they should never see.

## Patches
Fixed in 0.14.2: `GET /ssh_node_pools` omits `password` for non-admin callers. From 0.14.3 it also omits `identity_file` paths.

## Workarounds
Use SSH keys instead of passwords in SSH Node Pool configs.

## Affected
Versions `>= 0.10.0, < 0.14.2` (the `user` role from 0.10.0, the `viewer` role from 0.13.0). Fixed in 0.14.2. `sky/users/rbac.py`, `sky/ssh_node_pools/core.py`.

## Steps to Reproduce

### Setup
As admin, create a pool config with a `password` and `identity_file` set. Create a `viewer`-role account:
```
curl -su skypilot:skypilot -X POST http://127.0.0.1:46580/users/create \
  -H 'Content-Type: application/json' -d '{"username":"vic","password":"vicpass","role":"viewer"}'
```

### Attack
```
curl -su vic:vicpass http://127.0.0.1:46580/ssh_node_pools
```

### Observed (captured)
Returned 200 with the configured `password` and `identity_file` values in the body. Negative control: the same viewer got 403 on `POST /ssh_node_pools` and on `/ssh_node_pools/keys`.

## Root cause
`sky/users/rbac.py:208` to 211 allowlists `GET /ssh_node_pools` for the viewer role. `sky/ssh_node_pools/core.py:24` to 34 `get_all_pools()` returns the stored YAML verbatim with no redaction of secret fields.

## Impact
Disclosure of infrastructure sudo/SSH passwords and private-key paths to the lowest-privilege authenticated role, enabling off-platform access to the managed hosts.

## Suggested fix
Redact `password`, key material and `identity_file` from the pool records returned by `get_all_pools()` for any read, and/or restrict `GET /ssh_node_pools` to admins. Secrets should be write-only through the API and never returned.

## CVSS and CWE
`CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N` = 6.5 Medium.
CWE-522 (Insufficiently Protected Credentials); contributing CWE-200 (Exposure of Sensitive Information).

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-200</b> Exposure of Sensitive Information to an Unauthorized Actor<br><b>CWE-522</b> Insufficiently Protected Credentials</dd><dt>Affected</dt><dd><span class="fs-v">skypilot <b>0.10.0 to before 0.14.2</b><span class="fs-gap">fixed in 0.14.2</span></span><span class="fs-v">skypilot-nightly <b>before 1.0.0.dev20261028</b><span class="fs-gap">fixed in 1.0.0.dev20261028</span></span></dd><dt>Disclosure</dt><dd><b>2026-10-24</b> Reported privately<br><span class="fs-gap">58 days later</span><b>2026-12-21</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/skypilot-org/skypilot/security/advisories/GHSA-gp9p-w5q7-vx83">GHSA-gp9p-w5q7-vx83</a></dd><dt>Also in skypilot</dt><dd><a href="/advisories/ghsa-wvhh-j8v9-82p8/">GHSA-wvhh-j8v9-82p8</a> 8.3<br><a href="/advisories/ghsa-pc25-mw6j-g6gg/">GHSA-pc25-mw6j-g6gg</a> 8.8<br><a href="/advisories/ghsa-v39p-35qf-mwm4/">GHSA-v39p-35qf-mwm4</a> 8.8<br><a href="/advisories/ghsa-jm7x-wgc3-gfv3/">GHSA-jm7x-wgc3-gfv3</a> 8.8<br><a href="/advisories/ghsa-x8p8-gv9p-p4mw/">GHSA-x8p8-gv9p-p4mw</a> 8.8</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `skypilot` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-gp9p-w5q7-vx83](https://github.com/skypilot-org/skypilot/security/advisories/GHSA-gp9p-w5q7-vx83), published 2026-12-21.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="medium"><div class="sr-h"><span class="sr-num">6.5</span><span class="sr-sev">Medium</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-200</b> Exposure of Sensitive Information to an Unauthorized Actor<br><b>CWE-522</b> Insufficiently Protected Credentials</dd><dt>Affected</dt><dd><span class="fs-v">skypilot <b>0.10.0 to before 0.14.2</b><span class="fs-gap">fixed in 0.14.2</span></span><span class="fs-v">skypilot-nightly <b>before 1.0.0.dev20261028</b><span class="fs-gap">fixed in 1.0.0.dev20261028</span></span></dd><dt>Disclosure</dt><dd><b>2026-10-24</b> Reported privately<br><span class="fs-gap">58 days later</span><b>2026-12-21</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/skypilot-org/skypilot/security/advisories/GHSA-gp9p-w5q7-vx83">GHSA-gp9p-w5q7-vx83</a></dd><dt>Also in skypilot</dt><dd><a href="/advisories/ghsa-wvhh-j8v9-82p8/">GHSA-wvhh-j8v9-82p8</a> 8.3<br><a href="/advisories/ghsa-pc25-mw6j-g6gg/">GHSA-pc25-mw6j-g6gg</a> 8.8<br><a href="/advisories/ghsa-v39p-35qf-mwm4/">GHSA-v39p-35qf-mwm4</a> 8.8<br><a href="/advisories/ghsa-jm7x-wgc3-gfv3/">GHSA-jm7x-wgc3-gfv3</a> 8.8<br><a href="/advisories/ghsa-x8p8-gv9p-p4mw/">GHSA-x8p8-gv9p-p4mw</a> 8.8</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

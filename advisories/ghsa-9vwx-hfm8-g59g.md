---
title: "GHSA-9vwx-hfm8-g59g"
heading: "GHSA-9vwx-hfm8-g59g"
role: "Cross-tenant cluster takeover and registration-token theft via SYSTEM-principal write-gate bypass"
seo_title: "GHSA-9vwx-hfm8-g59g: Cross-tenant cluster takeover and registration-token theft via SYSTEM-principal… - Sanaan Fayaz Wani"
ghsa_id: "GHSA-9vwx-hfm8-g59g"
cve_id: ""
published_at: "2026-11-11"
permalink: /advisories/ghsa-9vwx-hfm8-g59g/
layout: c2
description: "Cross-tenant cluster takeover and registration-token theft via SYSTEM-principal write-gate bypass. gpustack, CVSS 8.8 High, CWE-284 Access control. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-9vwx-hfm8-g59g.png
kicker_repo: "gpustack/gpustack"
comments: false
last_modified_at: 2026-12-18T04:29:04+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="high" data-score="8.8" data-sevword="High" data-short="Upgrade to 2.3.1">
  <h2 id="h-writeup" class="vh">GHSA-9vwx-hfm8-g59g</h2>
  <div class="ah" data-sev="high"><div class="ah-score"><p class="ah-num">8.8</p><p class="ah-sev">High</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:88%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-10-14</b><span>Reported privately</span></li><li><span class="tlv-d">28 days later</span><b>2026-11-11</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v">If you run <b>gpustack</b> <b>2.2.0 to before 2.3.1</b>, upgrade to <b>2.3.1</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>a low-privilege account</em> and no user interaction, can <em>read and change sensitive data and make it unavailable</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>Low</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>High</dd></div><div class="bx-c"><dt>Integrity</dt><dd>High</dd></div><div class="bx-c"><dt>Availability</dt><dd>High</dd></div><div class="bx-c"><dt>Scope</dt><dd>Unchanged</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Improper Access Control">CWE-284</abbr>, <abbr title="Authorization Bypass Through User-Controlled Key">CWE-639</abbr> <span class="meta-s">Improper Access Control · Authorization Bypass Through User-Controlled Key</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-9vwx-hfm8-g59g">GHSA-9vwx-hfm8-g59g</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:L/<wbr>PR:L/<wbr>UI:N/<wbr>S:U/<wbr>C:H/<wbr>I:H/<wbr>A:H</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in gpustack</dt><dd class="meta-v"><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1 · <a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7 · <a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0 · <a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7 · <a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4 · <a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4 · <a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></div></dl><div class="tl" role="group" aria-label="Disclosure timeline"><div class="tl-n"><b>2026-10-14</b><span>Reported privately</span></div><div class="tl-seg"><span>28 days</span></div><div class="tl-n"><b>2026-11-11</b><span>Published by the maintainer</span></div></div><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">gpustack<span class="k-lab">pip</span></div><div class="vt-bar"><div class="vt-pre">Not listed as affected</div><div class="vt-bad"><b>2.2.0</b><i>Affected</i><b>before 2.3.1</b></div><div class="vt-fix">Fixed in <b>2.3.1</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `gpustack` | pip |  >= 2.2.0, < 2.3.1 | 2.3.1 |
{: .vh}

## Summary

An authorization flaw in GPUStack allows cluster and worker service credentials to perform infrastructure management operations beyond their intended scope.

Affected authorization checks treat SYSTEM principals as broadly trusted without consistently enforcing their assigned cluster or restricting them to required runtime operations.

An attacker holding a valid cluster registration token or worker service credential can therefore access management operations targeting resources outside the credential's intended scope, including retrieving another cluster's registration token.

## Affected configurations

Exploitation requires a valid cluster registration token or worker service credential and network access to the management API.

An organization owner can obtain a registration token for a cluster they are authorized to manage. Possession of such a token is sufficient to reach the vulnerable authorization path; an ordinary user account alone is not.

The issue does not require multiple organizations. It can also affect deployments where credentials intended for one cluster are held by users or systems that should not manage other clusters.

## Impact

An attacker can retrieve other clusters' registration tokens and perform unauthorized updates or deletions affecting clusters, worker pools, cloud credential records, and inference backend configurations.

These operations can compromise cluster registration, alter deployment behavior, and disrupt workloads or provisioning across the deployment.

Changes to custom inference backend images or commands may cause attacker-controlled code to run when a subsequent deployment uses the modified configuration. The resulting execution privileges depend on the worker and workload configuration.

The identified credential disclosure concerns cluster registration tokens. Public cloud credential responses do not directly return the stored cloud credential secret.

## Affected versions

GPUStack versions >= 2.2.0 and < 2.3.1.

## Patches

GPUStack 2.3.1 restricts ordinary cluster and worker service credentials to explicitly permitted runtime endpoints and HTTP methods.

Resource authorization derives the credential's scope from its authenticated cluster relationship and enforces the applicable cluster and ownership boundaries. Caller-supplied organization selection cannot widen that scope.

Ordinary service credentials can no longer use infrastructure management endpoints to retrieve registration tokens or modify organization-wide configuration. Permitted bootstrap and runtime operations remain subject to resource-level authorization.

## Workarounds

Until upgrading, restrict management API access to trusted hosts and limit access to cluster registration tokens and worker service credentials.

These measures reduce exposure but do not correct the authorization flaw for callers that retain API access and a valid affected credential.

## Additional remediation

Upgrading does not revoke credentials that may already have been exposed or undo unauthorized configuration changes.

Revoke and replace potentially compromised cluster registration tokens and worker service credentials. Review cluster settings, worker pools, cloud credential records, and custom inference backend definitions for unauthorized changes.

If modified backend configurations were used to launch workloads, review those workloads and any data or credentials available to them.

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-284</b> Improper Access Control<br><b>CWE-639</b> Authorization Bypass Through User-Controlled Key</dd><dt>Affected</dt><dd>gpustack <b>2.2.0 to before 2.3.1</b></dd><dt>Fixed in</dt><dd><b>2.3.1</b></dd><dt>Disclosure</dt><dd><b>2026-10-14</b> Reported privately<br><span class="fs-gap">28 days later</span><b>2026-11-11</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-9vwx-hfm8-g59g">GHSA-9vwx-hfm8-g59g</a></dd><dt>Also in gpustack</dt><dd><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1<br><a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7<br><a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0<br><a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7<br><a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4<br><a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4<br><a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `gpustack` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-9vwx-hfm8-g59g](https://github.com/gpustack/gpustack/security/advisories/GHSA-9vwx-hfm8-g59g), published 2026-11-11.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="high"><div class="sr-h"><span class="sr-num">8.8</span><span class="sr-sev">High</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-284</b> Improper Access Control<br><b>CWE-639</b> Authorization Bypass Through User-Controlled Key</dd><dt>Affected</dt><dd>gpustack <b>2.2.0 to before 2.3.1</b></dd><dt>Fixed in</dt><dd><b>2.3.1</b></dd><dt>Disclosure</dt><dd><b>2026-10-14</b> Reported privately<br><span class="fs-gap">28 days later</span><b>2026-11-11</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-9vwx-hfm8-g59g">GHSA-9vwx-hfm8-g59g</a></dd><dt>Also in gpustack</dt><dd><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1<br><a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7<br><a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0<br><a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7<br><a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4<br><a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4<br><a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

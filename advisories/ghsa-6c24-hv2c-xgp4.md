---
title: "GHSA-6c24-hv2c-xgp4"
heading: "GHSA-6c24-hv2c-xgp4"
role: "Any authenticated user can overwrite the platform-wide metrics configuration"
seo_title: "GHSA-6c24-hv2c-xgp4: Any authenticated user can overwrite the platform-wide metrics configuration - Sanaan Fayaz Wani"
ghsa_id: "GHSA-6c24-hv2c-xgp4"
cve_id: ""
published_at: "2026-11-11"
permalink: /advisories/ghsa-6c24-hv2c-xgp4/
layout: c2
description: "Any authenticated user can overwrite the platform-wide metrics configuration. gpustack, CVSS 5.4 Medium, CWE-862 Missing authorization. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-6c24-hv2c-xgp4.png
kicker_repo: "gpustack/gpustack"
comments: false
last_modified_at: 2026-12-18T04:29:04+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="medium" data-score="5.4" data-sevword="Medium" data-short="Upgrade to 2.3.1">
  <h2 id="h-writeup" class="vh">GHSA-6c24-hv2c-xgp4</h2>
  <div class="ah" data-sev="medium"><div class="ah-score"><p class="ah-num">5.4</p><p class="ah-sev">Medium</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:54%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-10-18</b><span>Reported privately</span></li><li><span class="tlv-d">24 days later</span><b>2026-11-11</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v">If you run <b>gpustack</b> <b>2.0.0 to before 2.3.1</b>, upgrade to <b>2.3.1</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>a low-privilege account</em> and no user interaction, can <em>change some data and degrade its availability</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>Low</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>None</dd></div><div class="bx-c"><dt>Integrity</dt><dd>Low</dd></div><div class="bx-c"><dt>Availability</dt><dd>Low</dd></div><div class="bx-c"><dt>Scope</dt><dd>Unchanged</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:L/A:L" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Missing Authorization">CWE-862</abbr> <span class="meta-s">Missing Authorization</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-6c24-hv2c-xgp4">GHSA-6c24-hv2c-xgp4</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:L/<wbr>PR:L/<wbr>UI:N/<wbr>S:U/<wbr>C:N/<wbr>I:L/<wbr>A:L</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in gpustack</dt><dd class="meta-v"><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1 · <a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8 · <a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7 · <a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0 · <a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7 · <a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4 · <a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></div></dl><div class="tl" role="group" aria-label="Disclosure timeline"><div class="tl-n"><b>2026-10-18</b><span>Reported privately</span></div><div class="tl-seg"><span>24 days</span></div><div class="tl-n"><b>2026-11-11</b><span>Published by the maintainer</span></div></div><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">gpustack<span class="k-lab">pip</span></div><div class="vt-bar"><div class="vt-pre">Not listed as affected</div><div class="vt-bad"><b>2.0.0</b><i>Affected</i><b>before 2.3.1</b></div><div class="vt-fix">Fixed in <b>2.3.1</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `gpustack` | pip | >= 2.0.0, < 2.3.1 | 2.3.1 |
{: .vh}

## Summary

A missing authorization check in `POST /v2/metrics/config` allows any authenticated user to overwrite GPUStack's platform-wide runtime metrics configuration.

The endpoint requires authentication but does not require platform administrator privileges. It persists caller-supplied configuration to the shared configuration file used by workers for runtime metrics collection and normalization.

## Affected configurations

Exploitation requires a valid authenticated account with access to the management API. No organization membership, organization role, or platform administrator privileges are required.

Workers that fetch the shared configuration can be affected when they refresh their cached configuration.

## Impact

An attacker can modify metric mappings or remove runtime mappings, causing workers to omit or incorrectly normalize inference runtime metrics across the deployment.

This can reduce monitoring visibility and affect dashboards, alerts, or automation that depend on those metrics. The configuration change persists until a trusted configuration is restored.

The identified impact concerns metrics integrity and availability. Direct disclosure of confidential data has not been identified.

## Affected versions

GPUStack versions >= 2.0.0 and < 2.3.1.

## Patches

GPUStack 2.3.1 requires platform administrator privileges to update the shared runtime metrics configuration.

Authenticated read access remains available so workers and other authorized clients can retrieve the configuration.

Upgrading prevents unauthorized updates but does not automatically restore configuration that was modified before the upgrade. Administrators should review the current configuration and restore a trusted version if necessary.

## Workarounds

Until upgrading, block `POST /v2/metrics/config` at a trusted reverse proxy, or restrict it to trusted platform administrators.

Keep authenticated read access available for workers. If the configuration has already been modified, restore a trusted configuration after restricting write access.

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-862</b> Missing Authorization</dd><dt>Affected</dt><dd>gpustack <b>2.0.0 to before 2.3.1</b></dd><dt>Fixed in</dt><dd><b>2.3.1</b></dd><dt>Disclosure</dt><dd><b>2026-10-18</b> Reported privately<br><span class="fs-gap">24 days later</span><b>2026-11-11</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-6c24-hv2c-xgp4">GHSA-6c24-hv2c-xgp4</a></dd><dt>Also in gpustack</dt><dd><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1<br><a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8<br><a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7<br><a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0<br><a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7<br><a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4<br><a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `gpustack` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-6c24-hv2c-xgp4](https://github.com/gpustack/gpustack/security/advisories/GHSA-6c24-hv2c-xgp4), published 2026-11-11.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="medium"><div class="sr-h"><span class="sr-num">5.4</span><span class="sr-sev">Medium</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-862</b> Missing Authorization</dd><dt>Affected</dt><dd>gpustack <b>2.0.0 to before 2.3.1</b></dd><dt>Fixed in</dt><dd><b>2.3.1</b></dd><dt>Disclosure</dt><dd><b>2026-10-18</b> Reported privately<br><span class="fs-gap">24 days later</span><b>2026-11-11</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-6c24-hv2c-xgp4">GHSA-6c24-hv2c-xgp4</a></dd><dt>Also in gpustack</dt><dd><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1<br><a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8<br><a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7<br><a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0<br><a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7<br><a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4<br><a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

---
title: "GHSA-9jmg-hx5p-h592"
heading: "GHSA-9jmg-hx5p-h592"
role: "Cross-tenant model secret disclosure via POST /v2/benchmarks (missing visibility check on model_id)"
seo_title: "GHSA-9jmg-hx5p-h592: Cross-tenant model secret disclosure via POST /v2/benchmarks (missing… - Sanaan Fayaz Wani"
ghsa_id: "GHSA-9jmg-hx5p-h592"
cve_id: ""
published_at: "2026-11-11"
permalink: /advisories/ghsa-9jmg-hx5p-h592/
layout: c2
description: "Cross-tenant model secret disclosure via POST /v2/benchmarks (missing visibility check on model_id). gpustack, CVSS 7.7 High, CWE-200 Information disclosure. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-9jmg-hx5p-h592.png
kicker_repo: "gpustack/gpustack"
comments: false
last_modified_at: 2026-12-18T04:29:04+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="high" data-score="7.7" data-sevword="High" data-short="Upgrade to 2.3.0">
  <h2 id="h-writeup" class="vh">GHSA-9jmg-hx5p-h592</h2>
  <div class="ah" data-sev="high"><div class="ah-score"><p class="ah-num">7.7</p><p class="ah-sev">High</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:77%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-10-14</b><span>Reported privately</span></li><li><span class="tlv-d">28 days later</span><b>2026-11-11</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v">If you run <b>gpustack</b> <b>2.2.3 and earlier</b>, upgrade to <b>2.3.0</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>a low-privilege account</em> and no user interaction, can <em>read sensitive data</em>, and <em>the impact reaches beyond the vulnerable component</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>Low</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>High</dd></div><div class="bx-c"><dt>Integrity</dt><dd>None</dd></div><div class="bx-c"><dt>Availability</dt><dd>None</dd></div><div class="bx-c"><dt>Scope</dt><dd>Changed</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Exposure of Sensitive Information to an Unauthorized Actor">CWE-200</abbr>, <abbr title="Authorization Bypass Through User-Controlled Key">CWE-639</abbr> <span class="meta-s">Exposure of Sensitive Information to an Unauthorized Actor · Authorization Bypass Through User-Controlled Key</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-9jmg-hx5p-h592">GHSA-9jmg-hx5p-h592</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:L/<wbr>PR:L/<wbr>UI:N/<wbr>S:C/<wbr>C:H/<wbr>I:N/<wbr>A:N</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in gpustack</dt><dd class="meta-v"><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1 · <a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8 · <a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0 · <a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7 · <a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4 · <a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4 · <a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></div></dl><div class="tl" role="group" aria-label="Disclosure timeline"><div class="tl-n"><b>2026-10-14</b><span>Reported privately</span></div><div class="tl-seg"><span>28 days</span></div><div class="tl-n"><b>2026-11-11</b><span>Published by the maintainer</span></div></div><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">gpustack<span class="k-lab">pip</span></div><div class="vt-bar nolo"><div class="vt-bad"><b>No lower bound</b><i>Affected</i><b>2.2.3</b></div><div class="vt-fix">Fixed in <b>2.3.0</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `gpustack` | pip | <= 2.2.3 | 2.3.0 |
{: .vh}

### Summary

A missing authorization check in `POST /v2/benchmarks` allows an authenticated organization OWNER to access another organization's sensitive model deployment configuration through benchmark snapshots.

### Impact

An attacker can reference a model outside their organization when creating a benchmark, causing that model's configuration to be included in the snapshot returned by the API.

Exposed fields include `env`, `run_command`, and `backend_parameters`, which may contain access tokens, API keys, and other credentials. The vulnerability breaks confidentiality between organizations.

This vulnerability is confirmed in GPUStack 2.2.3 and is fixed in GPUStack 2.3.0.

### Patches

Upgrade to GPUStack 2.3.0 or above.

The patched implementation checks the caller's visibility of the target model before generating a snapshot and restricts instance selection to instances belonging to that model.

### Workarounds

If an immediate upgrade is not possible, temporarily block access to `POST /v2/benchmarks` at the reverse proxy or another access-control layer. This prevents new benchmark creation.

This workaround does not remove sensitive information from existing benchmark snapshots.

### Additional remediation

Upgrading prevents new exploitation but does not automatically remove sensitive information already stored in benchmark snapshots.

Administrators should review existing benchmark records for unauthorized cross-organization references. If affected records are identified, remove or sanitize the snapshots and revoke or rotate any credentials they contain. Previously exposed credentials should be treated as compromised even after the snapshots are removed.

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-200</b> Exposure of Sensitive Information to an Unauthorized Actor<br><b>CWE-639</b> Authorization Bypass Through User-Controlled Key</dd><dt>Affected</dt><dd>gpustack <b>2.2.3 and earlier</b></dd><dt>Fixed in</dt><dd><b>2.3.0</b></dd><dt>Disclosure</dt><dd><b>2026-10-14</b> Reported privately<br><span class="fs-gap">28 days later</span><b>2026-11-11</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-9jmg-hx5p-h592">GHSA-9jmg-hx5p-h592</a></dd><dt>Also in gpustack</dt><dd><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1<br><a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8<br><a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0<br><a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7<br><a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4<br><a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4<br><a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `gpustack` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-9jmg-hx5p-h592](https://github.com/gpustack/gpustack/security/advisories/GHSA-9jmg-hx5p-h592), published 2026-11-11.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="high"><div class="sr-h"><span class="sr-num">7.7</span><span class="sr-sev">High</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-200</b> Exposure of Sensitive Information to an Unauthorized Actor<br><b>CWE-639</b> Authorization Bypass Through User-Controlled Key</dd><dt>Affected</dt><dd>gpustack <b>2.2.3 and earlier</b></dd><dt>Fixed in</dt><dd><b>2.3.0</b></dd><dt>Disclosure</dt><dd><b>2026-10-14</b> Reported privately<br><span class="fs-gap">28 days later</span><b>2026-11-11</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-9jmg-hx5p-h592">GHSA-9jmg-hx5p-h592</a></dd><dt>Also in gpustack</dt><dd><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1<br><a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8<br><a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0<br><a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7<br><a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4<br><a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4<br><a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

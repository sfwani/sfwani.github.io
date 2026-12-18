---
title: "GHSA-gjf9-3p3r-9h9c"
heading: "GHSA-gjf9-3p3r-9h9c"
role: "GPUStack model configuration evaluation executes repository Python in the server"
seo_title: "GHSA-gjf9-3p3r-9h9c: GPUStack model configuration evaluation executes repository Python in the server - Sanaan Fayaz Wani"
ghsa_id: "GHSA-gjf9-3p3r-9h9c"
cve_id: ""
published_at: "2026-11-11"
permalink: /advisories/ghsa-gjf9-3p3r-9h9c/
layout: c2
description: "GPUStack model configuration evaluation executes repository Python in the server. gpustack, CVSS 9.1 Critical, CWE-94 Code injection. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-gjf9-3p3r-9h9c.png
kicker_repo: "gpustack/gpustack"
comments: false
last_modified_at: 2026-12-18T04:29:04+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="critical" data-score="9.1" data-sevword="Critical" data-short="Upgrade to 2.3.1">
  <h2 id="h-writeup" class="vh">GHSA-gjf9-3p3r-9h9c</h2>
  <div class="ah" data-sev="critical"><div class="ah-score"><p class="ah-num">9.1</p><p class="ah-sev">Critical</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:91%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-11-11</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v">If you run <b>gpustack</b> <b>2.0.0 to before 2.3.1</b>, upgrade to <b>2.3.1</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>a high-privilege account</em> and no user interaction, can <em>read and change sensitive data and make it unavailable</em>, and <em>the impact reaches beyond the vulnerable component</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>High</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>High</dd></div><div class="bx-c"><dt>Integrity</dt><dd>High</dd></div><div class="bx-c"><dt>Availability</dt><dd>High</dd></div><div class="bx-c"><dt>Scope</dt><dd>Changed</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Improper Control of Generation of Code">CWE-94</abbr> <span class="meta-s">Improper Control of Generation of Code</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-gjf9-3p3r-9h9c">GHSA-gjf9-3p3r-9h9c</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:L/<wbr>PR:H/<wbr>UI:N/<wbr>S:C/<wbr>C:H/<wbr>I:H/<wbr>A:H</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in gpustack</dt><dd class="meta-v"><a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8 · <a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7 · <a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0 · <a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7 · <a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4 · <a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4 · <a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></div></dl><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">gpustack<span class="k-lab">pip</span></div><div class="vt-bar"><div class="vt-pre">Not listed as affected</div><div class="vt-bad"><b>2.0.0</b><i>Affected</i><b>before 2.3.1</b></div><div class="vt-fix">Fixed in <b>2.3.1</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `gpustack` | pip | >= 2.0.0, < 2.3.1 | 2.3.1 |
{: .vh}

### Summary

GPUStack could execute Python code supplied by a model repository while inspecting model configuration during evaluation or scheduling.

The server used configuration loaders that could enable `trust_remote_code`, either through model backend parameters or directly within scheduling code. A malicious repository could therefore execute code in the GPUStack server process when its configuration was inspected.

### Impact

Successful exploitation allows arbitrary code execution with the permissions of the GPUStack server process. An attacker could access server-side credentials and application data, modify platform state, or disrupt the service.

Direct exploitation requires permission to submit models for evaluation or deployment and the ability to supply malicious model repository content. In versions 2.2.0 and later, an organization owner can meet this requirement without platform administrator privileges. Earlier affected versions restrict model management to platform administrators.

A deployment can also be exposed when an authorized administrator evaluates or deploys a malicious or compromised model repository.

Execution occurs during server-side configuration inspection and does not require the model to start serving inference requests.

### Affected versions

GPUStack versions >= 2.0.0 and < 2.3.1 are affected.

The affected loading paths and required application permissions vary by version. Earlier versions include server-side ModelScope configuration loading controlled by backend trust settings. Later versions also include scheduling paths that enable repository code loading without an explicit `--trust-remote-code` parameter.

### Patches

This issue is fixed in GPUStack 2.3.1.

Model metadata inspection now reads configuration JSON as data and constructs metadata using locally installed configuration classes and adapters, without importing Python supplied by model repositories. Inference backend trust settings no longer enable repository code execution during metadata inspection.

### Workarounds

Until an upgrade is available, restrict model evaluation and deployment to trusted administrators and use only reviewed model repository content. Where supported, pin repositories to reviewed, immutable revisions.

Removing `--trust-remote-code` from model backend parameters is not a complete workaround because affected scheduling paths can enable repository code loading independently.

If exploitation is suspected, investigate the server environment and rotate credentials accessible to the GPUStack server process. Upgrading prevents this loading behavior but does not reverse an existing compromise.

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-94</b> Improper Control of Generation of Code</dd><dt>Affected</dt><dd>gpustack <b>2.0.0 to before 2.3.1</b></dd><dt>Fixed in</dt><dd><b>2.3.1</b></dd><dt>Disclosure</dt><dd><b>2026-11-11</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-gjf9-3p3r-9h9c">GHSA-gjf9-3p3r-9h9c</a></dd><dt>Also in gpustack</dt><dd><a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8<br><a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7<br><a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0<br><a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7<br><a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4<br><a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4<br><a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `gpustack` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-gjf9-3p3r-9h9c](https://github.com/gpustack/gpustack/security/advisories/GHSA-gjf9-3p3r-9h9c), published 2026-11-11.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="critical"><div class="sr-h"><span class="sr-num">9.1</span><span class="sr-sev">Critical</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-94</b> Improper Control of Generation of Code</dd><dt>Affected</dt><dd>gpustack <b>2.0.0 to before 2.3.1</b></dd><dt>Fixed in</dt><dd><b>2.3.1</b></dd><dt>Disclosure</dt><dd><b>2026-11-11</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-gjf9-3p3r-9h9c">GHSA-gjf9-3p3r-9h9c</a></dd><dt>Also in gpustack</dt><dd><a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8<br><a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7<br><a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0<br><a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7<br><a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4<br><a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4<br><a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

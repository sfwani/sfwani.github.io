---
title: "GHSA-7345-vjfr-2hcx"
heading: "GHSA-7345-vjfr-2hcx"
role: "Cluster read endpoint discloses huggingface_token and registry passwords to any authenticated user"
seo_title: "GHSA-7345-vjfr-2hcx: Cluster read endpoint discloses huggingface_token and registry passwords to any… - Sanaan Fayaz Wani"
ghsa_id: "GHSA-7345-vjfr-2hcx"
cve_id: ""
published_at: "2026-11-11"
permalink: /advisories/ghsa-7345-vjfr-2hcx/
layout: c2
description: "Cluster read endpoint discloses huggingface_token and registry passwords to any authenticated user. gpustack, CVSS 7.7 High, CWE-200 Information disclosure. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-7345-vjfr-2hcx.png
kicker_repo: "gpustack/gpustack"
comments: false
last_modified_at: 2026-12-18T04:29:04+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="high" data-score="7.7" data-sevword="High" data-short="Upgrade to 2.3.1">
  <h2 id="h-writeup" class="vh">GHSA-7345-vjfr-2hcx</h2>
  <div class="ah" data-sev="high"><div class="ah-score"><p class="ah-num">7.7</p><p class="ah-sev">High</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:77%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-10-18</b><span>Reported privately</span></li><li><span class="tlv-d">24 days later</span><b>2026-11-11</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v">If you run <b>gpustack</b> <b>before 2.3.1</b>, upgrade to <b>2.3.1</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>a low-privilege account</em> and no user interaction, can <em>read sensitive data</em>, and <em>the impact reaches beyond the vulnerable component</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>Low</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>High</dd></div><div class="bx-c"><dt>Integrity</dt><dd>None</dd></div><div class="bx-c"><dt>Availability</dt><dd>None</dd></div><div class="bx-c"><dt>Scope</dt><dd>Changed</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Exposure of Sensitive Information to an Unauthorized Actor">CWE-200</abbr>, <abbr title="Insufficiently Protected Credentials">CWE-522</abbr> <span class="meta-s">Exposure of Sensitive Information to an Unauthorized Actor · Insufficiently Protected Credentials</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-7345-vjfr-2hcx">GHSA-7345-vjfr-2hcx</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:L/<wbr>PR:L/<wbr>UI:N/<wbr>S:C/<wbr>C:H/<wbr>I:N/<wbr>A:N</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in gpustack</dt><dd class="meta-v"><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1 · <a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8 · <a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7 · <a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0 · <a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4 · <a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4 · <a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></div></dl><div class="tl" role="group" aria-label="Disclosure timeline"><div class="tl-n"><b>2026-10-18</b><span>Reported privately</span></div><div class="tl-seg"><span>24 days</span></div><div class="tl-n"><b>2026-11-11</b><span>Published by the maintainer</span></div></div><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">gpustack<span class="k-lab">pip</span></div><div class="vt-bar nolo"><div class="vt-bad"><b>No lower bound</b><i>Affected</i><b>before 2.3.1</b></div><div class="vt-fix">Fixed in <b>2.3.1</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `gpustack` | pip | <= 2.2.3, < 2.3.1 | 2.3.1 |
{: .vh}

## Summary

GPUStack's cluster read APIs expose configured Hugging Face access tokens and container registry passwords in plaintext to authenticated users who can view the cluster.

Cluster visibility does not imply permission to retrieve these credentials. However, the public cluster response includes sensitive fields without masking them.

Affected surfaces include cluster list and detail responses and cluster watch events.

## Affected configurations

Exploitation requires:
- An authenticated account with permission to view a cluster.
- A Hugging Face token or container registry password stored in that cluster's configuration.

Platform-default clusters are shared with authenticated users by default unless that access grant has been revoked. As a result, a non-administrator account can meet the visibility requirement without any additional organization membership.

The issue does not grant access to clusters the caller cannot otherwise view.

## Impact

An attacker can obtain the values of `worker_config.huggingface_token` and passwords in `k8s_options.imageCredentials` for a visible cluster.

These credentials may allow access to private models or container images. Credentials with broader permissions may also permit changes to external repositories or other resources. Subsequent access depends on the credential's scope and the external service's access controls.

Cluster watch events may also expose sensitive values through configuration change history.

## Affected versions

GPUStack versions >= 2.2.0 and < 2.3.1.

## Patches

GPUStack 2.3.1 masks Hugging Face tokens and container registry passwords in public cluster responses, including list, detail, and watch responses.

Sensitive configuration history is removed from cluster watch events. Authorized configuration updates preserve existing credentials when masked values are submitted and continue to support explicit credential replacement.

Upgrading prevents further disclosure through these responses but does not invalidate credentials that may already have been exposed. Revoke or rotate potentially exposed Hugging Face tokens and registry credentials after securing the affected deployment.

## Workarounds

Until upgrading, restrict cluster read access to trusted users who are authorized to hold the configured credentials, including access through list, detail, and watch endpoints.

Alternatively, remove the affected credentials from cluster configuration where they are not required. Restrict access or remove the credentials before rotating them to avoid exposing replacement values.

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-200</b> Exposure of Sensitive Information to an Unauthorized Actor<br><b>CWE-522</b> Insufficiently Protected Credentials</dd><dt>Affected</dt><dd>gpustack <b>before 2.3.1</b></dd><dt>Fixed in</dt><dd><b>2.3.1</b></dd><dt>Disclosure</dt><dd><b>2026-10-18</b> Reported privately<br><span class="fs-gap">24 days later</span><b>2026-11-11</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-7345-vjfr-2hcx">GHSA-7345-vjfr-2hcx</a></dd><dt>Also in gpustack</dt><dd><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1<br><a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8<br><a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7<br><a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0<br><a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4<br><a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4<br><a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `gpustack` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-7345-vjfr-2hcx](https://github.com/gpustack/gpustack/security/advisories/GHSA-7345-vjfr-2hcx), published 2026-11-11.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="high"><div class="sr-h"><span class="sr-num">7.7</span><span class="sr-sev">High</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-200</b> Exposure of Sensitive Information to an Unauthorized Actor<br><b>CWE-522</b> Insufficiently Protected Credentials</dd><dt>Affected</dt><dd>gpustack <b>before 2.3.1</b></dd><dt>Fixed in</dt><dd><b>2.3.1</b></dd><dt>Disclosure</dt><dd><b>2026-10-18</b> Reported privately<br><span class="fs-gap">24 days later</span><b>2026-11-11</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-7345-vjfr-2hcx">GHSA-7345-vjfr-2hcx</a></dd><dt>Also in gpustack</dt><dd><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1<br><a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8<br><a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7<br><a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0<br><a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4<br><a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4<br><a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

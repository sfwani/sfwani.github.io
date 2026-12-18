---
title: "GHSA-ff8q-w4m5-4h73"
heading: "GHSA-ff8q-w4m5-4h73"
role: "create_cluster binds an arbitrary tenant's cloud credential with no ownership check"
seo_title: "GHSA-ff8q-w4m5-4h73: create_cluster binds an arbitrary tenant's cloud credential with no ownership… - Sanaan Fayaz Wani"
ghsa_id: "GHSA-ff8q-w4m5-4h73"
cve_id: ""
published_at: "2026-11-11"
permalink: /advisories/ghsa-ff8q-w4m5-4h73/
layout: c2
description: "create_cluster binds an arbitrary tenant's cloud credential with no ownership check. gpustack, CVSS 6.4 Medium, CWE-441 Unintended proxy. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-ff8q-w4m5-4h73.png
kicker_repo: "gpustack/gpustack"
comments: false
last_modified_at: 2026-12-18T04:29:04+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="medium" data-score="6.4" data-sevword="Medium" data-short="Upgrade to 2.3.1">
  <h2 id="h-writeup" class="vh">GHSA-ff8q-w4m5-4h73</h2>
  <div class="ah" data-sev="medium"><div class="ah-score"><p class="ah-num">6.4</p><p class="ah-sev">Medium</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:64%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-10-20</b><span>Reported privately</span></li><li><span class="tlv-d">22 days later</span><b>2026-11-11</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v">If you run <b>gpustack</b> <b>2.2.0 to 2.3.0</b>, upgrade to <b>2.3.1</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>a low-privilege account</em> and no user interaction, can <em>change some data and degrade its availability</em>, and <em>the impact reaches beyond the vulnerable component</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>Low</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>None</dd></div><div class="bx-c"><dt>Integrity</dt><dd>Low</dd></div><div class="bx-c"><dt>Availability</dt><dd>Low</dd></div><div class="bx-c"><dt>Scope</dt><dd>Changed</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:L/A:L" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Unintended Proxy or Intermediary">CWE-441</abbr>, <abbr title="Authorization Bypass Through User-Controlled Key">CWE-639</abbr> <span class="meta-s">Unintended Proxy or Intermediary · Authorization Bypass Through User-Controlled Key</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-ff8q-w4m5-4h73">GHSA-ff8q-w4m5-4h73</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:L/<wbr>PR:L/<wbr>UI:N/<wbr>S:C/<wbr>C:N/<wbr>I:L/<wbr>A:L</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in gpustack</dt><dd class="meta-v"><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1 · <a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8 · <a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7 · <a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0 · <a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7 · <a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4 · <a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4</dd></div></dl><div class="tl" role="group" aria-label="Disclosure timeline"><div class="tl-n"><b>2026-10-20</b><span>Reported privately</span></div><div class="tl-seg"><span>22 days</span></div><div class="tl-n"><b>2026-11-11</b><span>Published by the maintainer</span></div></div><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">gpustack<span class="k-lab">pip</span></div><div class="vt-bar"><div class="vt-pre">Not listed as affected</div><div class="vt-bad"><b>2.2.0</b><i>Affected</i><b>2.3.0</b></div><div class="vt-fix">Fixed in <b>2.3.1</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `gpustack` | pip | >= 2.2.0, <= 2.3.0 | 2.3.1 |
{: .vh}

## Summary

An authorization flaw in GPUStack's cloud cluster creation API allows an organization owner to bind another organization's cloud credential to a cluster they control.

The API accepts a caller-supplied `credential_id` without verifying that the credential is accessible to the caller or belongs to the cluster's organization. The background provisioning controller subsequently retrieves and uses that credential without checking the ownership relationship.

An attacker can therefore cause GPUStack to perform cloud provisioning operations using another organization's cloud account.

## Affected configurations

Exploitation requires:
- An authenticated organization owner with permission to create cloud clusters and worker pools.
- A cloud credential belonging to another organization, with permissions sufficient for the requested provider operations.
- Knowledge or discovery of the credential's numeric ID.

Ordinary organization members and users limited to personal scope do not have the required cluster-creation permission. Deployments without organization owners managing separate cloud credentials do not meet the prerequisite for this cross-organization attack.

## Impact

By creating a cluster referencing another organization's cloud credential and configuring a worker pool, an attacker can cause GPUStack to provision cloud instances in the account associated with that credential.

This can incur unauthorized charges and consume cloud resource quotas. GPUStack can also delete instances managed through the attacker's cluster using the same credential.

The impact is limited by the cloud credential's provider permissions and the operations exposed through GPUStack's provisioning workflow. This issue does not directly return the credential's secret value to the attacker, and unrestricted access to the victim's existing cloud resources has not been established.

## Affected versions

GPUStack versions >= 2.2.0 and < 2.3.1.

## Patches

GPUStack 2.3.1 validates cloud credential bindings when creating or updating a cluster. The credential must be accessible to the caller, belong to the same organization as the cluster, match the cluster's provider, and not be deleted.

The provisioning controller also revalidates persisted bindings before provisioning or deleting cloud instances. This prevents existing unauthorized bindings from continuing to reach provider APIs.

Cloud credential ownership and provider identity are immutable, while secret rotation remains supported.

## Workarounds

Until upgrading, restrict cloud cluster creation and worker-pool provisioning to trusted administrators.

Review existing clusters for credential bindings whose ownership does not match the cluster's ownership. Restricting new cluster creation alone does not prevent background operations through an existing unauthorized binding.

Where an unauthorized binding is suspected, revoke or disable the associated credential at the cloud provider to prevent further use.

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-441</b> Unintended Proxy or Intermediary<br><b>CWE-639</b> Authorization Bypass Through User-Controlled Key</dd><dt>Affected</dt><dd>gpustack <b>2.2.0 to 2.3.0</b></dd><dt>Fixed in</dt><dd><b>2.3.1</b></dd><dt>Disclosure</dt><dd><b>2026-10-20</b> Reported privately<br><span class="fs-gap">22 days later</span><b>2026-11-11</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-ff8q-w4m5-4h73">GHSA-ff8q-w4m5-4h73</a></dd><dt>Also in gpustack</dt><dd><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1<br><a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8<br><a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7<br><a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0<br><a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7<br><a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4<br><a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `gpustack` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-ff8q-w4m5-4h73](https://github.com/gpustack/gpustack/security/advisories/GHSA-ff8q-w4m5-4h73), published 2026-11-11.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="medium"><div class="sr-h"><span class="sr-num">6.4</span><span class="sr-sev">Medium</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-441</b> Unintended Proxy or Intermediary<br><b>CWE-639</b> Authorization Bypass Through User-Controlled Key</dd><dt>Affected</dt><dd>gpustack <b>2.2.0 to 2.3.0</b></dd><dt>Fixed in</dt><dd><b>2.3.1</b></dd><dt>Disclosure</dt><dd><b>2026-10-20</b> Reported privately<br><span class="fs-gap">22 days later</span><b>2026-11-11</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-ff8q-w4m5-4h73">GHSA-ff8q-w4m5-4h73</a></dd><dt>Also in gpustack</dt><dd><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1<br><a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8<br><a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7<br><a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0<br><a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7<br><a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4<br><a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

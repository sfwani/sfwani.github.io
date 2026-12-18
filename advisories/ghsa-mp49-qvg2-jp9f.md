---
title: "GHSA-mp49-qvg2-jp9f"
heading: "GHSA-mp49-qvg2-jp9f"
role: "Missing authorization on POST /v2/model-instances allows cross-tenant model-instance injection"
seo_title: "GHSA-mp49-qvg2-jp9f: Missing authorization on POST /v2/model-instances allows cross-tenant… - Sanaan Fayaz Wani"
ghsa_id: "GHSA-mp49-qvg2-jp9f"
cve_id: ""
published_at: "2026-11-11"
permalink: /advisories/ghsa-mp49-qvg2-jp9f/
layout: c2
description: "Missing authorization on POST /v2/model-instances allows cross-tenant model-instance injection. gpustack, CVSS 6.4 Medium, CWE-862 Missing authorization. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-mp49-qvg2-jp9f.png
kicker_repo: "gpustack/gpustack"
comments: false
last_modified_at: 2026-12-18T04:29:04+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="medium" data-score="6.4" data-sevword="Medium" data-short="Upgrade to 2.3.1">
  <h2 id="h-writeup" class="vh">GHSA-mp49-qvg2-jp9f</h2>
  <div class="ah" data-sev="medium"><div class="ah-score"><p class="ah-num">6.4</p><p class="ah-sev">Medium</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:64%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-10-20</b><span>Reported privately</span></li><li><span class="tlv-d">22 days later</span><b>2026-11-11</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v">If you run <b>gpustack</b> <b>before 2.3.1</b>, upgrade to <b>2.3.1</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>a low-privilege account</em> and no user interaction, can <em>change some data and degrade its availability</em>, and <em>the impact reaches beyond the vulnerable component</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>Low</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>None</dd></div><div class="bx-c"><dt>Integrity</dt><dd>Low</dd></div><div class="bx-c"><dt>Availability</dt><dd>Low</dd></div><div class="bx-c"><dt>Scope</dt><dd>Changed</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:L/A:L" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Missing Authorization">CWE-862</abbr> <span class="meta-s">Missing Authorization</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-mp49-qvg2-jp9f">GHSA-mp49-qvg2-jp9f</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:L/<wbr>PR:L/<wbr>UI:N/<wbr>S:C/<wbr>C:N/<wbr>I:L/<wbr>A:L</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in gpustack</dt><dd class="meta-v"><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1 · <a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8 · <a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7 · <a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0 · <a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7 · <a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4 · <a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></div></dl><div class="tl" role="group" aria-label="Disclosure timeline"><div class="tl-n"><b>2026-10-20</b><span>Reported privately</span></div><div class="tl-seg"><span>22 days</span></div><div class="tl-n"><b>2026-11-11</b><span>Published by the maintainer</span></div></div><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">gpustack<span class="k-lab">pip</span></div><div class="vt-bar nolo"><div class="vt-bad"><b>No lower bound</b><i>Affected</i><b>before 2.3.1</b></div><div class="vt-fix">Fixed in <b>2.3.1</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `gpustack` | pip | <= 2.2.3, < 2.3.1 | 2.3.1 |
{: .vh}

## Summary

A missing authorization check in `POST /v2/model-instances` allows an organization owner to create model instances associated with another organization's model.

The handler retrieves the referenced model without checking the caller's access and assigns the model's ownership to the new instance. An attacker can therefore insert unauthorized instance records into another organization's deployment, including records marked as running.

## Affected configurations

Exploitation requires an authenticated organization owner with access to the model-instance creation API and knowledge or discovery of a model ID belonging to another organization.

Ordinary organization members and users limited to personal scope cannot access this management operation. Deployments without organization owners managing separately owned models do not meet the prerequisite for this cross-organization attack.

## Impact

Unauthorized instance records can affect a model's replica and readiness accounting and interfere with inference routing, causing request failures or incorrect responses.

In deployments where the gateway builds upstream destinations from instance-provided addresses, an injected running instance may direct inference traffic to an attacker-controlled endpoint. Requests routed to that endpoint may expose their contents and receive attacker-controlled responses.

The routing impact depends on the gateway configuration and whether the injected instance is incorporated into active routing before reconciliation removes or changes it. Reconciliation may limit the duration of an individual injection but does not prevent repeated unauthorized creation.

## Affected versions

GPUStack versions >= 2.2.0 and < 2.3.1.

## Patches

GPUStack 2.3.1 checks the caller's access to the parent model before creating a model instance.

New instances inherit their ownership and cluster bindings from the authorized parent model. Explicit ownership or cluster values that conflict with the parent model are rejected.

## Workarounds

Until upgrading, restrict access to `POST /v2/model-instances` to trusted platform administrators and required internal service principals.

Review affected deployments for unexpected model instances. Removing unauthorized records alone does not prevent further injection while the vulnerable endpoint remains accessible.

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-862</b> Missing Authorization</dd><dt>Affected</dt><dd>gpustack <b>before 2.3.1</b></dd><dt>Fixed in</dt><dd><b>2.3.1</b></dd><dt>Disclosure</dt><dd><b>2026-10-20</b> Reported privately<br><span class="fs-gap">22 days later</span><b>2026-11-11</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-mp49-qvg2-jp9f">GHSA-mp49-qvg2-jp9f</a></dd><dt>Also in gpustack</dt><dd><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1<br><a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8<br><a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7<br><a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0<br><a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7<br><a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4<br><a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `gpustack` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-mp49-qvg2-jp9f](https://github.com/gpustack/gpustack/security/advisories/GHSA-mp49-qvg2-jp9f), published 2026-11-11.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="medium"><div class="sr-h"><span class="sr-num">6.4</span><span class="sr-sev">Medium</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-862</b> Missing Authorization</dd><dt>Affected</dt><dd>gpustack <b>before 2.3.1</b></dd><dt>Fixed in</dt><dd><b>2.3.1</b></dd><dt>Disclosure</dt><dd><b>2026-10-20</b> Reported privately<br><span class="fs-gap">22 days later</span><b>2026-11-11</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-mp49-qvg2-jp9f">GHSA-mp49-qvg2-jp9f</a></dd><dt>Also in gpustack</dt><dd><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1<br><a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8<br><a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7<br><a href="/advisories/ghsa-33f6-vcmh-2xfm/">GHSA-33f6-vcmh-2xfm</a> 9.0<br><a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7<br><a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4<br><a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

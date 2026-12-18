---
title: "GHSA-33f6-vcmh-2xfm"
heading: "GHSA-33f6-vcmh-2xfm"
role: "owner_principal_id mass-assignment on update lets a non-admin publish Global or plant rows in other tenants"
seo_title: "GHSA-33f6-vcmh-2xfm: owner_principal_id mass-assignment on update lets a non-admin publish Global or… - Sanaan Fayaz Wani"
ghsa_id: "GHSA-33f6-vcmh-2xfm"
cve_id: ""
published_at: "2026-11-11"
permalink: /advisories/ghsa-33f6-vcmh-2xfm/
layout: c2
description: "owner_principal_id mass-assignment on update lets a non-admin publish Global or plant rows in other tenants. gpustack, CVSS 9.0 Critical, CWE-269 Privilege escalation. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-33f6-vcmh-2xfm.png
kicker_repo: "gpustack/gpustack"
comments: false
last_modified_at: 2026-12-18T04:29:04+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="critical" data-score="9.0" data-sevword="Critical" data-short="Upgrade to 2.3.1">
  <h2 id="h-writeup" class="vh">GHSA-33f6-vcmh-2xfm</h2>
  <div class="ah" data-sev="critical"><div class="ah-score"><p class="ah-num">9.0</p><p class="ah-sev">Critical</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:90%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-10-18</b><span>Reported privately</span></li><li><span class="tlv-d">24 days later</span><b>2026-11-11</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v">If you run <b>gpustack</b> <b>before 2.3.1</b>, upgrade to <b>2.3.1</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>a low-privilege account</em>, if a user takes some action, can <em>read and change sensitive data and make it unavailable</em>, and <em>the impact reaches beyond the vulnerable component</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>Low</dd></div><div class="bx-c"><dt>User interaction</dt><dd>Required</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>High</dd></div><div class="bx-c"><dt>Integrity</dt><dd>High</dd></div><div class="bx-c"><dt>Availability</dt><dd>High</dd></div><div class="bx-c"><dt>Scope</dt><dd>Changed</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:H" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Improper Privilege Management">CWE-269</abbr>, <abbr title="Authorization Bypass Through User-Controlled Key">CWE-639</abbr> <span class="meta-s">Improper Privilege Management · Authorization Bypass Through User-Controlled Key</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-33f6-vcmh-2xfm">GHSA-33f6-vcmh-2xfm</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:L/<wbr>PR:L/<wbr>UI:R/<wbr>S:C/<wbr>C:H/<wbr>I:H/<wbr>A:H</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in gpustack</dt><dd class="meta-v"><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1 · <a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8 · <a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7 · <a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7 · <a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4 · <a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4 · <a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></div></dl><div class="tl" role="group" aria-label="Disclosure timeline"><div class="tl-n"><b>2026-10-18</b><span>Reported privately</span></div><div class="tl-seg"><span>24 days</span></div><div class="tl-n"><b>2026-11-11</b><span>Published by the maintainer</span></div></div><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">gpustack<span class="k-lab">pip</span></div><div class="vt-bar nolo"><div class="vt-bad"><b>No lower bound</b><i>Affected</i><b>before 2.3.1</b></div><div class="vt-fix">Fixed in <b>2.3.1</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `gpustack` | pip | <= 2.2.3, < 2.3.1 | 2.3.1 |
{: .vh}

## Summary

An authorization flaw in GPUStack's resource update handling allows an authenticated user to change the ownership of a resource they are permitted to update.

Affected handlers authorize access to the existing resource but accept a replacement `owner_principal_id` without validating the ownership change. An attacker can assign a writable resource to another principal or, for resource types that support global ownership, set its owner to null.

For GPU instance templates, this allows a non-administrator to publish an attacker-controlled template globally, bypassing the administrator-only restriction on global template creation.

## Affected configurations

Exploitation requires an authenticated account with permission to update an affected resource.

The GPU instance template path is available to ordinary users in personal scope and does not require organization membership. Other affected resource types retain their existing role requirements.

Affected update paths include GPU instance templates, persistent-volume types, persistent volumes, SSH public keys, cloud credentials, models, and model instances. Whether a resource can become global depends on that resource type's ownership constraints.

## Impact

An attacker can change the visibility and ownership of a resource they control, including placing it in another principal's scope. For resources that support global ownership, the attacker can bypass restrictions intended to reserve global publication for administrators.

A globally published GPU instance template becomes available to other users as a launch option. If another user selects a malicious template and launches an instance using its container image, attacker-controlled code runs in that workload.

Such code may access or modify data and credentials available to the workload and disrupt its operation. The extent of this impact depends on the workload's permissions, mounted resources, network access, and deployment restrictions. This does not by itself establish unrestricted control of the host or the entire platform.

The ownership change itself requires no interaction from another user. The malicious-template execution scenario requires another user to select and launch the template.

## Affected versions

GPUStack versions >= 2.2.0 and < 2.3.1.

## Patches

GPUStack 2.3.1 makes resource ownership immutable through ordinary update operations. Requests that change `owner_principal_id` are rejected, while requests that omit it or repeat the existing value remain supported.

The protection is enforced in shared update handling and ORM persistence checks. Model instances also preserve their parent-model and cluster bindings.

Upgrading prevents further unauthorized ownership changes but does not automatically restore ownership or remove templates published before the upgrade. Administrators should review unexpected global resources and ownership assignments.

## Workarounds

Until upgrading, restrict affected resource update endpoints to trusted users, or enforce a server-side policy that rejects ownership changes.

Restrict untrusted template creation and updates, and review global templates before allowing users to launch instances from them.

If a suspicious template has already been used, review the resulting workloads and any data or credentials made available to them.

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-269</b> Improper Privilege Management<br><b>CWE-639</b> Authorization Bypass Through User-Controlled Key</dd><dt>Affected</dt><dd>gpustack <b>before 2.3.1</b></dd><dt>Fixed in</dt><dd><b>2.3.1</b></dd><dt>Disclosure</dt><dd><b>2026-10-18</b> Reported privately<br><span class="fs-gap">24 days later</span><b>2026-11-11</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-33f6-vcmh-2xfm">GHSA-33f6-vcmh-2xfm</a></dd><dt>Also in gpustack</dt><dd><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1<br><a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8<br><a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7<br><a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7<br><a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4<br><a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4<br><a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `gpustack` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-33f6-vcmh-2xfm](https://github.com/gpustack/gpustack/security/advisories/GHSA-33f6-vcmh-2xfm), published 2026-11-11.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="critical"><div class="sr-h"><span class="sr-num">9.0</span><span class="sr-sev">Critical</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-269</b> Improper Privilege Management<br><b>CWE-639</b> Authorization Bypass Through User-Controlled Key</dd><dt>Affected</dt><dd>gpustack <b>before 2.3.1</b></dd><dt>Fixed in</dt><dd><b>2.3.1</b></dd><dt>Disclosure</dt><dd><b>2026-10-18</b> Reported privately<br><span class="fs-gap">24 days later</span><b>2026-11-11</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/gpustack/gpustack/security/advisories/GHSA-33f6-vcmh-2xfm">GHSA-33f6-vcmh-2xfm</a></dd><dt>Also in gpustack</dt><dd><a href="/advisories/ghsa-gjf9-3p3r-9h9c/">GHSA-gjf9-3p3r-9h9c</a> 9.1<br><a href="/advisories/ghsa-9vwx-hfm8-g59g/">GHSA-9vwx-hfm8-g59g</a> 8.8<br><a href="/advisories/ghsa-9jmg-hx5p-h592/">GHSA-9jmg-hx5p-h592</a> 7.7<br><a href="/advisories/ghsa-7345-vjfr-2hcx/">GHSA-7345-vjfr-2hcx</a> 7.7<br><a href="/advisories/ghsa-6c24-hv2c-xgp4/">GHSA-6c24-hv2c-xgp4</a> 5.4<br><a href="/advisories/ghsa-mp49-qvg2-jp9f/">GHSA-mp49-qvg2-jp9f</a> 6.4<br><a href="/advisories/ghsa-ff8q-w4m5-4h73/">GHSA-ff8q-w4m5-4h73</a> 6.4</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

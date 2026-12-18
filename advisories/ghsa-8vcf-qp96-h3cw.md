---
title: "GHSA-8vcf-qp96-h3cw"
heading: "GHSA-8vcf-qp96-h3cw"
role: "Default AGENTA_AUTH_KEY \"replace-me\" grants unauthenticated access to the platform admin API"
seo_title: "GHSA-8vcf-qp96-h3cw: Default AGENTA_AUTH_KEY \"replace-me\" grants unauthenticated access to the… - Sanaan Fayaz Wani"
ghsa_id: "GHSA-8vcf-qp96-h3cw"
cve_id: ""
published_at: "2026-12-16"
permalink: /advisories/ghsa-8vcf-qp96-h3cw/
layout: c2
description: "Default AGENTA_AUTH_KEY \"replace-me\" grants unauthenticated access to the platform admin API. agenta, CVSS 9.8 Critical, CWE-1188 Insecure default. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-8vcf-qp96-h3cw.png
kicker_repo: "Agenta-AI/agenta"
comments: false
last_modified_at: 2026-12-18T04:32:51+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="critical" data-score="9.8" data-sevword="Critical" data-short="Upgrade to 0.133.2">
  <h2 id="h-writeup" class="vh">GHSA-8vcf-qp96-h3cw</h2>
  <div class="ah" data-sev="critical"><div class="ah-score"><p class="ah-num">9.8</p><p class="ah-sev">Critical</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:98%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-12-16</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v">If you run <b>agenta</b> <b>0.133.1 and earlier</b>, upgrade to <b>0.133.2</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>no account</em> and no user interaction, can <em>read and change sensitive data and make it unavailable</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>None</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>High</dd></div><div class="bx-c"><dt>Integrity</dt><dd>High</dd></div><div class="bx-c"><dt>Availability</dt><dd>High</dd></div><div class="bx-c"><dt>Scope</dt><dd>Unchanged</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Initialization of a Resource with an Insecure Default">CWE-1188</abbr>, <abbr title="Use of Default Credentials">CWE-1392</abbr> <span class="meta-s">Initialization of a Resource with an Insecure Default · Use of Default Credentials</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/Agenta-AI/agenta/security/advisories/GHSA-8vcf-qp96-h3cw">GHSA-8vcf-qp96-h3cw</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:L/<wbr>PR:N/<wbr>UI:N/<wbr>S:U/<wbr>C:H/<wbr>I:H/<wbr>A:H</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in agenta</dt><dd class="meta-v"><a href="/advisories/ghsa-2q47-86pq-2x4w/">GHSA-2q47-86pq-2x4w</a> 7.3 · <a href="/advisories/ghsa-75mw-h354-ch76/">GHSA-75mw-h354-ch76</a> 8.1 · <a href="/advisories/ghsa-m9g3-hhhh-g2q6/">GHSA-m9g3-hhhh-g2q6</a> 8.8</dd></div></dl><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">agenta<span class="k-lab">pip</span></div><div class="vt-bar nolo"><div class="vt-bad"><b>No lower bound</b><i>Affected</i><b>0.133.1</b></div><div class="vt-fix">Fixed in <b>0.133.2</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `agenta` | pip | <= 0.133.1 | 0.133.2 |
{: .vh}

## Summary
When `AGENTA_AUTH_KEY` is unset, or set to the `replace-me` placeholder shipped in the self-hosting example env files, the Agenta API accepts `Authorization: Access replace-me` as the platform administrator credential. The same value is the signing key for `Secret` tokens.

## Impact
An unauthenticated attacker who can reach a self-hosted instance that kept the placeholder can call every `/admin/` route: reset any user's password, create accounts and API keys for any project, delete accounts and transfer organization ownership. The attacker can also sign `Secret` tokens for any user. Instances that set a strong, unique `AGENTA_AUTH_KEY` are not affected.

Helm installs are not affected unless `secrets.existingSecret` is set, because the chart refuses the placeholder.

## Affected versions
Self-hosted Agenta up to and including v0.133.1. Patched version: 0.133.2.

## Workarounds
Set `AGENTA_AUTH_KEY` (and `AGENTA_CRYPT_KEY`) to strong random values, for example `openssl rand -hex 32`, and restart. Block `/api/admin/` at your reverse proxy if you do not use it.

## Credit
Reported independently by therawdev and shukla304, kta1kri, apvxlab (AppViewX), morgan-coded, sfwani, Maurice Ng and team (University of Sydney) and Prem Lingayat.

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-1188</b> Initialization of a Resource with an Insecure Default<br><b>CWE-1392</b> Use of Default Credentials</dd><dt>Affected</dt><dd>agenta <b>0.133.1 and earlier</b></dd><dt>Fixed in</dt><dd><b>0.133.2</b></dd><dt>Disclosure</dt><dd><b>2026-12-16</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/Agenta-AI/agenta/security/advisories/GHSA-8vcf-qp96-h3cw">GHSA-8vcf-qp96-h3cw</a></dd><dt>Also in agenta</dt><dd><a href="/advisories/ghsa-2q47-86pq-2x4w/">GHSA-2q47-86pq-2x4w</a> 7.3<br><a href="/advisories/ghsa-75mw-h354-ch76/">GHSA-75mw-h354-ch76</a> 8.1<br><a href="/advisories/ghsa-m9g3-hhhh-g2q6/">GHSA-m9g3-hhhh-g2q6</a> 8.8</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `agenta` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-8vcf-qp96-h3cw](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-8vcf-qp96-h3cw), published 2026-12-16.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="critical"><div class="sr-h"><span class="sr-num">9.8</span><span class="sr-sev">Critical</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-1188</b> Initialization of a Resource with an Insecure Default<br><b>CWE-1392</b> Use of Default Credentials</dd><dt>Affected</dt><dd>agenta <b>0.133.1 and earlier</b></dd><dt>Fixed in</dt><dd><b>0.133.2</b></dd><dt>Disclosure</dt><dd><b>2026-12-16</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/Agenta-AI/agenta/security/advisories/GHSA-8vcf-qp96-h3cw">GHSA-8vcf-qp96-h3cw</a></dd><dt>Also in agenta</dt><dd><a href="/advisories/ghsa-2q47-86pq-2x4w/">GHSA-2q47-86pq-2x4w</a> 7.3<br><a href="/advisories/ghsa-75mw-h354-ch76/">GHSA-75mw-h354-ch76</a> 8.1<br><a href="/advisories/ghsa-m9g3-hhhh-g2q6/">GHSA-m9g3-hhhh-g2q6</a> 8.8</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

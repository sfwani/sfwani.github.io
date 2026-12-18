---
title: "GHSA-75mw-h354-ch76"
heading: "GHSA-75mw-h354-ch76"
role: "Account takeover: email/password sign-up links to an existing account by unverified email"
seo_title: "GHSA-75mw-h354-ch76: Account takeover: email/password sign-up links to an existing account by… - Sanaan Fayaz Wani"
ghsa_id: "GHSA-75mw-h354-ch76"
cve_id: ""
published_at: "2026-12-16"
permalink: /advisories/ghsa-75mw-h354-ch76/
layout: c2
description: "Account takeover: email/password sign-up links to an existing account by unverified email. agenta, CVSS 8.1 High, CWE-287 Authentication bypass. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-75mw-h354-ch76.png
kicker_repo: "Agenta-AI/agenta"
comments: false
last_modified_at: 2026-12-18T04:29:04+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="high" data-score="8.1" data-sevword="High" data-short="Upgrade to 0.133.2">
  <h2 id="h-writeup" class="vh">GHSA-75mw-h354-ch76</h2>
  <div class="ah" data-sev="high"><div class="ah-score"><p class="ah-num">8.1</p><p class="ah-sev">High</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:81%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-11-24</b><span>Reported privately</span></li><li><span class="tlv-d">22 days later</span><b>2026-12-16</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v">If you run <b>agenta</b> <b>0.133.1 and earlier</b>, upgrade to <b>0.133.2</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>no account</em> and no user interaction, given conditions outside the attacker's control, can <em>read and change sensitive data and make it unavailable</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>High</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>None</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>High</dd></div><div class="bx-c"><dt>Integrity</dt><dd>High</dd></div><div class="bx-c"><dt>Availability</dt><dd>High</dd></div><div class="bx-c"><dt>Scope</dt><dd>Unchanged</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Improper Authentication">CWE-287</abbr>, <abbr title="Insufficient Verification of Data Authenticity">CWE-345</abbr> <span class="meta-s">Improper Authentication · Insufficient Verification of Data Authenticity</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/Agenta-AI/agenta/security/advisories/GHSA-75mw-h354-ch76">GHSA-75mw-h354-ch76</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:H/<wbr>PR:N/<wbr>UI:N/<wbr>S:U/<wbr>C:H/<wbr>I:H/<wbr>A:H</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in agenta</dt><dd class="meta-v"><a href="/advisories/ghsa-2q47-86pq-2x4w/">GHSA-2q47-86pq-2x4w</a> 7.3 · <a href="/advisories/ghsa-m9g3-hhhh-g2q6/">GHSA-m9g3-hhhh-g2q6</a> 8.8 · <a href="/advisories/ghsa-8vcf-qp96-h3cw/">GHSA-8vcf-qp96-h3cw</a> 9.8</dd></div></dl><div class="tl" role="group" aria-label="Disclosure timeline"><div class="tl-n"><b>2026-11-24</b><span>Reported privately</span></div><div class="tl-seg"><span>22 days</span></div><div class="tl-n"><b>2026-12-16</b><span>Published by the maintainer</span></div></div><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">agenta<span class="k-lab">pip</span></div><div class="vt-bar nolo"><div class="vt-bad"><b>No lower bound</b><i>Affected</i><b>0.133.1</b></div><div class="vt-fix">Fixed in <b>0.133.2</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `agenta` | pip | <= 0.133.1 | 0.133.2 |
{: .vh}

## Summary
On self-hosted Agenta with email/password sign-up enabled (the default when no email provider is configured), signing up with an email that already belongs to an Agenta user who has no password login creates a new, unverified login and links it to that existing user. The session is accepted at once. The same email-based linking applies when a user later signs in through a third-party provider for an email someone already registered.

## Impact
An unauthenticated attacker who knows a victim's email can take over accounts created through the admin API, or through OAuth/OIDC on instances that also allow password sign-up, and gets the victim's organizations, projects and roles.

## Affected versions
Self-hosted Agenta up to and including v0.133.1. Agenta Cloud uses email OTP sign-in and is not affected. Patched version: 0.133.2.

## Workarounds
Configure an email provider (SMTP or SendGrid) so sign-in uses one-time codes, or set `AGENTA_ACCESS_EMAIL_DISABLED=true` if you only use OIDC.

## Credit
Reported independently by sfwani and Aleksandr Tynianov (tynianov1).

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-287</b> Improper Authentication<br><b>CWE-345</b> Insufficient Verification of Data Authenticity</dd><dt>Affected</dt><dd>agenta <b>0.133.1 and earlier</b></dd><dt>Fixed in</dt><dd><b>0.133.2</b></dd><dt>Disclosure</dt><dd><b>2026-11-24</b> Reported privately<br><span class="fs-gap">22 days later</span><b>2026-12-16</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/Agenta-AI/agenta/security/advisories/GHSA-75mw-h354-ch76">GHSA-75mw-h354-ch76</a></dd><dt>Also in agenta</dt><dd><a href="/advisories/ghsa-2q47-86pq-2x4w/">GHSA-2q47-86pq-2x4w</a> 7.3<br><a href="/advisories/ghsa-m9g3-hhhh-g2q6/">GHSA-m9g3-hhhh-g2q6</a> 8.8<br><a href="/advisories/ghsa-8vcf-qp96-h3cw/">GHSA-8vcf-qp96-h3cw</a> 9.8</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `agenta` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-75mw-h354-ch76](https://github.com/Agenta-AI/agenta/security/advisories/GHSA-75mw-h354-ch76), published 2026-12-16.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="high"><div class="sr-h"><span class="sr-num">8.1</span><span class="sr-sev">High</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-287</b> Improper Authentication<br><b>CWE-345</b> Insufficient Verification of Data Authenticity</dd><dt>Affected</dt><dd>agenta <b>0.133.1 and earlier</b></dd><dt>Fixed in</dt><dd><b>0.133.2</b></dd><dt>Disclosure</dt><dd><b>2026-11-24</b> Reported privately<br><span class="fs-gap">22 days later</span><b>2026-12-16</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/Agenta-AI/agenta/security/advisories/GHSA-75mw-h354-ch76">GHSA-75mw-h354-ch76</a></dd><dt>Also in agenta</dt><dd><a href="/advisories/ghsa-2q47-86pq-2x4w/">GHSA-2q47-86pq-2x4w</a> 7.3<br><a href="/advisories/ghsa-m9g3-hhhh-g2q6/">GHSA-m9g3-hhhh-g2q6</a> 8.8<br><a href="/advisories/ghsa-8vcf-qp96-h3cw/">GHSA-8vcf-qp96-h3cw</a> 9.8</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

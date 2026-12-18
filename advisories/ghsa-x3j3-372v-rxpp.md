---
title: "GHSA-x3j3-372v-rxpp"
heading: "GHSA-x3j3-372v-rxpp"
role: "Locked View Protection Bypass via Internal Batch API"
seo_title: "GHSA-x3j3-372v-rxpp: Locked View Protection Bypass via Internal Batch API - Sanaan Fayaz Wani"
ghsa_id: "GHSA-x3j3-372v-rxpp"
cve_id: ""
published_at: "2026-11-25"
permalink: /advisories/ghsa-x3j3-372v-rxpp/
layout: c2
description: "Locked View Protection Bypass via Internal Batch API. nocodb, CVSS 4.3 Medium, CWE-863 Incorrect authorization. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-x3j3-372v-rxpp.png
kicker_repo: "nocodb/nocodb"
comments: false
last_modified_at: 2026-12-18T04:29:04+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="medium" data-score="4.3" data-sevword="Medium" data-short="Upgrade to 2026.10.1">
  <h2 id="h-writeup" class="vh">GHSA-x3j3-372v-rxpp</h2>
  <div class="ah" data-sev="medium"><div class="ah-score"><p class="ah-num">4.3</p><p class="ah-sev">Medium</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:43%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-09-24</b><span>Reported privately</span></li><li><span class="tlv-d">62 days later</span><b>2026-11-25</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v">If you run <b>nocodb</b> <b>2026.06.2 to before 2026.10.1</b>, upgrade to <b>2026.10.1</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>a low-privilege account</em> and no user interaction, can <em>change some data</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>Low</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>None</dd></div><div class="bx-c"><dt>Integrity</dt><dd>Low</dd></div><div class="bx-c"><dt>Availability</dt><dd>None</dd></div><div class="bx-c"><dt>Scope</dt><dd>Unchanged</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:L/A:N" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Incorrect Authorization">CWE-863</abbr> <span class="meta-s">Incorrect Authorization</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/nocodb/nocodb/security/advisories/GHSA-x3j3-372v-rxpp">GHSA-x3j3-372v-rxpp</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:L/<wbr>PR:L/<wbr>UI:N/<wbr>S:U/<wbr>C:N/<wbr>I:L/<wbr>A:N</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in nocodb</dt><dd class="meta-v"><a href="/advisories/ghsa-5vw3-3mvq-x566/">GHSA-5vw3-3mvq-x566</a> 4.3 · <a href="/advisories/ghsa-jcc2-3vff-7867/">GHSA-jcc2-3vff-7867</a> 6.5 · <a href="/advisories/ghsa-jmgj-cq6g-6hr2/">GHSA-jmgj-cq6g-6hr2</a> 2.7</dd></div></dl><div class="tl" role="group" aria-label="Disclosure timeline"><div class="tl-n"><b>2026-09-24</b><span>Reported privately</span></div><div class="tl-seg"><span>62 days</span></div><div class="tl-n"><b>2026-11-25</b><span>Published by the maintainer</span></div></div><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">nocodb</div><div class="vt-bar"><div class="vt-pre">Not listed as affected</div><div class="vt-bad"><b>2026.06.2</b><i>Affected</i><b>before 2026.10.1</b></div><div class="vt-fix">Fixed in <b>2026.10.1</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `nocodb` | other | >= 2026.06.2, < 2026.10.1 | 2026.10.1 |
{: .vh}

### Summary

The internal API's batch envelope ran its sub-operations without resolving the view each one targeted, so the server-side check that stops base editors from changing locked views did not apply to several view operations sent inside a batch.

### Details

The ID-extraction middleware runs once, on the envelope request, whose query names no view, so no view is attached to it. `runBatchedOp` in `internal.controller.ts` derives each sub-request from the envelope through the prototype chain and only then overlays the sub-operation's query. `checkAcl` resolves the view again only for a hardcoded list of filter, sort, column and view-update operations, so any other view operation reached the editor locked-view gate in the ACL middleware with no view attached, and the gate did not fire. Form view updates are outside that list, and `formViewUpdate` in `forms.service.ts` has no lock check of its own, so a batched update changed a locked form view's settings. The bulk column visibility and filter logic updates were missing from the list as well. In the Enterprise build, `viewDelete` in `ee/services/views.service.ts` moves the view to the trash without the lock and ownership checks that the Community Edition service applies, so a batched delete also removed a locked view. Each batched sub-operation now has its view resolved from its own ids before the gate runs, and the services behind these operations, including the Enterprise view delete, now check the lock themselves, on the view each change applies to.

### Impact

An attacker needs an account with the Editor role on the base. They could change the settings of a form view its owner had locked, such as its headings, success message, redirect URL, notification email and open and close dates, and in the Enterprise build delete a locked view. No record data beyond what an editor can already read was exposed.

### Credit

This issue was reported by [@sfwani](https://github.com/sfwani).

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-863</b> Incorrect Authorization</dd><dt>Affected</dt><dd>nocodb <b>2026.06.2 to before 2026.10.1</b></dd><dt>Fixed in</dt><dd><b>2026.10.1</b></dd><dt>Disclosure</dt><dd><b>2026-09-24</b> Reported privately<br><span class="fs-gap">62 days later</span><b>2026-11-25</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/nocodb/nocodb/security/advisories/GHSA-x3j3-372v-rxpp">GHSA-x3j3-372v-rxpp</a></dd><dt>Also in nocodb</dt><dd><a href="/advisories/ghsa-5vw3-3mvq-x566/">GHSA-5vw3-3mvq-x566</a> 4.3<br><a href="/advisories/ghsa-jcc2-3vff-7867/">GHSA-jcc2-3vff-7867</a> 6.5<br><a href="/advisories/ghsa-jmgj-cq6g-6hr2/">GHSA-jmgj-cq6g-6hr2</a> 2.7</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `nocodb` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-x3j3-372v-rxpp](https://github.com/nocodb/nocodb/security/advisories/GHSA-x3j3-372v-rxpp), published 2026-11-25.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="medium"><div class="sr-h"><span class="sr-num">4.3</span><span class="sr-sev">Medium</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-863</b> Incorrect Authorization</dd><dt>Affected</dt><dd>nocodb <b>2026.06.2 to before 2026.10.1</b></dd><dt>Fixed in</dt><dd><b>2026.10.1</b></dd><dt>Disclosure</dt><dd><b>2026-09-24</b> Reported privately<br><span class="fs-gap">62 days later</span><b>2026-11-25</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/nocodb/nocodb/security/advisories/GHSA-x3j3-372v-rxpp">GHSA-x3j3-372v-rxpp</a></dd><dt>Also in nocodb</dt><dd><a href="/advisories/ghsa-5vw3-3mvq-x566/">GHSA-5vw3-3mvq-x566</a> 4.3<br><a href="/advisories/ghsa-jcc2-3vff-7867/">GHSA-jcc2-3vff-7867</a> 6.5<br><a href="/advisories/ghsa-jmgj-cq6g-6hr2/">GHSA-jmgj-cq6g-6hr2</a> 2.7</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

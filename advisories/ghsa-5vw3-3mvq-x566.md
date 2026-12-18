---
title: "GHSA-5vw3-3mvq-x566"
heading: "GHSA-5vw3-3mvq-x566"
role: "Locked View Protection Bypass via Bulk View Updates"
seo_title: "GHSA-5vw3-3mvq-x566: Locked View Protection Bypass via Bulk View Updates - Sanaan Fayaz Wani"
ghsa_id: "GHSA-5vw3-3mvq-x566"
cve_id: ""
published_at: "2026-11-25"
permalink: /advisories/ghsa-5vw3-3mvq-x566/
layout: c2
description: "Locked View Protection Bypass via Bulk View Updates. nocodb, CVSS 4.3 Medium, CWE-863 Incorrect authorization. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-5vw3-3mvq-x566.png
kicker_repo: "nocodb/nocodb"
comments: false
last_modified_at: 2026-12-18T04:29:04+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="medium" data-score="4.3" data-sevword="Medium" data-short="Upgrade to 2026.10.2">
  <h2 id="h-writeup" class="vh">GHSA-5vw3-3mvq-x566</h2>
  <div class="ah" data-sev="medium"><div class="ah-score"><p class="ah-num">4.3</p><p class="ah-sev">Medium</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:43%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-09-24</b><span>Reported privately</span></li><li><span class="tlv-d">62 days later</span><b>2026-11-25</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v">If you run <b>nocodb</b> <b>2026.04.2 to before 2026.10.2</b>, upgrade to <b>2026.10.2</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>a low-privilege account</em> and no user interaction, can <em>change some data</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>Low</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>None</dd></div><div class="bx-c"><dt>Integrity</dt><dd>Low</dd></div><div class="bx-c"><dt>Availability</dt><dd>None</dd></div><div class="bx-c"><dt>Scope</dt><dd>Unchanged</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:L/A:N" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Incorrect Authorization">CWE-863</abbr> <span class="meta-s">Incorrect Authorization</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/nocodb/nocodb/security/advisories/GHSA-5vw3-3mvq-x566">GHSA-5vw3-3mvq-x566</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:L/<wbr>PR:L/<wbr>UI:N/<wbr>S:U/<wbr>C:N/<wbr>I:L/<wbr>A:N</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in nocodb</dt><dd class="meta-v"><a href="/advisories/ghsa-x3j3-372v-rxpp/">GHSA-x3j3-372v-rxpp</a> 4.3 · <a href="/advisories/ghsa-jcc2-3vff-7867/">GHSA-jcc2-3vff-7867</a> 6.5 · <a href="/advisories/ghsa-jmgj-cq6g-6hr2/">GHSA-jmgj-cq6g-6hr2</a> 2.7</dd></div></dl><div class="tl" role="group" aria-label="Disclosure timeline"><div class="tl-n"><b>2026-09-24</b><span>Reported privately</span></div><div class="tl-seg"><span>62 days</span></div><div class="tl-n"><b>2026-11-25</b><span>Published by the maintainer</span></div></div><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">nocodb</div><div class="vt-bar"><div class="vt-pre">Not listed as affected</div><div class="vt-bad"><b>2026.04.2</b><i>Affected</i><b>before 2026.10.2</b></div><div class="vt-fix">Fixed in <b>2026.10.2</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `nocodb` | other | >= 2026.04.2, < 2026.10.2 | 2026.10.2 |
{: .vh}

### Summary

Two view operations granted to base editors, setting column visibility in bulk and changing the logical operator of a filter group, were missing from the server-side check that stops editors from changing locked views, so an editor could change a view its owner had locked.

### Details

`acl.ts` grants editors filter, sort and view-column operations on the understanding that the ID-extraction middleware stops them on locked views and on other users' personal views. That gate, in `extract-ids.middleware.ts`, fires only for operations listed in `editorPersonalViewOnlyPermissions` (`extract-ids.helpers.ts`). `viewColumnsBulkSetVisibility` and `filterBulkLogicalOpUpdate` were not in that list, while their single-item counterparts were. Neither service checked the lock itself: `viewColumnsBulkSetVisibility` in `views.service.ts` updates each view column directly, and `filterBulkLogicalOpUpdate` in `filters.service.ts` loads the filters' view only to build webhook events. Both operations were therefore accepted on a locked view when called directly, without a batch. Both operations are now in `editorPersonalViewOnlyPermissions`, and the services that change a view's settings now check the lock themselves, on the view each change applies to. The share link operations, which editors may use on collaborative views, did not check the lock either, and a share update could overwrite other stored view settings such as row colouring. They now check the lock, and a share update changes only share settings.

The Enterprise AI assistant's tools that clear or set a grid view's grouping cleared it without checking the lock, so an editor could remove a locked view's grouping through them. Clearing a view's grouping now checks the lock before anything changes.

### Impact

An attacker needs an account with the Editor role on the base. They could show or hide columns and change how a filter group combines its conditions on a view its owner had locked, including a view published through a share link, which changes what that view presents. No record data beyond what an editor can already read, and share in a view of their own, was exposed.

### Credit

This issue was reported by [@sfwani](https://github.com/sfwani) and independently by [@rexpository](https://github.com/rexpository).

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-863</b> Incorrect Authorization</dd><dt>Affected</dt><dd>nocodb <b>2026.04.2 to before 2026.10.2</b></dd><dt>Fixed in</dt><dd><b>2026.10.2</b></dd><dt>Disclosure</dt><dd><b>2026-09-24</b> Reported privately<br><span class="fs-gap">62 days later</span><b>2026-11-25</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/nocodb/nocodb/security/advisories/GHSA-5vw3-3mvq-x566">GHSA-5vw3-3mvq-x566</a></dd><dt>Also in nocodb</dt><dd><a href="/advisories/ghsa-x3j3-372v-rxpp/">GHSA-x3j3-372v-rxpp</a> 4.3<br><a href="/advisories/ghsa-jcc2-3vff-7867/">GHSA-jcc2-3vff-7867</a> 6.5<br><a href="/advisories/ghsa-jmgj-cq6g-6hr2/">GHSA-jmgj-cq6g-6hr2</a> 2.7</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `nocodb` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-5vw3-3mvq-x566](https://github.com/nocodb/nocodb/security/advisories/GHSA-5vw3-3mvq-x566), published 2026-11-25.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="medium"><div class="sr-h"><span class="sr-num">4.3</span><span class="sr-sev">Medium</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-863</b> Incorrect Authorization</dd><dt>Affected</dt><dd>nocodb <b>2026.04.2 to before 2026.10.2</b></dd><dt>Fixed in</dt><dd><b>2026.10.2</b></dd><dt>Disclosure</dt><dd><b>2026-09-24</b> Reported privately<br><span class="fs-gap">62 days later</span><b>2026-11-25</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/nocodb/nocodb/security/advisories/GHSA-5vw3-3mvq-x566">GHSA-5vw3-3mvq-x566</a></dd><dt>Also in nocodb</dt><dd><a href="/advisories/ghsa-x3j3-372v-rxpp/">GHSA-x3j3-372v-rxpp</a> 4.3<br><a href="/advisories/ghsa-jcc2-3vff-7867/">GHSA-jcc2-3vff-7867</a> 6.5<br><a href="/advisories/ghsa-jmgj-cq6g-6hr2/">GHSA-jmgj-cq6g-6hr2</a> 2.7</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

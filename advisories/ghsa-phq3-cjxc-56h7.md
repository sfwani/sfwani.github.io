---
title: "GHSA-phq3-cjxc-56h7"
heading: "GHSA-phq3-cjxc-56h7"
role: "Singularity: symlinks in the staging directory let a container read and overwrite host files"
seo_title: "GHSA-phq3-cjxc-56h7: Singularity: symlinks in the staging directory let a container read and… - Sanaan Fayaz Wani"
ghsa_id: "GHSA-phq3-cjxc-56h7"
cve_id: ""
published_at: "2026-12-21"
permalink: /advisories/ghsa-phq3-cjxc-56h7/
layout: c2
description: "Singularity: symlinks in the staging directory let a container read and overwrite host files. harbor, High, CWE-59 Symlink following. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-phq3-cjxc-56h7.png
kicker_repo: "harbor-framework/harbor"
comments: false
last_modified_at: 2026-12-22T19:55:01+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="high" data-score="" data-sevword="High" data-short="Upgrade to 0.31.0">
  <h2 id="h-writeup" class="vh">GHSA-phq3-cjxc-56h7</h2>
  <div class="ah" data-sev="high"><div class="ah-score"><p class="ah-sev ah-sev--lg">High</p><p class="ah-of">No published CVSS score</p><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-12-10</b><span>Reported privately</span></li><li><span class="tlv-d">11 days later</span><b>2026-12-21</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v">If you run <b>harbor</b> <b>0.30.0 and earlier</b>, upgrade to <b>0.31.0</b> or later.</p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Improper Link Resolution Before File Access">CWE-59</abbr> <span class="meta-s">Improper Link Resolution Before File Access</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/harbor-framework/harbor/security/advisories/GHSA-phq3-cjxc-56h7">GHSA-phq3-cjxc-56h7</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i wide"><dt class="k-lab">Also in harbor</dt><dd class="meta-v"><a href="/advisories/ghsa-97w7-rfwc-w8vh/">GHSA-97w7-rfwc-w8vh</a>  · <a href="/advisories/ghsa-gqr9-vvw9-268m/">GHSA-gqr9-vvw9-268m</a>  · <a href="/advisories/ghsa-7rwq-c36m-x379/">GHSA-7rwq-c36m-x379</a> </dd></div></dl><div class="tl" role="group" aria-label="Disclosure timeline"><div class="tl-n"><b>2026-12-10</b><span>Reported privately</span></div><div class="tl-seg"><span>11 days</span></div><div class="tl-n"><b>2026-12-21</b><span>Published by the maintainer</span></div></div><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">harbor<span class="k-lab">pip</span></div><div class="vt-bar nolo"><div class="vt-bad"><b>No lower bound</b><i>Affected</i><b>0.30.0</b></div><div class="vt-fix">Fixed in <b>0.31.0</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `harbor` | pip | <= 0.30.0 | 0.31.0 |
{: .vh}

The Singularity environment moved files through a staging directory the container could write to, and followed symlinks there. A container could make Harbor read host files, including Harbor's own environment, or overwrite them.

Fixed in 0.31.0.

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-59</b> Improper Link Resolution Before File Access</dd><dt>Affected</dt><dd>harbor <b>0.30.0 and earlier</b></dd><dt>Fixed in</dt><dd><b>0.31.0</b></dd><dt>Disclosure</dt><dd><b>2026-12-10</b> Reported privately<br><span class="fs-gap">11 days later</span><b>2026-12-21</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/harbor-framework/harbor/security/advisories/GHSA-phq3-cjxc-56h7">GHSA-phq3-cjxc-56h7</a></dd><dt>Also in harbor</dt><dd><a href="/advisories/ghsa-97w7-rfwc-w8vh/">GHSA-97w7-rfwc-w8vh</a> <br><a href="/advisories/ghsa-gqr9-vvw9-268m/">GHSA-gqr9-vvw9-268m</a> <br><a href="/advisories/ghsa-7rwq-c36m-x379/">GHSA-7rwq-c36m-x379</a> </dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `harbor` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-phq3-cjxc-56h7](https://github.com/harbor-framework/harbor/security/advisories/GHSA-phq3-cjxc-56h7), published 2026-12-21.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="high"><dl class="fs"><dt>Weakness</dt><dd><b>CWE-59</b> Improper Link Resolution Before File Access</dd><dt>Affected</dt><dd>harbor <b>0.30.0 and earlier</b></dd><dt>Fixed in</dt><dd><b>0.31.0</b></dd><dt>Disclosure</dt><dd><b>2026-12-10</b> Reported privately<br><span class="fs-gap">11 days later</span><b>2026-12-21</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/harbor-framework/harbor/security/advisories/GHSA-phq3-cjxc-56h7">GHSA-phq3-cjxc-56h7</a></dd><dt>Also in harbor</dt><dd><a href="/advisories/ghsa-97w7-rfwc-w8vh/">GHSA-97w7-rfwc-w8vh</a> <br><a href="/advisories/ghsa-gqr9-vvw9-268m/">GHSA-gqr9-vvw9-268m</a> <br><a href="/advisories/ghsa-7rwq-c36m-x379/">GHSA-7rwq-c36m-x379</a> </dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

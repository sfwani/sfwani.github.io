---
title: "GHSA-f8ff-j5hq-jqc9"
heading: "GHSA-f8ff-j5hq-jqc9"
role: "Authenticated remote code execution via CYPHER / NATURAL_LANGUAGE search on the embedded Ladybug graph engine"
seo_title: "GHSA-f8ff-j5hq-jqc9: Authenticated remote code execution via CYPHER / NATURAL_LANGUAGE search on the… - Sanaan Fayaz Wani"
ghsa_id: "GHSA-f8ff-j5hq-jqc9"
cve_id: ""
published_at: "2026-12-05"
permalink: /advisories/ghsa-f8ff-j5hq-jqc9/
layout: c2
description: "Authenticated remote code execution via CYPHER / NATURAL_LANGUAGE search on the embedded Ladybug graph engine. cognee, CVSS 8.8 High, CWE-73 External file path control. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-f8ff-j5hq-jqc9.png
kicker_repo: "topoteretes/cognee"
comments: false
last_modified_at: 2026-12-10T07:12:42+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="high" data-score="8.8" data-sevword="High" data-short="Upgrade to 1.6.5">
  <h2 id="h-writeup" class="vh">GHSA-f8ff-j5hq-jqc9</h2>
  <div class="ah" data-sev="high"><div class="ah-score"><p class="ah-num">8.8</p><p class="ah-sev">High</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:88%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-12-05</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v">If you run <b>cognee</b> <b>1.6.4 and earlier</b>, upgrade to <b>1.6.5</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>a low-privilege account</em> and no user interaction, can <em>read and change sensitive data and make it unavailable</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>Low</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>High</dd></div><div class="bx-c"><dt>Integrity</dt><dd>High</dd></div><div class="bx-c"><dt>Availability</dt><dd>High</dd></div><div class="bx-c"><dt>Scope</dt><dd>Unchanged</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="External Control of File Name or Path">CWE-73</abbr>, <abbr title="Improper Control of Generation of Code">CWE-94</abbr>, <abbr title="Missing Authorization">CWE-862</abbr> <span class="meta-s">External Control of File Name or Path · Improper Control of Generation of Code · Missing Authorization</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/topoteretes/cognee/security/advisories/GHSA-f8ff-j5hq-jqc9">GHSA-f8ff-j5hq-jqc9</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:L/<wbr>PR:L/<wbr>UI:N/<wbr>S:U/<wbr>C:H/<wbr>I:H/<wbr>A:H</span></dd></div></dl><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">cognee<span class="k-lab">pip</span></div><div class="vt-bar nolo"><div class="vt-bad"><b>No lower bound</b><i>Affected</i><b>1.6.4</b></div><div class="vt-fix">Fixed in <b>1.6.5</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `cognee` | pip | <= 1.6.4 | 1.6.5 |
{: .vh}

## Summary

Before cognee 1.6.5, the `CYPHER` and `NATURAL_LANGUAGE` search types were enabled by default. `POST /api/v1/search` (and the SDK's `search()` / `recall()` with an explicit `query_type`) passed the caller's Cypher string verbatim to the graph engine. The default engine, Ladybug (Kuzu), is embedded in the API server process and its query language includes host file I/O (`LOAD FROM`, `COPY ... TO`) and native extension loading. An authenticated user with read access to any dataset, including a dataset they created themselves, could therefore read and write files on the server host and load native code into the API process: an authenticated remote code execution.

The only guard was the `ALLOW_CYPHER_QUERY` setting, which defaulted to enabled; no role, superuser or per-dataset write permission was checked, and the per-dataset graph isolation does not apply because the clauses act on the host filesystem, not on graph data.

## Affected versions

- `cognee` <= 1.6.4 in the default configuration (`GRAPH_DATABASE_PROVIDER=ladybug`, `ALLOW_CYPHER_QUERY` unset).
- Patched in 1.6.5.

Deployments that set `ALLOW_CYPHER_QUERY=false` were not affected.

## Impact

- Arbitrary host file read.
- Host file write through `COPY ... TO`.
- Native code execution in the API server process by loading an attacker-supplied extension library, as demonstrated in the reporter's proof of concept against 1.6.3.

CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H (8.8, High). The privilege required is an ordinary account with read access to one dataset. Code runs with the API server process's own authority, so Scope is Unchanged.

Before 1.6.5 the flag was documented as a feature toggle ("disable this to limit users to higher-level semantic search"), with no indication that leaving the default on exposed the host; the security wording arrived with the fix.

## Root cause

`cognee/modules/retrieval/cypher_search_retriever.py` ran `graph_engine.query(query)` on the raw caller string, and `get_search_type_retriever_instance` admitted the `CYPHER` and `NATURAL_LANGUAGE` search types unless `ALLOW_CYPHER_QUERY` was explicitly `"false"`. The search authorization layer only verified read permission on the targeted dataset.

## Fix

cognee 1.6.5 (PR #5844) makes both search types opt-in:

- `ALLOW_CYPHER_QUERY` defaults to false; only `true`, `1` or `yes` enables it.
- A request for either search type while disabled is rejected with HTTP 400 (`UnsupportedSearchTypeError`) and logged.
- 1.6.6 additionally keeps `recall()`'s automatic routing from ever selecting a Cypher type; they are reachable only through an explicit `query_type`.

With the flag enabled, raw Cypher still runs with the full capabilities of the graph engine. The documentation now states that this must only be turned on when every user of the deployment is trusted.

## Workarounds

On versions before 1.6.5, set `ALLOW_CYPHER_QUERY=false` in the server environment. Alternatively, run the API with a non-embedded graph backend and a database user without file-system privileges, which removes the file I/O and extension clauses but not the ability to run arbitrary graph queries.

## References

- Fix: https://github.com/topoteretes/cognee/pull/5844
- Routing hardening in 1.6.6: https://github.com/topoteretes/cognee/pull/6283

## Credits

Reported independently by Nelson Spence (Project Navi, @Fieldnote-Echo) to security@cognee.ai with a PGP-signed disclosure package against 1.6.3, and by Sanaan Fayaz Wani (@sfwani) through GitHub private vulnerability reporting.

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-73</b> External Control of File Name or Path<br><b>CWE-94</b> Improper Control of Generation of Code<br><b>CWE-862</b> Missing Authorization</dd><dt>Affected</dt><dd>cognee <b>1.6.4 and earlier</b></dd><dt>Fixed in</dt><dd><b>1.6.5</b></dd><dt>Disclosure</dt><dd><b>2026-12-05</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/topoteretes/cognee/security/advisories/GHSA-f8ff-j5hq-jqc9">GHSA-f8ff-j5hq-jqc9</a></dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `cognee` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-f8ff-j5hq-jqc9](https://github.com/topoteretes/cognee/security/advisories/GHSA-f8ff-j5hq-jqc9), published 2026-12-05.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="high"><div class="sr-h"><span class="sr-num">8.8</span><span class="sr-sev">High</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-73</b> External Control of File Name or Path<br><b>CWE-94</b> Improper Control of Generation of Code<br><b>CWE-862</b> Missing Authorization</dd><dt>Affected</dt><dd>cognee <b>1.6.4 and earlier</b></dd><dt>Fixed in</dt><dd><b>1.6.5</b></dd><dt>Disclosure</dt><dd><b>2026-12-05</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/topoteretes/cognee/security/advisories/GHSA-f8ff-j5hq-jqc9">GHSA-f8ff-j5hq-jqc9</a></dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

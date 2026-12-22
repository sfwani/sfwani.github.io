---
title: "GHSA-x8p8-gv9p-p4mw"
heading: "GHSA-x8p8-gv9p-p4mw"
role: "Remote code execution on the API server via client-supplied request environment variables (KUBECONFIG exec credential plugin)"
seo_title: "GHSA-x8p8-gv9p-p4mw: Remote code execution on the API server via client-supplied request environment… - Sanaan Fayaz Wani"
ghsa_id: "GHSA-x8p8-gv9p-p4mw"
cve_id: ""
published_at: "2026-12-21"
permalink: /advisories/ghsa-x8p8-gv9p-p4mw/
layout: c2
description: "Remote code execution on the API server via client-supplied request environment variables (KUBECONFIG exec credential plugin). skypilot, CVSS 8.8 High, CWE-15 External configuration control. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-x8p8-gv9p-p4mw.png
kicker_repo: "skypilot-org/skypilot"
comments: false
last_modified_at: 2026-12-22T19:55:01+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="high" data-score="8.8" data-sevword="High" data-short="Fix differs by range">
  <h2 id="h-writeup" class="vh">GHSA-x8p8-gv9p-p4mw</h2>
  <div class="ah" data-sev="high"><div class="ah-score"><p class="ah-num">8.8</p><p class="ah-sev">High</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:88%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-10-22</b><span>Reported privately</span></li><li><span class="tlv-d">60 days later</span><b>2026-12-21</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v multi">If you run <b>skypilot</b> <b>0.9.0 to before 0.14.2</b>, upgrade to <b>0.14.2</b> or later.<br>If you run <b>skypilot-nightly</b> <b>before 1.0.0.dev20261028</b>, upgrade to <b>1.0.0.dev20261028</b> or later.</p></div><p class="ts"><em>Anyone who can reach it over the network</em>, with <em>a low-privilege account</em> and no user interaction, can <em>read and change sensitive data and make it unavailable</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Network</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>Low</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>High</dd></div><div class="bx-c"><dt>Integrity</dt><dd>High</dd></div><div class="bx-c"><dt>Availability</dt><dd>High</dd></div><div class="bx-c"><dt>Scope</dt><dd>Unchanged</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="External Control of System or Configuration Setting">CWE-15</abbr>, <abbr title="Improper Control of Generation of Code">CWE-94</abbr>, <abbr title="Improper Access Control">CWE-284</abbr> <span class="meta-s">External Control of System or Configuration Setting · Improper Control of Generation of Code · Improper Access Control</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/skypilot-org/skypilot/security/advisories/GHSA-x8p8-gv9p-p4mw">GHSA-x8p8-gv9p-p4mw</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:N/<wbr>AC:L/<wbr>PR:L/<wbr>UI:N/<wbr>S:U/<wbr>C:H/<wbr>I:H/<wbr>A:H</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in skypilot</dt><dd class="meta-v"><a href="/advisories/ghsa-wvhh-j8v9-82p8/">GHSA-wvhh-j8v9-82p8</a> 8.3 · <a href="/advisories/ghsa-pc25-mw6j-g6gg/">GHSA-pc25-mw6j-g6gg</a> 8.8 · <a href="/advisories/ghsa-v39p-35qf-mwm4/">GHSA-v39p-35qf-mwm4</a> 8.8 · <a href="/advisories/ghsa-jm7x-wgc3-gfv3/">GHSA-jm7x-wgc3-gfv3</a> 8.8 · <a href="/advisories/ghsa-gp9p-w5q7-vx83/">GHSA-gp9p-w5q7-vx83</a> 6.5</dd></div></dl><div class="tl" role="group" aria-label="Disclosure timeline"><div class="tl-n"><b>2026-10-22</b><span>Reported privately</span></div><div class="tl-seg"><span>60 days</span></div><div class="tl-n"><b>2026-12-21</b><span>Published by the maintainer</span></div></div><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">skypilot<span class="k-lab">pip</span></div><div class="vt-bar"><div class="vt-pre">Not listed as affected</div><div class="vt-bad"><b>0.9.0</b><i>Affected</i><b>before 0.14.2</b></div><div class="vt-fix">Fixed in <b>0.14.2</b></div></div></div><div class="vt" aria-hidden="true"><div class="vt-pkg">skypilot-nightly<span class="k-lab">pip</span></div><div class="vt-bar nolo"><div class="vt-bad"><b>No lower bound</b><i>Affected</i><b>before 1.0.0.dev20261028</b></div><div class="vt-fix">Fixed in <b>1.0.0.dev20261028</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `skypilot` | pip | >= 0.9.0, < 0.14.2 | 0.14.2 |
| `skypilot-nightly` | pip | < 1.0.0.dev20261028 | 1.0.0.dev20261028 |
{: .vh}

## Summary
The SkyPilot API server merges client-supplied `env_vars` from the request body into its own process environment using a 4-key denylist. Security-relevant variables such as `KUBECONFIG`, `SKYPILOT_CONFIG` and `LD_PRELOAD` are not stripped. A caller uploads a Kubernetes config whose `users[].user.exec` credential plugin runs an arbitrary command (via the self-service `/upload` endpoint, which writes into a path the caller controls), then issues any ordinary request with `env_vars.KUBECONFIG` pointing at it. When the server builds a Kubernetes client, the exec plugin runs the attacker command as the API server process (root in the shipped image), on the shared control-plane host. This yields full control-plane compromise: the attacker reads the server state database containing every user's bcrypt password hash and all service-account token records, plus the pod's mounted cloud and Kubernetes credentials.

It is reachable by any lowest-privilege `user`-role account. A server running without authentication accepts the same requests from any caller.

## Patches
Fixed in 0.14.2. A request from a non-loopback client may set only an allowlist of identity and logging variables; credential and config overrides such as `KUBECONFIG` and `SKYPILOT_CONFIG` are ignored.

## Workarounds
Run the API server with per-user authentication and give accounts only to trusted users. Do not expose a server without authentication.

## Affected
Versions `>= 0.9.0, < 0.14.2`. Fixed in 0.14.2. `sky/server/requests/executor.py`.

## Steps to Reproduce

Upload a Kubernetes config whose `users[].user.exec` credential plugin runs a command, using `POST /upload` (it writes under the caller's client directory). Then send any request that goes through `override_request_env_and_config` (for example `POST /check` for Kubernetes) with `env_vars.KUBECONFIG` pointing at that file. The exec plugin runs as the API server process. The reporter confirmed this on a server without authentication and with a `user`-role account, and read the server state database (user password hashes, service account token records) from the second.

## Root cause
`sky/server/requests/executor.py`, `override_request_env_and_config` (lines 712 to 743): the request body `env_vars` dict is stripped of only `ENV_VAR_DB_CONNECTION_URI`, `ENV_VAR_AUTH_DB_TIMEOUT_SECONDS`, the in-cluster context name, and any `SKYPILOT_SERVER_`-prefixed key, then applied wholesale:
```python
os.environ.update(request_body.env_vars)   # line 743
```
`KUBECONFIG`, `SKYPILOT_CONFIG`, `SKYPILOT_GLOBAL_CONFIG`, `SKYPILOT_PROJECT_CONFIG` and process-loader variables (`LD_PRELOAD`, `PATH`) are not in the denylist. The client-side SDK only forwards `KUBECONFIG` for a local server (`sky/server/requests/payloads.py`), but `RequestBody.env_vars` is a free `Dict[str, str]`, so a raw HTTP request sets it directly and the server never re-strips it. When Kubernetes is subsequently queried, the Python client executes the `exec` credential plugin named by `KUBECONFIG`.

The `/upload` and `/check` routes are not in `_DEFAULT_USER_BLOCKLIST` (`sky/users/rbac.py`), so the lowest `user` role reaches both. Without authentication no auth middleware is registered, `BearerTokenMiddleware` passes through, `RBACMiddleware` returns early when `auth_user is None`, and `executor.py:749` takes the caller-supplied `SKYPILOT_USER_ID`, so the chain needs no account at all.

## Impact
Arbitrary code execution as the API server process (root in the shipped image) on the shared control-plane host, leading to theft of every user's password hash and service-account tokens and of the server's cloud and Kubernetes credentials. This is a complete multi-tenant compromise of the SkyPilot deployment and the infrastructure it manages.

## Suggested fix
Apply an allowlist, not a denylist, to request `env_vars`. Only a small set of known-safe task variables should be accepted from the request body; everything else (any `KUBECONFIG`, `SKYPILOT_CONFIG*`, `LD_*`, `PATH`, and anything not explicitly listed) must be dropped before `os.environ.update`. Never derive the worker identity from `env_vars` when an authenticated user is present; require authentication for `/upload` and `/check` in all deployment modes.

## CVSS and CWE
`CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` = 8.8 High. Scored for a deployment with per-user authentication, where any `user`-role account can reach it. Scope is Unchanged: the API server is already authorized to use its cloud and Kubernetes credentials, so taking it over does not cross into another authority (CVSS 3.1 User Guide, section 3.5, example 10).
CWE-94 (Code Injection); contributing CWE-284 (Improper Access Control).

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-15</b> External Control of System or Configuration Setting<br><b>CWE-94</b> Improper Control of Generation of Code<br><b>CWE-284</b> Improper Access Control</dd><dt>Affected</dt><dd><span class="fs-v">skypilot <b>0.9.0 to before 0.14.2</b><span class="fs-gap">fixed in 0.14.2</span></span><span class="fs-v">skypilot-nightly <b>before 1.0.0.dev20261028</b><span class="fs-gap">fixed in 1.0.0.dev20261028</span></span></dd><dt>Disclosure</dt><dd><b>2026-10-22</b> Reported privately<br><span class="fs-gap">60 days later</span><b>2026-12-21</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/skypilot-org/skypilot/security/advisories/GHSA-x8p8-gv9p-p4mw">GHSA-x8p8-gv9p-p4mw</a></dd><dt>Also in skypilot</dt><dd><a href="/advisories/ghsa-wvhh-j8v9-82p8/">GHSA-wvhh-j8v9-82p8</a> 8.3<br><a href="/advisories/ghsa-pc25-mw6j-g6gg/">GHSA-pc25-mw6j-g6gg</a> 8.8<br><a href="/advisories/ghsa-v39p-35qf-mwm4/">GHSA-v39p-35qf-mwm4</a> 8.8<br><a href="/advisories/ghsa-jm7x-wgc3-gfv3/">GHSA-jm7x-wgc3-gfv3</a> 8.8<br><a href="/advisories/ghsa-gp9p-w5q7-vx83/">GHSA-gp9p-w5q7-vx83</a> 6.5</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `skypilot` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-x8p8-gv9p-p4mw](https://github.com/skypilot-org/skypilot/security/advisories/GHSA-x8p8-gv9p-p4mw), published 2026-12-21.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="high"><div class="sr-h"><span class="sr-num">8.8</span><span class="sr-sev">High</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-15</b> External Control of System or Configuration Setting<br><b>CWE-94</b> Improper Control of Generation of Code<br><b>CWE-284</b> Improper Access Control</dd><dt>Affected</dt><dd><span class="fs-v">skypilot <b>0.9.0 to before 0.14.2</b><span class="fs-gap">fixed in 0.14.2</span></span><span class="fs-v">skypilot-nightly <b>before 1.0.0.dev20261028</b><span class="fs-gap">fixed in 1.0.0.dev20261028</span></span></dd><dt>Disclosure</dt><dd><b>2026-10-22</b> Reported privately<br><span class="fs-gap">60 days later</span><b>2026-12-21</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/skypilot-org/skypilot/security/advisories/GHSA-x8p8-gv9p-p4mw">GHSA-x8p8-gv9p-p4mw</a></dd><dt>Also in skypilot</dt><dd><a href="/advisories/ghsa-wvhh-j8v9-82p8/">GHSA-wvhh-j8v9-82p8</a> 8.3<br><a href="/advisories/ghsa-pc25-mw6j-g6gg/">GHSA-pc25-mw6j-g6gg</a> 8.8<br><a href="/advisories/ghsa-v39p-35qf-mwm4/">GHSA-v39p-35qf-mwm4</a> 8.8<br><a href="/advisories/ghsa-jm7x-wgc3-gfv3/">GHSA-jm7x-wgc3-gfv3</a> 8.8<br><a href="/advisories/ghsa-gp9p-w5q7-vx83/">GHSA-gp9p-w5q7-vx83</a> 6.5</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

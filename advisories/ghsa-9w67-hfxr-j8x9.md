---
title: "GHSA-9w67-hfxr-j8x9"
heading: "GHSA-9w67-hfxr-j8x9"
role: "JWT Token Expiration Ignored Allows Indefinite Session Persistence via Stolen Tokens"
seo_title: "GHSA-9w67-hfxr-j8x9: JWT Token Expiration Ignored Allows Indefinite Session Persistence via Stolen… - Sanaan Fayaz Wani"
ghsa_id: "GHSA-9w67-hfxr-j8x9"
cve_id: ""
published_at: "2026-11-09"
permalink: /advisories/ghsa-9w67-hfxr-j8x9/
layout: c2
description: "JWT Token Expiration Ignored Allows Indefinite Session Persistence via Stolen Tokens. tooljet, CVSS 5.9 Medium, CWE-613 Session expiration. Writeup by Sanaan Fayaz Wani, the credited reporter."
image: /assets/img/og/ghsa-9w67-hfxr-j8x9.png
kicker_repo: "ToolJet/ToolJet"
comments: false
last_modified_at: 2026-12-10T07:12:42+00:00
---
<section class="sec g" id="writeup" aria-labelledby="h-writeup" data-sev="medium" data-score="5.9" data-sevword="Medium" data-short="Upgrade to 3.21.96-LTS">
  <h2 id="h-writeup" class="vh">GHSA-9w67-hfxr-j8x9</h2>
  <div class="ah" data-sev="medium"><div class="ah-score"><p class="ah-num">5.9</p><p class="ah-sev">Medium</p><p class="ah-of">CVSS 3.1 base</p><div class="ah-meter" aria-hidden="true"><i style="width:59%"></i></div><ol class="tlv" aria-label="Disclosure timeline"><li><b>2026-05-22</b><span>Reported privately</span></li><li><span class="tlv-d">171 days later</span><b>2026-11-09</b><span>Published by the maintainer</span></li></ol></div><div class="act"><p class="act-k">What to do</p><p class="act-v">If you run <b>tooljet</b> <b>3.21.35 and earlier</b>, upgrade to <b>3.21.96-LTS</b> or later.</p></div><p class="ts"><em>Someone with local access</em>, with <em>no account</em> and no user interaction, can <em>read and change some data and degrade its availability</em>.<span class="ts-src">Read from the CVSS 3.1 vector</span></p><div class="bx" style="--n:4"><div class="bx-head"><span class="k-lab">CVSS 3.1 metrics</span></div><div class="bx-row"><p class="bx-g">To exploit it</p><dl class="bx-grid"><div class="bx-c"><dt>Attack vector</dt><dd>Local</dd></div><div class="bx-c"><dt>Attack complexity</dt><dd>Low</dd></div><div class="bx-c"><dt>Privileges required</dt><dd>None</dd></div><div class="bx-c"><dt>User interaction</dt><dd>None</dd></div></dl></div><div class="bx-row"><p class="bx-g">What it gets</p><dl class="bx-grid"><div class="bx-c"><dt>Confidentiality</dt><dd>Low</dd></div><div class="bx-c"><dt>Integrity</dt><dd>Low</dd></div><div class="bx-c"><dt>Availability</dt><dd>Low</dd></div><div class="bx-c"><dt>Scope</dt><dd>Unchanged</dd></div></dl></div><p class="bx-foot"><a href="https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L" rel="noopener">Open this vector in the FIRST calculator &#8599;</a></p></div><dl class="meta"><div class="meta-i wide"><dt class="k-lab">Weakness</dt><dd class="meta-v"><abbr title="Insufficient Session Expiration">CWE-613</abbr> <span class="meta-s">Insufficient Session Expiration</span></dd></div><div class="meta-i"><dt class="k-lab">Advisory</dt><dd class="meta-v"><a href="https://github.com/ToolJet/ToolJet/security/advisories/GHSA-9w67-hfxr-j8x9">GHSA-9w67-hfxr-j8x9</a></dd></div><div class="meta-i"><dt class="k-lab">CVE</dt><dd class="meta-v">not assigned</dd></div><div class="meta-i"><dt class="k-lab">Vector</dt><dd class="meta-v"><span class="vec">CVSS:3.1/<wbr>AV:L/<wbr>AC:L/<wbr>PR:N/<wbr>UI:N/<wbr>S:U/<wbr>C:L/<wbr>I:L/<wbr>A:L</span></dd></div><div class="meta-i wide"><dt class="k-lab">Also in ToolJet</dt><dd class="meta-v"><a href="/advisories/ghsa-vx6g-wggx-mwwv/">GHSA-vx6g-wggx-mwwv</a> 6.5</dd></div></dl><div class="tl" role="group" aria-label="Disclosure timeline"><div class="tl-n"><b>2026-05-22</b><span>Reported privately</span></div><div class="tl-seg"><span>171 days</span></div><div class="tl-n"><b>2026-11-09</b><span>Published by the maintainer</span></div></div><p class="ah-note">This page reproduces the published advisory for this finding. The advisory of record is linked above.</p></div>
  <div class="col-body prose" markdown="1">

### Affected versions

<div class="vts"><div class="vt" aria-hidden="true"><div class="vt-pkg">tooljet<span class="k-lab">npm</span></div><div class="vt-bar nolo"><div class="vt-bad"><b>No lower bound</b><i>Affected</i><b>3.21.35</b></div><div class="vt-fix">Fixed in <b>3.21.96-LTS</b></div></div></div></div>

| Package | Ecosystem | Vulnerable | Fixed in |
|:--|:--|:--|:--|
| `tooljet` | npm | <= 3.21.35 | >= 3.21.96-LTS |
{: .vh}

## Summary

The JWT authentication strategy sets `ignoreExpiration: true` in the passport-jwt configuration, meaning JWT tokens are never validated for expiration. While server-side session validation provides partial mitigation, sessions are automatically extended on every authenticated request, and the auth cookie has a 2-year `maxAge`. This means stolen or leaked JWT tokens remain valid effectively indefinitely as long as any party uses them periodically.

## Affected Component

`server/src/modules/session/jwt/jwt.strategy.ts` line 32

## Steps to Reproduce

1. Deploy ToolJet and create a user account
2. Log in and capture the `tj_auth_token` JWT from cookies
3. Decode the JWT and note the `exp` claim
4. Wait until after the `exp` time has passed
5. Use the token to make an API request:
```bash
curl http://TOOLJET_HOST/api/apps \
  -H 'Cookie: tj_auth_token=STOLEN_JWT_TOKEN' \
  -H 'tj-workspace-id: WORKSPACE_UUID'
```
6. The request succeeds despite the token being expired, because `ignoreExpiration: true` skips the expiration check

## Standalone Verification

```javascript
// jwt.strategy.ts line 24-35 shows:
super({
    jwtFromRequest: (request) => {
        if (request.headers['tj_auth_token']) return request.headers['tj_auth_token'];
        return request.cookies['tj_auth_token'];
    },
    ignoreExpiration: true,  // <-- Tokens never expire
    secretOrKey: configService.get('SECRET_KEY_BASE'),
    passReqToCallback: true,
});

// Session validation (util.service.ts line 551) checks session.expiry,
// but immediately extends it on every request (line 555):
// session.expiry = this.getSessionExpiry();
// So active sessions never truly expire.

// Cookie maxAge is set to 2 years (util.service.ts line 134):
// maxAge: 1000 * 60 * 60 * 24 * 365 * 2
```

## Root Cause

1. `jwt.strategy.ts` line 32: `ignoreExpiration: true` disables JWT-level expiration validation
2. `util.service.ts` line 555: Session expiry is extended on every request via `session.expiry = this.getSessionExpiry()`
3. `util.service.ts` line 134: Cookie `maxAge` set to 2 years (1000 * 60 * 60 * 24 * 365 * 2)
4. No token rotation or refresh mechanism exists

## Impact

Any JWT token leaked through XSS, log files, HTTP referer headers, SSRF responses, or other vectors provides persistent access to the victim's account. The combination of `ignoreExpiration: true`, auto-extending sessions, and 2-year cookie lifetime means a single token leak grants access for the lifetime of the account unless the user explicitly logs out (deleting the session record).

## Suggested Fix

1. Set `ignoreExpiration: false` in the JWT strategy
2. Use short-lived JWTs (15-30 minutes) with a refresh token mechanism
3. Do not auto-extend session expiry on every request; use a fixed session lifetime
4. Reduce cookie maxAge to match the intended session duration

<section class="fs-inline" aria-labelledby="h-record"><h2 id="h-record" class="no-idx">The record</h2><dl class="fs"><dt>Weakness</dt><dd><b>CWE-613</b> Insufficient Session Expiration</dd><dt>Affected</dt><dd>tooljet <b>3.21.35 and earlier</b></dd><dt>Fixed in</dt><dd><b>3.21.96-LTS</b></dd><dt>Disclosure</dt><dd><b>2026-05-22</b> Reported privately<br><span class="fs-gap">171 days later</span><b>2026-11-09</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/ToolJet/ToolJet/security/advisories/GHSA-9w67-hfxr-j8x9">GHSA-9w67-hfxr-j8x9</a></dd><dt>Also in ToolJet</dt><dd><a href="/advisories/ghsa-vx6g-wggx-mwwv/">GHSA-vx6g-wggx-mwwv</a> 6.5</dd></dl></section>

## About this writeup

Sanaan Fayaz Wani (GitHub [`sfwani`](https://github.com/sfwani)) reported this vulnerability to the `tooljet` maintainers under coordinated disclosure and is credited as a reporter in [GHSA-9w67-hfxr-j8x9](https://github.com/ToolJet/ToolJet/security/advisories/GHSA-9w67-hfxr-j8x9), published 2026-11-09.

All published findings: [advisory index](/advisories/).


  </div>
  <aside class="srail" aria-label="Fact sheet" data-sev="medium"><div class="sr-h"><span class="sr-num">5.9</span><span class="sr-sev">Medium</span></div><p class="sr-src">CVSS 3.1 base</p><dl class="fs"><dt>Weakness</dt><dd><b>CWE-613</b> Insufficient Session Expiration</dd><dt>Affected</dt><dd>tooljet <b>3.21.35 and earlier</b></dd><dt>Fixed in</dt><dd><b>3.21.96-LTS</b></dd><dt>Disclosure</dt><dd><b>2026-05-22</b> Reported privately<br><span class="fs-gap">171 days later</span><b>2026-11-09</b> Published</dd><dt>Advisory</dt><dd><a href="https://github.com/ToolJet/ToolJet/security/advisories/GHSA-9w67-hfxr-j8x9">GHSA-9w67-hfxr-j8x9</a></dd><dt>Also in ToolJet</dt><dd><a href="/advisories/ghsa-vx6g-wggx-mwwv/">GHSA-vx6g-wggx-mwwv</a> 6.5</dd></dl><a class="sr-top" href="#top">Back to top</a></aside>
</section>

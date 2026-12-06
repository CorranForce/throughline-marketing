# Code review 2026-12-06

## Summary

This repo is the Throughline Marketing website. It serves a landing page, a consult lead form, a blog, and legal pages.

The stack is TanStack Start on React 19, Vite, and Tailwind. Leads are written to Supabase from a server function. GA4 loads only after consent. Production is a Bun server or a Vercel Build Output bundle.

Reviewed commit `ec4f035ab1262661a9118a3895763cafff4a303c` on `main` (2026-09-05, AEO pass on cycle-1 posts).

Severity counts: 2 critical, 4 high, 5 medium, 4 low.

`bun audit` reports 24 vulnerabilities (3 critical, 15 high, 5 moderate, 1 low). `npm audit` could not run because there is no package-lock.json. No committed secret values were found. The GA4 measurement id in `src/lib/analytics.ts` is a public identifier, not a credential.

## Prior review

`fix.md` on branch `cursor/add-fix-md-801b` (commit `2c0ec04`, 2026-11-24, open PR 9) is the late-November audit. It is not merged. The timestamp is 2026-11-24 00:15 UTC, which is the Nov 23 report named in this request.

- Critical, locked TanStack Start XSS: still open. `bun.lock` still resolves `@tanstack/react-start` to 1.168.26 and `@tanstack/start-server-core` to 1.169.15. `bun audit` confirms GHSA-qx66-fv34-fjm8.
- High, HTML injected in the blog: still open. No sanitizer and no test were added.
- Medium, no CI, no LICENSE, no package-lock, package name `team-site-template`: still open. `bun.lock` is present. `npm audit` still cannot run.
- Low, README and gitignore exist, and main should be protected once CI exists: still open. There is still no CI. Branch protection was not changed.
- Committed secrets: still none.

New since that report: the seroval advisory, the lead-intake bypass, the privacy mismatch, the double conversion event, the deploy env mismatch, missing response headers, consent and font gaps, schema kept outside the repo, and the remaining audit findings.

## Findings

| Severity | Location | Issue | Fix |
| --- | --- | --- | --- |
| Critical | bun.lock:237 and bun.lock:261. Live call at src/lib/leads.ts:190 | Unauthenticated reflected XSS in TanStack Start server-function responses. GHSA-qx66-fv34-fjm8, CVE-2026-102989. Locked `@tanstack/react-start` 1.168.26 is below 1.168.60. Locked `@tanstack/start-server-core` 1.169.15 is below 1.169.39. `submitLead` is a public POST server function, so the vulnerable response path is in use. A visitor who opens a crafted server-function URL can run script on this origin. The same lockfile pins h3 2.0.1-rc.20 at bun.lock:335. Also flagged by White-Hat. | Upgrade `@tanstack/react-start` to 1.168.60 or later and `@tanstack/start-server-core` to 1.169.39 or later. Refresh the lockfile, rebuild, and redeploy. Confirm the new tree is off the h3 release candidate. |
| Critical | bun.lock:411 | `seroval` 1.5.4 sits on the server-function decode path through start-server-core and router-core. `bun audit` rates GHSA-p6vx-979v-rg4c critical below 1.6.2. Further highs in the same library run through 1.6.7 (GHSA-jp82-f5mq-hwhp, GHSA-97r2-qh9m-474h, GHSA-wp97-x4hv-qvhp, GHSA-7rv5-mrxv-xcr9). A server-function request is unauthenticated input into that decoder. Impact is denial of service and unsafe decode behavior. Also flagged by White-Hat. | Upgrade `seroval` above 1.6.7 by moving the TanStack packages until the lockfile resolves a clean version. Rebuild and redeploy. Do not treat the XSS bump as done until `bun audit` no longer lists seroval. |
| High | src/lib/leads.ts:88, src/lib/leads.ts:124, src/lib/leads.ts:175, src/lib/leads.ts:191, src/lib/leads.ts:218, src/lib/leads.ts:231, src/lib/leads.ts:245, src/lib/leads.ts:263, src/lib/leads.ts:271, src/db.ts:33 | Lead intake trusts the client. `startedAt` comes from the caller, so the three-second bot check is optional. The rate limit uses the first `x-forwarded-for` value and is skipped when no IP is found. The count query and the duplicate lookup fail open on any database error. The duplicate check is a read followed by an insert, and this repo has no unique constraint. Client UTM strings are stored with no length cap. The validator is a cast, so a bad body throws. Spam responses return a new id that is not the row written at line 139. The IP hash is unsalted SHA-256, which is reversible for IPv4. Inserts use the service-role key, which bypasses RLS. Also flagged by White-Hat. | Read the client IP only from the header your host appends. Cap every string, including UTMs. Validate the body with a schema. Fail closed when the database errors. Add a unique index on email. HMAC the IP with a server secret. Return the inserted id or none. |
| High | src/components/blog.tsx:121 and src/lib/posts.ts:130 | Post paragraphs are injected as HTML. `renderInline` escapes quotes and brackets, then writes the link URL into `href`. It does not allowlist the scheme. A post link with a scriptable scheme becomes stored XSS for every reader. Files under `content/` do not contain such a link today. There is no test. Also flagged by White-Hat. | Allow only `https`, `http`, `mailto`, and same-site paths that start with a single slash. Render anything else as text. Add a test that rejects scriptable schemes and event-handler attributes. |
| High | src/routes/privacy.tsx:21 and src/routes/privacy.tsx:83. Writes are in src/db.ts:32 and src/lib/leads.ts:145 | The published policy says enquiry data lives in Neon and that the form has not shipped. The app writes to Supabase and the form is live. The policy says the form collects name, email, company, and message, and nothing else. The insert also stores an IP hash, referrer, path, and UTMs. | Name Supabase, state the region, and list the IP hash, referrer, and UTM fields. Remove the not-yet-shipped wording. Bump the policy date when you publish the correction. |
| High | src/components/enquiry-form.tsx:140 and src/components/enquiry-form.tsx:158 | `form_submit` is the conversion event. The client fires it before the server answers, then fires it again when status is pending. Rejected and failed submits still count. The second event sends `lead_id` to GA4. That id joins to the person, which the privacy page says never happens. | Fire `form_submit` only after the server returns pending. Use a different name for the attempt. Do not send `lead_id` to GA4. |
| Medium | go-live.sh:46 and src/db.ts:32 | The go-live script forwards `DATABASE_URL` to Vercel. The app reads `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`. A deploy through this script never connects Supabase. Leads then take the email fallback while the operator can believe the database is live. | Pass the two Supabase variables as server-side env. Stop passing `DATABASE_URL`. No code reads it. |
| Medium | serve.ts:42 and build-vercel.sh:36 | The Bun fetch handler and the Vercel route config set no content security policy, no `X-Content-Type-Options`, no `Referrer-Policy`, and no frame policy. The HTML sink and the Start XSS have no browser backstop. | Set those headers on static and SSR responses, and add a headers route in the Vercel config. Prefer a strict script-src. Retest GA4 after Accept. |
| Medium | src/components/consent-banner.tsx:19, src/lib/consent.tsx:83, src/routes/__root.tsx:52 | After a choice the banner renders nothing, and no control calls `clearConsent`. The privacy page says the banner is how a visitor withdraws consent. Google Fonts load from the document head for every visitor, so the browser contacts Google before a choice. | Add a footer control that clears the stored choice and stops analytics. Self-host Inter. |
| Medium | package.json:2. No `.github` workflows, no LICENSE, no tests | Nothing builds or audits pull requests. The package is still named `team-site-template`. There is no license file. This pass ran `bun audit` and it fails. Also flagged by White-Hat. | Add a workflow for `bun install`, `bun run build`, and `bun audit`. Rename the package. Add a LICENSE (all rights reserved is fine if you say so). Require review on main after that check exists. |
| Medium | src/db.ts:7 and SITE.md:78. Vite at bun.lock:443 and vite.config.ts:10 | RLS and the leads table are not in this repo. SITE.md points at a SQL file outside the tree. A leaked service-role key is full database access, and this review cannot confirm row policies. `bun audit` also flags Vite 7.3.6, including file access outside `server.fs.allow` (GHSA-rq7h-c2jc-7f22). The dev server binds all interfaces and allows any host, and the config comments say it is reached through the public proxy. Build-tool highs remain in postcss, nanoid, js-yaml, browserslist, zod, source-map-js, and baseline-browser-mapping. Those are not on the public SSR path. Windows-only editor advisories matter less on this Linux host. Also flagged by White-Hat. | Commit the schema and the RLS policies. Keep the service-role key server-only. Upgrade Vite above 7.3.6 and rerun `bun audit`. Do not expose the Vite dev server on a public proxy. |
| Low | .gitignore:10, README.md:15, SITE.md:4 | Gitignore covers `.env` and `.env.local` only, so other env files can be committed. There is no `.gitattributes`. README still says the site is tracking-free until PostHog. SITE.md still describes a coming-soon placeholder. No env file is committed. Images under `public/images/` are small. No build output is tracked. | Ignore every env file. Mark the images binary in `.gitattributes`. Update README and SITE.md to Supabase, GA4, the blog, and the consult page. |
| Low | src/lib/track.ts:46 and src/components/site.tsx:6 | `session_id` reads a localStorage key that nothing writes, so events stay anonymous. `page_version` is hardcoded and is not read from `site.json`. `BOOK_CTA` and `BookButton` are unused. `BookButton` would also label every click as homepage. | Create the session id when it is missing. Read the page version from one config field. Delete the unused exports or pass a real location. |
| Low | src/components/site.tsx:85, src/lib/leads.ts:272, src/lib/posts.ts:72, src/components/enquiry-form.tsx:48 | Header links are hidden below the md breakpoint and there is no other menu. There is no robots.txt, sitemap, or canonical link. Front-matter FAQ is stripped and never emitted as structured data. A second enquiry from the same email is stored as spam, and the form says the submission did not look right. | Add a narrow-screen nav. Add a sitemap and a canonical origin. Emit FAQ structured data or drop the unused field. Return a distinct duplicate result and a calm message. |
| Low | src/routes/__root.tsx:12, vercel-entry.ts:21, serve.ts:37 | Social cards use a hardcoded sandbox hostname. The Vercel adapter builds the request URL from the inbound Host and `x-forwarded-proto` with no allowlist. `serve.ts` uses sudo to kill whatever listens on port 3000. That matches the sandbox note and is dangerous anywhere else. | Set the public origin from an env var at build time. Allow only your real hosts. Guard the sudo kill with an explicit sandbox flag. |

## Quick wins

- Refresh the lockfile so `@tanstack/react-start` is at least 1.168.60, `@tanstack/start-server-core` is at least 1.169.39, and `seroval` is above 1.6.7. Rebuild and redeploy.
- Allowlist link schemes in `renderInline` and add one parser test.
- Track `form_submit` only after a pending insert, and drop `lead_id` from analytics.
- Trust only the platform client IP, cap field lengths, and validate the lead body.
- Correct the privacy page so it names Supabase and the extra stored fields.
- Add security headers on the Bun server and the Vercel routes.
- Point go-live at `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`.
- Ignore every env file, and add a CI job that runs the build and `bun audit`.

## White-Hat Security

Source: White-Hat Security pass, Dec 6, 2026 (read-only).

Public. HEAD ec4f035 (Sep 5, 2026). osv-scanner on bun.lock: 3 critical, 7 high, 1 medium.

- Critical. Still open. bun.lock (@tanstack/react-start 1.168.26, start-server-core 1.169.15, seroval 1.5.4). TanStack Start reflected XSS and a seroval deserialization advisory.
  - Fix: upgrade TanStack Start and seroval past the patched versions and add a bun audit step to CI.

- High. New. bun.lock (zod 4.4.3, nanoid 3.3.15, vite 7.3.6, postcss 8.5.15, js-yaml 4.2.0, source-map-js, browserslist). Seven packages have High advisories.
  - Fix: run bun update for these packages and recheck.

- Medium. Still open. No CI and no branch protection.
  - Fix: add CI with build and audit, and protect main.

- Low. Still open, lowered from High. src/components/blog.tsx:121. dangerouslySetInnerHTML renders post HTML. Content comes only from repo markdown, and src/lib/posts.ts:52-63 escapes it.
  - Fix: keep the escaping and add a test that rejects script tags and event attributes.
- Low. New. src/lib/leads.ts:88. The lead rate limit trusts the first X-Forwarded-For value, which a client can set off Vercel.
  - Fix: use the platform client IP header that Vercel sets.

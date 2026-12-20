---
title: The web app and the API in their own repositories
authors: [Peter Petrov]
created: 2026-12-19
last_updated: 2026-12-20
status: in progress
status_note: "Started 2026-12-20 on Peter's go. Step 1, the packages, is tekio #71; next the API's own Vercel project."
label: infra
---

# RFC 0116: The web app and the API in their own repositories

## Summary

Split tekio so that the API and the packages it stands on (`@tekio/core`,
`@tekio/db`, `@tekio/api`, `@tekio/client`, the migrations) stay in one
repository, and the web app moves to its own, beside the Android app's
repository (0096). Every client then reads the API the same way: through its
published description, at a known version.

## Motivation

Peter chose, on 2026-12-19, that the backend lives in one repository and each
client in its own. Asked when, he chose to move the web app out first, before
the Android app is built. The web app is the hard half: today it, the API and the
typed client change in one commit, and a test fails when the client and the
routes disagree. The web also imports `@tekio/core` about seventy times
(`@tekio/core/catalogue` included), for drawing and for set validation, so
the core has to travel to it as a versioned package.

## Goals

- The API repository builds, tests and deploys the API alone.
- The web repository builds the app against a published `@tekio/client`.
- No client depends on an unreleased API change.

## Non-Goals

- Changing any screen or read.
- Moving off Vercel or Supabase.

## Progress log

- 2026-12-19: tekio.web and tekio.android created (empty, public).
- 2026-12-20: step 1 on tekio #71 (v2.2.89): `scripts/pack-packages.mjs` and
  the publish workflow; the shapes the web took from `@tekio/db` moved to
  `@tekio/core`, so the web needs only core and client.

## Proposal

**tekio stays the backend repository**: `packages/` (core, db, api, client),
`api/`, `supabase/`, the Garmin and error-report workflows, and the API's
tests. **The web app moves to `petrovsco/tekio.web`** (Peter creates it):
`src/`, `public/`, `index.html`, `design/`, `middleware.ts`, the Vite, ESLint
and knip configs, and the web's tests, with their history carried over by
`git filter-repo`.

1. **Packages.** `@tekio/core` and `@tekio/client` get a build (`tsc` to
   `.js` and `.d.ts`) and are published to GitHub Packages from tekio by a
   workflow on every version bump. The web pins their versions. Vercel reads
   them with a read-only token in its environment.
2. **Hosting, same origin kept.** The existing Vercel project `tekio` keeps
   `app.tekio.fyi` and `stg-app.tekio.fyi`, its cookie gate and its
   variables, and is reconnected to `tekio.web`. A new project, `tekio-api`,
   builds tekio and answers at `api.tekio.fyi` and `stg-api.tekio.fyi`
   (Cloudflare DNS-only CNAMEs, like the others). The web project rewrites
   `/api/*` to it, so every address in use today, the assistant connector's
   `/api/mcp` included, keeps working and the API needs no CORS.
3. **Versions.** Each repository keeps its own `version`, both starting from
   tekio's number at the split. The release procedure tags both.
4. **Order.** Packages publish first; the API project goes live beside the
   current one; the web repository deploys a preview against it; then the
   `tekio` project switches repository, and the web's files leave tekio in
   one commit that also rewrites both CLAUDE.md files.
5. **The landing site** builds against tekio's newest release tag; what it
   reads from the app is checked at kickoff and repointed if it moved.

**Peter's steps:** create `tekio.web` and add it to the project; on tuxedo,
the `tekio-api` Vercel project, its domains and the two DNS records; a
GitHub Packages read token in the web project's environment.

## Rationale

Kept in one repository, a change to a route, the client and a screen is one
commit; split, it is a release of the API followed by a change in the client.
Peter weighed that and chose the split.

## Acceptance

- [ ] The API deploys from its own repository with every test green
- [ ] The web app deploys from its own repository against a published client
- [ ] The release procedure in tekio's CLAUDE.md covers both

## Unresolved questions

None. Answered 2026-12-19: before the Android app (Peter). Recommended and
taken unless Peter says otherwise: the core and client as GitHub Packages
(the web needs the core's code, not only the API's description), and two
Vercel projects joined by a rewrite.

---
title: The web app and the API in their own repositories
authors: [Peter Petrov]
created: 2026-12-19
last_updated: 2026-12-23
status: in progress
status_note: "The split is done: web in petrovsco/tekio.web (Vercel tekio, stg-app since 2026-12-20), backend in petrovsco/tekio.api (tekio renamed, web removed by #74, v2.2.93). Left: the web draws views the API computes, then the npm packages stop (Peter: keep publishing until then)."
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
- 2026-12-20: GitHub Packages asks for a token even to install a public
  package, so cloud sessions could not build the web. Peter chose npm, under
  the scope `@petrovsco` (same package names); tekio #72 (v2.2.90) also
  emits one module per source file, because one bundled file put all of core
  on the web's first paint (+16 kB over budget).
- 2026-12-20: Vercel project `tekio-api` (team petrovsco-projects, build
  `node scripts/build-api.mjs`, output `public`, Vercel Authentication off),
  `stg-api.tekio.fyi` on develop answering, `api.tekio.fyi` on master from the
  next release; DNS-only CNAMEs in Cloudflare.
- 2026-12-20: packages on npm. `@petrovsco/tekio-core` and
  `@petrovsco/tekio-client` 2.2.90 published by hand once (npm needs a package
  before it can trust a workflow), then trusted publishing from
  `publish-packages.yml` (tekio #72, v2.2.90); the workflow's first run skipped
  the version already there.
- 2026-12-20: step 3 started. The web, filtered out of tekio with its history,
  reads the packages from npm under the `@tekio/*` aliases; 216 tests, build,
  lint and the first-paint budget (293 kB) green. Pushed to `petrovsco/tekio.web`
  on a working branch; no `develop` yet.

- 2026-12-21: direction changed (Peter). A repository `tekio.api` holds the business
  logic, and every client (web, Android) uses it centrally through the API, which
  makes the npm packages unnecessary. That means the API answers views, not
  rows: the web stops computing reads from `@tekio/core` and draws what the API
  computed (the Home view of 0096's step 1 is the model), and each client
  generates its typed client from the API's `openapi.json`. The packages at
  2.2.90 stay as a bridge until the web no longer imports them, then publishing
  stops. Open: whether `tekio.api` is the current `tekio` repository renamed
  (history, issues, workflows, secrets and the `tekio-api` Vercel link carried
  over) or a new repository.
- 2026-12-21: answered on a card: `petrovsco/tekio` is renamed to
  `tekio.api`. Its language stays TypeScript (Hono), as 0094 decided; Rust was
  raised and set aside, to be considered later only for a measured hot spot
  (Peter agreed).
- 2026-12-21: Vercel `tekio` linked to `tekio.web`; it made `develop` the
  production branch (no `master` there yet), so production-domain auto-assign
  was turned off (Peter) and `app.tekio.fyi` stays on its 2026-10-06 deployment
  until the release promotes one by hand. `stg-app` follows `develop`;
  `/api/openapi.json` answers through the rewrite. npm trust moved to
  `petrovsco/tekio.api`.
- 2026-12-23: step 4 done. tekio.api #74 (v2.2.93) removes the web; the API's
  tests live in `test/` (179). Peter chose to keep publishing the packages
  until the web stops importing them; 2.2.93 published from the renamed repo.

## Proposal

**tekio stays the backend repository**: `packages/` (core, db, api, client),
`api/`, `supabase/`, the Garmin and error-report workflows, and the API's
tests. **The web app moves to `petrovsco/tekio.web`** (Peter creates it):
`src/`, `public/`, `index.html`, `design/`, `middleware.ts`, the Vite, ESLint
and knip configs, and the web's tests, with their history carried over by
`git filter-repo`.

1. **Packages.** `@tekio/core` and `@tekio/client` get a build (`tsc` to
   `.js` and `.d.ts`) and are published to npm from tekio by a
   workflow on every version bump. The web pins their versions. Vercel reads
   them with no token.
2. **Hosting, same origin kept.** The existing Vercel project `tekio` keeps
   `app.tekio.fyi` and `stg-app.tekio.fyi`, its cookie gate and its
   variables, and is reconnected to `tekio.web`. A new project, `tekio-api`,
   builds tekio and answers at `api.tekio.fyi` and `stg-api.tekio.fyi`
   (Cloudflare DNS-only CNAMEs, like the others). The web's middleware
   rewrites `/api/*` to it, so every address in use today, the assistant connector's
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
the `tekio-api` Vercel project, its domains and the two DNS records; the npm
organisation `petrovsco` and the secret `NPM_TOKEN` in tekio.

## Rationale

Kept in one repository, a change to a route, the client and a screen is one
commit; split, it is a release of the API followed by a change in the client.
Peter weighed that and chose the split.

## Acceptance

- [ ] The API deploys from its own repository with every test green
- [ ] The web app deploys from its own repository against a published client
- [ ] The release procedure in tekio's CLAUDE.md covers both

## Unresolved questions

None. 2026-12-21: `tekio.api` is `petrovsco/tekio` renamed (Peter). Answered 2026-12-19: before the Android app (Peter). Recommended and
taken: the core and client as packages (the web needs the core's code, not
only the API's description), on npm since 2026-12-20 (Peter), and two Vercel
projects joined at `/api/*` by the web's middleware.

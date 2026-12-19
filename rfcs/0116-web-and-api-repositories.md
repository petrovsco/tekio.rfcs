---
title: The web app and the API in their own repositories
authors: [Peter Petrov]
created: 2026-12-19
last_updated: 2026-12-19
status: backlog
status_note: "Peter chose separate repositories on 2026-12-19. The Android app moves out first (0096); how and when the web app leaves tekio is still open."
label: infra
depends: [96]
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
client in its own. The Android app leaves first because it never lived in
tekio's build. The web app is the harder half: today it, the API and the
typed client change in one commit, and a test fails when the client and the
routes disagree.

## Goals

- The API repository builds, tests and deploys the API alone.
- The web repository builds the app against a published `@tekio/client`.
- No client depends on an unreleased API change.

## Non-Goals

- Changing any screen or read.
- Moving off Vercel or Supabase.

## Proposal

To be written at kickoff. The pieces it has to decide:

- How the client travels: an npm package (GitHub Packages) versioned with the
  API, or `openapi.json` fetched at a pinned commit as Android does.
- Hosting: one Vercel project serves the app and `/api` today, behind one
  cookie gate (`middleware.ts`). Two projects need CORS on the API, or a
  rewrite from the web's domain to the API's.
- Versioning and releases: `package.json`'s version and the release procedure
  (0050) assume one repository.
- `@tekio/core` is used by the web for drawing as well as by the API.

## Rationale

Kept in one repository, a change to a route, the client and a screen is one
commit; split, it is a release of the API followed by a change in the client.
Peter weighed that and chose the split.

## Acceptance

- [ ] The API deploys from its own repository with every test green
- [ ] The web app deploys from its own repository against a published client
- [ ] The release procedure in tekio's CLAUDE.md covers both

## Unresolved questions

1. Client by npm package or by pinned `openapi.json`?
2. One Vercel project or two?
3. Before the first public release, or after it?

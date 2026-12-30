---
title: Clients draw the views the API computes
authors: [Peter Petrov]
created: 2026-12-23
last_updated: 2026-12-30
status: in progress
status_note: "Home, Adaptations and Readiness draw from their views. Waiting to merge: Home's muscle and quality sheets (tekio.web #10) and the day's plan in Home's view (tekio.api #84). The capture screens are next."
label: infra
depends: [116]
release: 3.0.0
---

# RFC 0118: Clients draw the views the API computes

## Progress log

- 2026-12-23: opened. Direction from 0116 (2026-12-21): the business logic
  lives in tekio.api and every client uses it through the API, which makes the
  npm packages unnecessary. Packages keep publishing until the last step
  (decided on a card the same day).
- 2026-12-23: `GET /api/view/home` in tekio.api #76 (v2.2.94). The web's Home
  draws `homeView` from the package, pixel-identical (tekio.web #3, v2.2.94).
- 2026-12-30: the web's Home asks the API for its view, beside the start and
  again whenever a row it reads changes (tekio.web #7, v2.2.98), and is
  pixel-identical. The sheets behind Home and its plan line still compute in
  the browser; they move with steps 2 and 3.
- 2026-12-30: `GET /api/view/adaptations` in tekio.api #80 (v2.2.98): the
  header, all four muscle-linked maps with their lists, and the spectrum in one
  answer. The four maps share their per-entry work, about 3.5 ms on an invented
  year of logging against a Worker's 10 ms. The web draws it in tekio.web #8
  (v2.2.99). Left for later steps: the muscle sheet, and the rx sheet's static
  copy, which the web still takes from the package.
- 2026-12-30: the web's Adaptations draws its view (tekio.web #8, v2.2.99).
  `GET /api/view/readiness` in tekio.api #81 (v2.2.99) carries the readiness
  sheet and loads only the rows it reads. The web draws it in tekio.web #9
  (v2.2.100), pixel-identical. The captures inside the sheet still use the
  store's rows and move with step 4.
- 2026-12-30: `GET /api/view/muscle` and `/api/view/quality` in tekio.api #83
  (v2.2.100) carry the sheets behind Home's map and tiles, one request a sheet
  when it opens. The web draws them in tekio.web #10 (v2.2.101).
- 2026-12-30: Home's plan line and outline move into its view in tekio.api #84
  (v2.2.101), with `planPreview` now in `@tekio/core/catalogue`. The week
  sheet's line reads the same function and moves with step 4.
- 2026-12-30: step 4 split by screen, in this order, from a list of what the
  web still computes: **Cardio** (`GET /api/view/cardio`, the history in words,
  and `/api/view/cardio/progress`, the chart in every time frame and a sport's
  record); **Mobility** (this week's minutes per muscle, the chart, the
  history); the **week sheet**'s outlook; **Profile** (max heart rate and the
  readiness method); **Weights** (last time, bests, the finish dialog's two
  maps, the lift search); and the log flow inside the muscle sheet. Cardio is
  built on both sides and waits for #84 and #10 to merge under it.

## Summary

Today the web downloads rows (`GET /api/start`) and computes Home,
Adaptations and Readiness in the browser with `@tekio/core`. This RFC moves
each screen to a **view**: an answer the API computes, shaped for drawing, with
the words, numbers and colours a client shows. The web, and later the Android
app, draw it and compute nothing that claims meaning. When the last screen
moves, the web generates its types from `openapi.json` and stops importing the
packages, and publishing stops.

## Motivation

- One home for the rules. A read computed in two clients will disagree with
  itself the first time one is updated and the other is not; the native Android
  app (0096) cannot import TypeScript at all.
- The packages, their npm trust, logins and version pins exist only because
  the web computes. They go when it stops.

## Goals

- Each read screen draws from one API view; the web holds no read logic.
- The Android app uses the same views with no logic of its own.
- No visible change on any screen: each step is pixel-compared before and after.

## Non-Goals

- New features or changed reads. A number moves server-side unchanged.
- Offline use. A view needs the network, as the rows already do.
- Removing capture-side checks from the web entirely: a form may keep an
  instant check for typing, mirrored from the API's, with the API's 400 as the
  last word.

## Proposal

Views live in `@tekio/core` (pure functions over the read rows), are served by
`packages/api` under `GET /api/view/<screen>?date=…`, are described field by
field in the OpenAPI document, and are tested there.

1. **Home.** `homeView` (body map zones and fills, the gauges, the readiness
   words, the adaptations line), `words.ts` and `bodyMap.json`, ported from
   tekio.api #48 (built for Android, pixel-identical on the web then).
   `GET /api/view/home`. The web's Home draws it.
2. **Adaptations** and its sheets.
3. **Readiness** card and its history.
4. **Weights, Cardio, Mobility screens**: what they show beside the forms
   (last time, PRs, plan chips) becomes view fields; set validation's instant
   check is copied into the web as UI code.
5. **Types and packages.** The web generates its client types from
   `openapi.json` at a pinned API version, copies its few display helpers
   (dates, set formatting) as its own code, drops both packages; tekio.api
   stops publishing and deprecates them on npm.

After a write the web asks for the view again. The cost, accepted on
2026-12-21: a change shows after the server's answer, not instantly.

## Rationale

- Rows plus shared code (today) keeps screens instant but needs a TypeScript
  client; native Kotlin rules it out.
- A view per screen rather than one large view: each screen loads what it
  draws, and steps ship one at a time.

## Acceptance

- [x] Home draws from `GET /api/view/home`, pixel-identical to before
- [x] Adaptations draws from its view
- [x] Readiness draws from its view
- [ ] The capture screens take their read-only figures from views
- [ ] tekio.web imports neither `@tekio/core` nor `@tekio/client`
- [ ] Publishing stopped and both packages deprecated on npm

## Unresolved questions

None.

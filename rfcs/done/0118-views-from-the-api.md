---
title: Clients draw the views the API computes
authors: [Peter Petrov]
created: 2026-12-23
last_updated: 2026-12-31
status: done
status_note: "Done 2026-12-31: the web draws only what the API computes and uses neither npm package. Publishing has stopped, and both packages are marked deprecated on npm at 2.2.106, their last version."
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
- 2026-12-30: from here on, a pull request of this RFC merges into `develop`
  by itself when its checks pass and the screen looks as before; anything that
  looks, reads or behaves differently is asked first (Peter, on a card). A
  view that cannot be read says so with a "Try again" button, on every screen
  (Peter, on a card the same day).
- 2026-12-30: Home's sheets and plan line merged on both sides (tekio.api #84,
  tekio.web #10 and #12). **Cardio** draws its views (tekio.api #85, tekio.web
  #13). **Mobility**, **Profile** and the **week sheet** draw theirs
  (tekio.api #86, tekio.web #14).
- 2026-12-30: **Weights** and the muscle sheet's log flow, the last of step 4:
  tekio.api #88 (v2.2.105) serves `/api/view/weights`, `/lifts`, `/lift`,
  `/muscle/lifts`, `/one-rep-max` and `/finish`; the web draws them in
  tekio.web #15 (v2.2.105). The one-rep max, "fill from", personal bests, the
  movement question and the exercise catalogue left the web app with their
  tests. Forty-two screens compared before and after, on invented rows, are the
  same. What stays in the web is what a form shows while it is typed in.
- 2026-12-30: step 5 begins with the last copy the web took from the package.
  tekio.api #90 (v2.2.106) puts it in the views: how to train each quality, the
  donation note, the readiness gauge's normal band and the note beside a typed
  heart rate. The tests of the coverage read and the classification, which
  stood only in the web, moved beside the code they test.
- 2026-12-30: the web dropped both packages in tekio.web #17 (v2.2.106).
  `npm run api:types` writes its types and the body map's figure from tekio.api
  at the commit that `tekioApi` in its `package.json` names; dates, set
  formatting and the form's instant check are its own code. The first load is
  295.92 kB, from 305.36 kB before. The screens compared before and after, on
  invented rows, are the same.
- 2026-12-30: tekio.api #91 (v2.2.107) removed the publish workflow and the
  pack script. 2.2.106 is the last version of both packages on npm.
- 2026-12-31: all 17 versions of both packages are marked deprecated on npm,
  with a line that points to tekio.api.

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
- [x] The capture screens take their read-only figures from views
- [x] tekio.web imports neither `@tekio/core` nor `@tekio/client`
- [x] Publishing stopped and both packages deprecated on npm

## Unresolved questions

None.

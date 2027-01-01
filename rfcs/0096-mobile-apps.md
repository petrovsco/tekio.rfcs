---
title: Android and iOS apps beside the web app
authors: [Peter Petrov]
created: 2026-10-04
last_updated: 2027-01-01
status: in progress
status_note: "Android, in petrovsco/tekio.android: every screen of the web app is on develop (v2.2.120), signs in on staging with an emailed code, and was looked over on a real phone by Peter on 2027-01-01: it looks as the web does. Passkeys (0119, step 5) are written and wait for a private key for the test build before a phone can use them. Left for the store: the privacy policy (0120), the company's D-U-N-S number and Google Play account, and a release signing key."
label: feature
depends: [118, 119, 120]
release: 3.0.0
---

# RFC 0096: Android and iOS apps beside the web app

## Summary

Ship Tekiō in the Play Store and the App Store while the web app stays.
**Decided 2026-10-05 (Peter): native apps**, Swift for iOS and Kotlin for
Android, each calling the API (0094) for the reads and for capture. The
recommendation had been a Capacitor wrap of the React app; the comparison is
kept under Rationale. The native apps add the native pieces that make a store app
worth installing: reading health data (Apple Health, Android Health Connect),
notifications, and a home-screen widget later.

## Motivation

Capture happens at the gym, on a phone, and the readiness inputs (HRV, sleep,
resting heart rate) live in the phone's health store. A web app cannot read
either health store and cannot send a reliable reminder; water logging was cut
on 2026-10-04 partly because the app could not remind
([0089](done/0089-remove-water-and-weights-chips.md)).

## Goals

- Installable apps on both stores, with the same screens and the same reads as
  the web.
- Readiness inputs arrive from the phone's health store for users without a
  Garmin, per user, with their consent.
- One source of truth for the product: the reads are computed once, by the API,
  and every client only draws them. Three UIs, one product.

## Non-Goals

- A native redesign. The SIGNAL language (`design-system.md`) is the design on
  every client.
- Offline-first sync. The apps need the network as the web app does; a capture
  queue for a bad gym signal can come later.
- Watch apps.

## Proposal

1. **Two native apps**: iOS in Swift (SwiftUI), Android in Kotlin (Jetpack
   Compose), with typed API clients generated from the API's OpenAPI description
   (0094). No read is computed on the phone: the apps draw what the API returns,
   so a grounded number cannot drift between clients. Where the two apps share
   logic beyond the API calls (validation, a capture queue), Kotlin Multiplatform
   is the candidate to keep it in one place; decided at kickoff.
2. **Native features**: HealthKit and Health Connect (HRV, resting HR, sleep,
   workouts) feeding readiness through the API; push notifications (the companion
   idea in [0022](0022-companion-service-live-sync.md) moves here); sign in with
   Apple and Google (0003).
3. **Store requirements**, checked at kickoff: in-app account deletion (App Store
   guideline 5.1.1(v)), a privacy policy and the health-data declarations on both
   stores. No in-app purchase: there is no paid tier (0097 discarded 2026-12-21).
4. **Garmin** for other users needs Garmin's own developer programme rather than
   the owner's login that the syncs use today; until then Garmin users reach
   readiness through the phone's health store, where Garmin Connect can write.
   (Inferred; to confirm at kickoff.)

## Progress log

- 2026-10-23: Android started on tekio #48 (the API it needs, a Compose
  scaffold with sign-in and Home, a test APK from GitHub Actions) and
  tekio.rfcs #6 (the step list, `0096/android.md`).
- 2026-12-19: asked for a phone app that is an exact copy of the web app, as
  fast as possible. A Capacitor wrap was recommended again, because the web's
  screens kept growing; Peter kept native Kotlin. Asked where the code lives,
  he chose separate repositories: the app in its own repository, which reads
  the API's description from tekio at a pinned commit. Moving the web app out
  of tekio as well is [0116](done/0116-web-and-api-repositories.md), and Peter
  chose to do it first: Android waits on it.
- 2026-12-30: every web screen draws the API's views ([0118](done/0118-views-from-the-api.md)),
  so the app has a view for each screen it will copy. Step 1 is written on a
  branch of `tekio.android`: the client generated from the API's description at a
  pinned commit, the sign-in with an emailed code (RFC 0119),
  Home inside the web's bottom bar and menu, and a build in GitHub Actions that
  leaves a test APK and a picture of every screen. The emailed link and its PKCE
  routes from tekio.api #48 are dropped, so nothing is added to the Supabase
  redirect list. Peter means to publish in Google Play in January 2027.
- 2026-12-30: Home's sheets are written too: the reads, and what is logged and
  corrected from them (sauna, cold, sleep, morning HRV, the check-in, weight,
  blood, and a muscle's sets). Each was drawn beside the web on the same
  invented rows and looks the same.

- 2026-12-30, later: Weights whole, Cardio, Mobility, Adaptations, Profile and
  Settings followed on the same branch (v2.2.113 to v2.2.117), each compared with
  the web's own pictures on the same invented rows. Three differences are kept
  on purpose: the import reads the clipboard itself, because a year of entries is
  no text to paste into a field; an export too large for Android's clipboard asks
  for a later date; and a plan cannot be saved before it has a target.

- 2026-12-31: `develop` created in `tekio.android` at v2.2.117 on Peter's word,
  and tekio.api #48, which held the first Android tree, closed unmerged.
- 2026-12-31, later: **My account** is written for the phone on a branch
  (`claude/my-account`, v2.2.118): the devices signed in, a new email address and
  deleting the account, as the web's branch has them. Their routes reached
  `tekio.api`'s `develop` the same day (v2.2.111), and the description's pin
  moved there; merged as tekio.android #1. The privacy policy has its own
  RFC, [0120](0120-privacy-policy.md).
- 2026-12-31: Tekiō is published in Google Play by a company (Peter), so the
  account is an organization's. The 12-tester, 14-day test is asked of
  [personal accounts](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en)
  only; a D-U-N-S number is needed instead.
- 2026-12-31: the test build (2.2.118) is installed on a real phone, a Pixel 10
  with Android 17, and starts there. It shows sample data until signing in works.
- 2027-01-01: the sign-in was switched on for staging, and the first real emailed
  code signed in from the phone (v2.2.120). Peter looked the app over there: it
  looks as the web does, which closes step 3. Until then a server in trouble was
  worded as a lost connection; it has its own words now (tekio.android #3).
  Passkeys on the phone, step 5 of 0119, come next.
- 2027-01-01, later: **passkeys are written** for the phone, as the web has them
  (tekio.android #4): signing in, "Is it you?", and the list in My account.
  Android hands a passkey only to an app whose signing key `tekio.fyi` names, and
  the key the test build was signed with is public in `tekio.android`. Naming that
  one would let anybody sign an app that is given people's passkeys, so it is
  never named: the test build gets a private key of its own, kept in GitHub's
  secrets, and a build without it offers no passkeys.

## Android, from here

1. **The views** each screen draws: done with [0118](done/0118-views-from-the-api.md).
2. **The app's own repository**: the `android/` tree of tekio.api #48, the
   client generated from `openapi.json` at a pinned commit, and a workflow that
   leaves a test APK. #48 then closes without merging.
3. **First look on a phone**: done on 2027-01-01, with sample data and then
   signed in.
4. **Screens, in the order of daily use**, all done: Home's sheets; Weights logging
   (sets, holds, supersets, reordering, the finish dialog); the Planned card
   and the week; Cardio and Mobility; Adaptations; Profile, Settings, account.
5. **Store**: an organization's Play developer account and the company's
   D-U-N-S number for it (free, up to 30 days), the privacy policy
   ([0120](0120-privacy-policy.md)), account deletion in the app. Starts
   alongside step 4, not after it. The key the store's build is signed with is
   named, like the test build's, in `assetlinks.json` on `tekio.fyi` and in the
   API's `SIGNIN_ANDROID_KEYS`, or passkeys do not work in it; with Google's own
   app signing that is Google's key, read in the Play Console.
6. **Health Connect** and notifications, then iOS on the same API.

**The API is a public contract from step 2.** An installed app lags the API,
so a route changes the way the schema does (`supabase/README.md`): add now,
remove only once no released app reads it.

## Rationale

| | Capacitor (recommended) | React Native / Expo | Native (Swift, Kotlin) |
|---|---|---|---|
| UI code reused | all of it | the core package only; every screen rebuilt | none |
| Health stores, push | plugins | libraries | first-class |
| Feel | web view; the app is a read plus short forms, which a web view carries well | native | native |
| Team of one | one codebase | two (web stays React DOM) | three |

The product is a read and short capture forms, not gesture-heavy UI, so the
native feel buys little and costs a second UI. Apple's guideline 4.2 rejects
apps that are only a website in a frame; the health-store reading and
notifications are the native functionality that answers it. If the web view
shows its limits on a real phone (charts, drag-and-drop), React Native is the
fallback, and the core package (0094) is what it would reuse.

**Brief checklist (doctrine §4).** 1: every read, on a phone. 2: typing
readiness inputs that the phone already measured. 3: the health-store reads are
inputs to readiness (P3). 4: unchanged. 5: no new number; a new *source* for an
existing input goes through 0085's calculator, which says how it is weighed.

## Acceptance

- [x] Peter's call on the approach is recorded: native apps (2026-10-05)
- [ ] Both apps build in CI and run the same screens as the web
- [ ] HRV and sleep arrive from each health store into readiness for a test
      account, with the consent screens shown
- [ ] Account deletion works from inside the app
- [ ] Both apps pass store review

## Unresolved questions

1. ~~Capacitor or React Native?~~ Answered 2026-10-05: native apps.
2. ~~Where the apps' code lives?~~ Answered 2026-12-19 by Peter: separate
   repositories, one per app.
3. Kotlin Multiplatform for shared app logic, or two independent apps.
4. ~~Which app first?~~ Answered 2026-10-23 by Peter: Android first, then iOS
   on the same API. Started side by side with the connector (0099).

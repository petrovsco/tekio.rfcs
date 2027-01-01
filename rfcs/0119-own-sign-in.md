---
title: Our own sign-in — an emailed code and passkeys, on the web and on Android
authors: [Peter Petrov]
created: 2026-12-30
last_updated: 2027-01-01
status: in progress
status_note: "Step 1 (codes, sessions, attack tests) is merged in tekio.api v2.2.104 (PR 82) and its tables are in the shared database since 2026-12-30. It stays switched off until the rest of the steps under 'Switching it on'. The web screen (step 2) is tekio.web PR 11, a draft that is merged last. The API's half of step 3 is merged since 2026-12-31, its migration applied: tekio.api v2.2.110 (PR 87, a new account's first Home) and v2.2.111 (PR 89: 'Is it you?', a new email, 'It was not me', deleting the account). Its web screens are tekio.web PR 16, a draft on top of PR 11. The API's half of step 4's passkeys is merged since 2027-01-01, its migration applied: tekio.api v2.2.114 (PR 95). Their web screens are tekio.web PR 20, a draft on top of PR 16. Since 2027-01-01 it is on in staging (tekio.api v2.2.115, PR 97), and the first real code signed in from the Android test build. Next are the emails' look (tekio.api PR 98) and the three web screens."
label: infra
release: 3.0.0
---

# RFC 0119: Our own sign-in — an emailed code and passkeys, on the web and on Android

## Summary

Replace the emailed sign-in link of Supabase Auth ([0003](0003-lock-the-database.md))
with a sign-in of our own inside the API: an 8-digit emailed code, a passkey
(finger, face or screen lock) as the quick way back in, and sessions that the
API can end at once. The web app and the Android app use the same routes. The
design is the one in [0119/handover.md](0119/handover.md), already running on
the test environment of another app; this file says how it lands on Tekiō and
where it differs. Where the two disagree, this file wins.

## Motivation

- **A link is the wrong shape for an installed app.** It opens in the browser,
  not in the app, and needs a redirect address of the app's own.
- **Google Play is planned for January 2027.** A store app needs a sign-in that
  works inside it, a way for the reviewer to get in, and account deletion.
- **An account holds health data.** Today nobody is told when a new device
  signs in, and a change to the account cannot be taken back.

**The case against, kept on purpose.** Supabase Auth already sends codes and has
passkeys (labelled experimental on 2026-12-30), and
[0095](0095-backend-platform-decision.md) chose it for accounts. Own code means
that nobody else looks for holes in it, shortly before a release. It was put to
Peter as the recommendation and he chose own code. The answer to the risk is
that the attack tests are part of step 1, not a later clean-up.

## Goals

- One sign-in for the web and for Android: a code always works, a passkey is
  offered and never required.
- A session ends at once, on the server, for one device or for all.
- Every change to the account needs a fresh proof, is told by email, and can be
  taken back for 7 days.
- A person can delete the account and everything in it, in the app and from a
  web page.
- The owner policies of 0003 stay as they are, and no existing row moves.

## Non-Goals

- Google sign-in, and letting a TV in (handover, section 8).
- Passwords, SMS, security questions.
- ML-DSA and encrypted public keys, which the handover calls optional.
- Moving the app's own tables off PostgREST.
- iOS. The same routes will serve it.

## Proposal

### Where it lives

A package `packages/signin` in `tekio.api`, mounted at `/api/auth/v1/`. The web
Worker already passes `/api/*` on from the app's own host, so the session cookie
belongs to the site and no routing changes. The rest of the API calls one
function of it: *whose session is this?*

### How the database learns who is asking

This is the part the handover does not cover. The owner policies ask
`app.current_user_id()`, which reads the user from a signed token, and the API
reaches the tables through PostgREST with that token. So:

1. The client sends its session: a cookie on the web, `Authorization: Bearer`
   on Android. It never sees a database token again.
2. The API looks the session up and finds the account.
3. The API signs a token for that one request: `role: authenticated`,
   `sub: <account id>`, valid for one minute. PostgREST and the policies take
   it from there, unchanged.

The signing key is an ES256 key we generate and import into the project's *JWT
signing keys*. According to Supabase's documentation a new key is trusted only
once it has been rotated into use, so it is imported and then rotated in. The
old secret must **not** be revoked at that point, because the anon key is signed
with it. **Whoever holds this key can sign a token for any user or role**, so it
is a Worker secret only. Staging and production share it, because they share the
project. It never reaches CI, a log or a client.

The first account keeps its rows: its account id *is* the existing user id, so
the `app_metadata` claim of 0003 is no longer needed for it. That row is written
by hand before the sign-in is switched on (see *Switching it on*).

Rotating the key in also means that Supabase Auth signs its own tokens with it.
So the API knows its tokens by the maker's name in them (`iss`) as well as by the
signature, and sends every other token to Supabase Auth to accept, as today.

### The sign-in's own tables

A schema `signin`, holding the tables of the handover's section 7, and a
database role `signin_service` that can touch that schema and nothing else. The
schema is not exposed through PostgREST. The API reaches it over a direct
Postgres connection, because counting tries, renewing keys and creating an
account need real transactions and locks. At Cloudflare that is Hyperdrive with
**query caching off**: a cached session lookup would keep an ended session alive.

Deleting an account must also delete the person's rows in the app's tables. One
function owned by the schema's owner does it, and is the single exception to the
role's fence. It takes a session, not an account, and looks up by itself whether
that session proved in the last 10 minutes that it is the person. It deletes from
every table in `public` with a `user_id`, so a table added later is covered.

### What differs from the handover

| Handover | Here | Why |
|---|---|---|
| A different passkey domain for testing | One, for staging and production | Both use one database and the same accounts, so a passkey must open both |
| Turnstile past the limits | Left out at first; the limits stay | One less third party. Add it if the limits are hit by strangers |
| Two keys outside the database, HMAC and encryption | HMAC and the database signing key | Public keys are not encrypted; the signing key is explained above |
| An "It was not me" link cancels the later links | It takes the later changes back too | Otherwise an owner who pressed the link about the new device first would lose the one that brings the address back |
| A page at `/auth/` | `/api/auth/v1/` | The web Worker already forwards `/api/` |
| "It was not me" removes the ways in added in the last 7 days | Those added since 7 days before the change it takes back | A link pressed on its last day would otherwise miss a passkey the thief added just before the change |
| "It was not me" takes every change back, so a removed passkey too | A removed passkey stays removed | The owner may have removed it because somebody else has the phone. A code always works, and a new passkey takes a minute |

### What happens to the assistant connector (0099)

The connector on `tekio.api` PR 49 signs an assistant in through **Supabase's
OAuth 2.1 server**, which only knows Supabase logins. Once accounts are ours it
cannot work as written, and Supabase's OAuth server must not be switched on for
it. What changes and what stays:

- **Replaced:** the authorization server. The API issues the grants itself, with
  a maintained OAuth library for Workers rather than a protocol of our own.
- **Stays, on a new footing:** the `/oauth/consent` page. It asks our session
  who the person is, and needs "Is it you?" before *Allow*, as letting another
  device in does.
- **Stays as built:** the MCP tools, the undo, and the marking of an
  assistant's writes. That marking reads a `client_id` claim in the token, and
  the API puts the same claim in the one-minute token it signs.
- **An assistant's grant** is listed under *My account* beside the devices, can
  be ended there, and never counts as fresh.

PR 49 therefore waits for step 3 below, and its sign-in half is rebuilt after it.
The connector is not needed for Google Play.

### Order of work

Each step is a pull request to `develop` in `tekio.api`, then one in `tekio.web`.
While a step is on staging only, the API accepts the Supabase token beside the
new session, so neither repository has to land first.

1. **Codes and sessions** in the API: tables, `POST /codes`, `POST /codes/:id`,
   session, renewal, sign-out, limits, the emails, and the attack tests of the
   handover's section 10 against a real PostgreSQL.
2. **The web sign-in screen**: email, then the code. `@supabase/auth-js` and the
   token in `localStorage` leave the app. *My account* lists the devices.
3. **A new account's first Home.** The app asks for Home's view beside the start
   that writes the account's profile, so on the very first opening the view
   finds no profile and answers 500. The app asks again and shows Home, but every
   new account files an error report. The reads take the defaults instead
   (tekio.api PR 87). Then
   **"Is it you?"**, the emails about changes, "It was not me", changing the
   email, and deleting the account, with a public page about it for Google
   Play's form (tekio.api PR 89, tekio.web PR 16).
4. **Passkeys on the web** (tekio.api PR 95, tekio.web PR 20), then the API's half
   for Android: `assetlinks.json` on the passkey domain and the app's
   signing-key origins, Google Play's included. The API knows such an origin
   already, through the setting `SIGNIN_ANDROID_KEYS`.
5. **The Android screens**, in `tekio.android` with [0096](0096-mobile-apps.md).
   The link flow of `tekio.api` PR 48 is dropped, and with it the redirect
   address it waited for.
6. **The store reviewer's way in**: one address from the settings with a fixed
   code, never fresh, absent without the setting.
7. **Sweep.** The Supabase path leaves the API, sign-ups in Supabase Auth are
   switched off, and 0003's lock runs at the release. The two Supabase values
   leave the web Worker's build settings.

**Not open to the public before step 3**: until then a stolen account cannot be
taken back.

### Switching it on

In this order, on staging first. Each step is done by hand, because none of the
values may stand in a public repository.

1. The migration (done on 2026-12-30, version `20261230162950`), the second one
   (done on 2026-12-31, version `20261231084640`), the third for passkeys (done
   on 2027-01-01, version `20270101082652`), then a password for `signin_service`
   (done on 2027-01-01).
2. **The accounts that exist already**: a row in `signin.account` under the id
   their history is filed under, and their address in `signin.account_email`.
   Without it the first code to that address opens a new, empty account, and the
   history seems gone. (Done on 2027-01-01.)
3. Hyperdrive to the database as `signin_service`, with query caching off (staging's
   is made, 2027-01-01).
4. The ES256 key, imported and rotated in. The old secret is not revoked. (Done on
   2027-01-01, by Peter. Production needs the same key as its own Worker secret, or
   a second one rotated in.)
5. Brevo: `tekio.fyi` proven as a sender (DKIM and DMARC, done on 2026-12-31),
   and an API key (`BREVO_API_KEY`, on the staging Worker since 2027-01-01). The
   key has no end date, but Brevo ends one that is unused for 90 days.
6. The Worker's secrets and settings, `SIGNIN_PASSKEY_DOMAIN` (`tekio.fyi`) among
   them, then `SIGN_IN` on. (Done for staging on 2027-01-01, tekio.api PR 97.)
7. The web screen (step 2 of the work, tekio.web PR 11) is merged only now: it
   knows no other sign-in, so before this it would lock everybody out of
   staging. PR 16 and then PR 20, on top of it, follow.

Before the app is in Google Play: `/delete-account` has to open without the
password gate, and it has to say for how long the email service keeps a record of
what it sent.

### What needs Peter's word, each on its own

- Each migration (additive, but on the database production uses): all three were
  applied on Peter's word.
- Importing and rotating in the signing key.
- Every merge to `develop`, and the release.

### Accepted, and worth knowing

- **Twenty codes a day to one address** from devices that never signed in to it.
  A stranger can use them up, and then the owner cannot sign in on a *new*
  device until the next day. Devices that signed in before are not held back. A
  check for people (Turnstile) past the limit is the cure, if it ever happens.
- **300 emails a day in all** on Brevo's free plan. A stranger with many networks
  could use them up, and then no code goes out to anybody.
- **A code can be talked out of a person.** The email says never to give it
  away; a passkey (step 4) is the way in that a false page cannot take.

## Rationale

- **A token per request, not direct Postgres everywhere.** Rewriting every
  loader would be a second project. Signing a short token keeps the policies as
  the second lock and changes one file.
- **The new key, not the project's old shared secret.** Both could sign, but the
  new one can be revoked alone.
- **Inside the API, not a separate service.** The handover's source needs one
  because several products share it. Tekiō is one product.

## Acceptance

- [ ] Every attack in section 10 of the handover has a test against a real
      PostgreSQL, and each fails to get through
- [ ] The first account signs in with a code on staging and sees its full history
- [ ] A second account signs in to an empty app and reads none of the first's rows
- [ ] A session ended on one device is refused on its next request there
- [x] Changing the email, adding a passkey and deleting the account are refused
      without a proof from the last 10 minutes (attack tests, tekio.api PR 89 and
      PR 95)
- [x] "It was not me" takes back a changed email and ends every session (attack
      tests, tekio.api PR 89)
- [x] A deleted account leaves no row in any table (the same tests, and once on a
      copy of the whole schema with invented rows)
- [ ] A passkey made on the web signs in on Android, on a real phone
- [ ] The API refuses to start with a missing, short or repeated key
- [ ] No Supabase login is needed anywhere, and new ones cannot be made
- [ ] The connector (0099) names our authorization server, or its brief says when

### The emails' look

Chosen by Peter on 2027-01-01 from nine drawings (number 6): the mark and the name,
one card with a hairline, the code in large figures, rows as in the app, no new
colour. All nine emails have it, as plain text and as HTML made from the same words.
An email with a code holds no link. tekio.api PR 98.

- **"Unsubscribe" stops the codes.** Brevo puts it on every email and takes it off
  only on its Enterprise plan. Whoever presses it gets no code any more, and the API
  sees no error. So a request for a code first asks Brevo to lift the block. A
  stranger who types the address lifts it too, within the limits above.
- **Brevo follows an HTML email**: who opened it and which link was pressed. Plain
  text had none of that. Brevo's setting "Anonymous email tracking" is on since
  2027-01-01, for everything sent from the account: openings and presses are counted,
  not tied to a person. The privacy policy ([0120](0120-privacy-policy.md)) has to
  agree with that.
- **Brevo keeps its log for one month**: to whom, when, the subject, whether it
  arrived. It keeps no text of the emails ("Never store previews", on since
  2027-01-01 at Peter's word, for everything sent from the account), because the
  code or the undo key stands in it. What was sent before that day stays readable
  there until its month ends.
- **The grey picture beside the sender stays.** A logo there needs a paid
  certificate (BIMI) at Gmail.

## Unresolved questions

None. Both were answered by Peter on 2026-12-30:

1. **The email goes out through Brevo**, which his other projects use, not
   through the Cloudflare service recommended here. Its free plan sends 300
   emails a day, for everything in the account together; past that nobody gets
   in with a code, so the count is watched before the release.
2. **The passkey domain is `tekio.fyi`.** Changing it later loses every passkey.

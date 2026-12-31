---
title: A privacy policy, and consent for health data
authors: [Peter Petrov]
created: 2026-12-31
last_updated: 2026-12-31
status: in progress
status_note: "A first draft of the text waits for Peter's review. The question about health data is on develop in the API (v2.2.112), on the web (v2.2.109) and on the phone (v2.2.119), and its table is live since 2026-12-31. The text cannot be published before the database is locked (0003) and the own sign-in is on for everyone (0119)."
label: infra
depends: [3, 119]
release: 3.0.0
---

# RFC 0120: A privacy policy, and consent for health data

## Summary

A privacy policy a person can read before signing up, in the app and at a public
address, saying what Tekiō keeps, why, who else handles it, for how long and how
to delete it. With it, the one question it depends on: explicit consent
before the first health reading is kept.

## Motivation

Google Play takes no app without one: it must be at an open web address, linked
in the store and in the app, and name the developer and a privacy contact
([Google's rules](https://support.google.com/googleplay/android-developer/answer/10144311?hl=en)).
Heart rate, sleep and how a person feels are health data, which the GDPR lets us
keep only on a ground of its own; for an app like this one that is explicit
consent. The Terms ([0111](0111-terms-of-service.md)) already point at a policy
that does not exist.

## Goals

- Every sentence is true of the code on the day it is published.
- A person learns what is kept, by whom, for how long and how to remove it
  without writing to anyone.
- Consent to health data is asked for once, before the first reading, apart from
  the Terms, and can be taken back.

## Non-Goals

- **Legal advice.** A lawyer reads the text before it is published.
- **The assistant connector** ([0099](0099-agent-access.md)). It adds its own
  paragraph when it ships.
- **A cookie banner.** The web app sets only what signing in needs; there are no
  analytics or ads.

## Proposal

### The text

Ten short sections: who we are, what we keep and why, who else handles it, how
long, deleting the account, rights, protection, age and changes. What it says
follows from the code:

| Subject | Where it is decided |
|---|---|
| What is kept | the tables with a `user_id`, and `signin` (0119) |
| How long a session, a code and a security record last | `signin.sweep()`, every night |
| What deletion removes | `signin.delete_account()`: every table with a `user_id`, the profile, the sign-in |
| Fault reports | [0103](0103-error-reports-to-agent-fixes.md): no entries, not tied to an account |
| Teammates and opponents | names a person types into a sport session, so other people's data |

A change to any of these changes the text in the same release.

### Where it stands

Like the Terms: one module in `tekio.web` that holds the words, shown in
Settings beside the Terms and served at an open address, and taken from there by
the phone (`scripts/terms.sh` in `tekio.android`).

### Consent

Asked for just in time (doctrine P1), at the first thing that needs it, and not
as a step before Home: who only logs training never meets the question.

- **The API decides.** It answers 403 `CONSENT_NEEDED` to a write that holds
  health data until the person has agreed; the web and the phone show the words
  over whatever is open, send the yes and repeat the same write. No form knows
  about it, and a client that forgets to ask cannot keep anything.
- **What needs it**: sleep, sauna, cold, body weight, blood donations, the
  morning HRV and check-in, a heart rate in a cardio or sport session, the max
  heart rate, and asking Garmin for a sync. Lifts, mobility, plans and every
  other setting do not. An account that exists already is asked at its next such
  save.
- **The words live in the API** (`packages/core/src/healthConsent.ts`), so every
  client shows the same ones, under a version. A yes names the version that was
  read, and is kept with its time in `public.health_consents`. A new version
  asks everyone again; the company's name will be one, once it is known.
- **Taken back in Settings**, under "Your health data". That deletes the health
  data at once and leaves the training: the sessions lose their heart rate and
  stay. The scheduled Garmin sync stops for good until there is a yes again.

## Rationale

Consent was first proposed as a step before Home. It moved to the first save
that needs it because most people would have said yes to something they had not
met yet, and because a refusal then costs exactly one entry and not the app. A
policy from a generator was not used: it names what apps usually do, and the
store and the law both hold us to what this one does.

## Acceptance

- [ ] Peter has reviewed the wording
- [ ] Operator, address, privacy contact and authority are filled in
- [ ] The sent emails and the fault reports have a set length of keeping, and something deletes them at its end
- [ ] The length database backups are kept is stated for the plan in use
- [ ] The database is locked ([0003](0003-lock-the-database.md)), so only the owner's sign-in reads a row
- [x] The app asks for consent before the first health reading, and the API keeps the version and the time
- [x] A yes is taken back in Settings, and the health data is deleted with it
- [ ] The policy opens from Settings on the web and on the phone
- [ ] The policy and `/delete-account` open at a public address with no password
- [ ] A lawyer has read it
- [ ] Google Play's Data safety form says the same

## Unresolved questions

1. Which company, at which address, with which contact for privacy? That it is a
   company is decided (Peter, 2026-12-31): Google wants an organization account
   for "health apps" ([account types](https://support.google.com/googleplay/android-developer/answer/13634885?hl=en))
   and counts fitness and sleep among the health categories
   ([categories](https://support.google.com/googleplay/android-developer/answer/13996367?hl=en)).
   The account needs the company's D-U-N-S number, and the store shows its legal
   name, address, phone and email
   ([what Google asks](https://support.google.com/googleplay/android-developer/answer/13628312?hl=en)).
2. How long do we keep sent emails (one month proposed) and fault reports (12
   months proposed)?
3. Is the Garmin sync open to other people at launch? It works for one account
   today, and the policy has a paragraph for it only if it is.
4. The policy is one tap away from the question once it has an address. Until
   then the question stands without the link.

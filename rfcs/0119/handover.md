# Handover: signing an adult in, with an emailed code and passkeys

**For:** whoever builds the sign-in of another app: free, open source, with accounts of its own.
**From:** the project of an existing app, 2026-12-30. Its specification was compared with its code before this was written.

This file has no keys, addresses or names of the source app, so it may live in a public repository.

## In short

- **No passwords.** An adult types an email and gets an 8-digit code. The same path creates an account and opens an old one.
- **A passkey** (finger, face or screen lock) is the quick way back in. It is offered after the first sign-in and never required.
- **A session is a random key, not a signed token.** The database keeps only its SHA-256, so a session can be ended at once.
- **"Is it you?"** Anything that changes the account needs a code or a passkey from the last 10 minutes. A session alone is not enough.
- **"It was not me."** Every change is told by email, with a link that takes it back for 7 days.
- Google and letting a TV in are extras (section 8). Start without them.

**How far this is proven.** The source app runs it on its test environment, on the web and on Android, for about a week: the code and the passkeys with real devices. It has no public users yet. Google's part is written and tested in code, but was never switched on. Nobody independent has tested the security yet.

**What was left out here.** The source sign-in serves several products, so it has a "person" above the accounts, linking, a loyalty programme and consents for it. One app with its own accounts needs none of that. Lines marked **[adapted]** are the simplification made for this file. They follow from the design but have not been built.

## 1. The decisions

| Question | Decision | Why |
|---|---|---|
| Ready service, auth framework or own code | Own code on vetted libraries | The sign-in never leaves the app, and the surface stays small. The price: nobody else looks for holes in it, so the attack tests in section 10 are part of the work |
| Ways in | Emailed code and passkey; Google optional | The code works for everybody. The passkey is the one way a false page cannot take |
| Passwords, SMS, security questions | None | Nothing to leak, reuse or reset |
| "Sign up" and "Log in" | One form for both | Nobody can choose the wrong one, and the app never reveals who has an account |
| Session | Random 256-bit key, looked up on every request | Ends at once; nothing to forge |
| Where the browser keeps it | `HttpOnly` cookie | Scripts cannot read it. Never `localStorage` or `sessionStorage` |
| Recovery | The mailbox, or another passkey | An account is therefore no safer than its mailbox. Accepted knowingly |
| Database | Plain PostgreSQL, a schema and a role of its own | It can move to any provider, and a hole in the app does not open the sign-in's tables |

**Own code is the biggest decision here, so make it again for your app.** The source app chose it because it needs one sign-in across several products. If yours needs only a code and a passkey, a maintained library may cost less. Then use this file as the list of what that library must do.

## 2. The emailed code

1. The app sends the email address. The server answers with a challenge id, whether or not the address has an account.
2. The person types the code, shown as `1234 5678`. Spaces and dashes are accepted.
3. A right code finds the account or creates it, and opens a session.

**Rules**
- 8 digits from a cryptographic random source. Valid for 10 minutes, once, for 5 tries.
- **Only on the device that asked.** Every browser or installation gets a random device key (section 4), and the challenge is tied to its hash.
- A new code from the same device cancels the one before.
- **The try is counted before the code is compared, in one SQL statement** (`UPDATE … SET tries = tries + 1 WHERE … AND tries < 5 RETURNING …`). Otherwise many requests at once get more than five tries.
- Stored as HMAC-SHA-256 over challenge id, purpose, address and code, with a key outside the database. A plain hash of 8 digits can be tried out in seconds.
- **The same answer for every address.** One query, whatever the address, so the time tells nothing either.
- An account is created only after the right code, never when the code is sent.
- The code goes to the address stored in the account, not to the spelling in the request.
- If the email could not be sent, close the challenge and say so.

**The email**
- Never put the code in the subject: a locked phone shows it, and the email provider keeps it in its log.
- No links in it. Mail scanners open links, and people should not learn to press them.
- Say which app asked, on what device and roughly where, and "if it was not you, do nothing".
- Nothing from the request goes in as it came. Turn the browser's `User-Agent` into your own words ("Chrome, Windows"), and strip a device's name to letters, digits and a few signs. Otherwise a stranger can send their own text to somebody's mailbox.

**Addresses**
- Accept only plain ASCII, lower-case them and compare byte by byte (`COLLATE "C"` and a unique index). This removes the whole class of addresses that only look the same.
- Do not remove dots or `+tags`.

**Limits** (starting values)

| What | Limit |
|---|---|
| Same address and device | 1 a minute, 5 an hour |
| One network (an IPv4 address or an IPv6 /64) | 30 an hour |
| One address, from devices that never signed in to it | 20 a day |

Count known devices by themselves. Otherwise a stranger who uses up the limit locks the owner out of their own phone.

**A check for people**, such as Cloudflare Turnstile, is optional. The source app asks for it only past the two last limits, or for new devices while more than 100 codes an hour go out in all. Past it, 90 and 40 are allowed. Tie its token to the device and the address, and check it on the server.

## 3. Passkeys

Libraries: `@simplewebauthn/server` and `@simplewebauthn/browser` (MIT, 14.2 today). On Android, Jetpack Credential Manager.

**Choose the relying party ID first.** It is the domain passkeys belong to, and changing it later loses every one of them.
- Use the domain you will keep, and a different one for testing.
- In an open source app each installation has its own domain. So make it a required setting with no default, and say this in the README.

**Creating one**
- Only after a fresh sign-in (section 5), checked when the challenge is made. The challenge is then tied to that session.
- **For the person of the session, never for an id in the request.** This one mistake is a full account takeover.
- `residentKey: 'required'`, `userVerification: 'required'`, `attestation: 'none'`, and the existing ones in `excludeCredentials`.
- The user handle is 32 random bytes per account, never the email or the database id.
- At most 10 per account. The person can name, rename and remove them.

**Signing in with one**
- The challenge is 256 random bits, stored as a hash, valid for 5 minutes, once, on the device that asked. Delete it as you read it (`DELETE … RETURNING`), whatever comes of the answer.
- Send no list of allowed passkeys: it would reveal which addresses have one.
- Verify the origin, the relying party ID, user verification and the counter, and that the returned user handle is the owner's.

**Algorithms.** ES256 and RS256 are what phones make today. The source app asks for ML-DSA first, against future quantum computers, but only where the server can check it (Node.js 24.7 or newer). It also encrypts the public keys with AES-256-GCM. For a small app both are optional.

**In the interface**
- Offer one after a sign-in without a passkey, **once on each device**, also to somebody who has one elsewhere. One made on a computer may open nothing on the phone.
- On the web let the email field suggest it (`useBrowserAutofill`, with `autocomplete="email webauthn"` on the field).
- Get a new challenge every 4.5 minutes while the window is open, or the button stops working after five.
- Closing the browser's own window is not an error. Show nothing.

**On Android, learned the hard way**
- `/.well-known/assetlinks.json` on the relying party's own host needs **both** `delegate_permission/common.get_login_creds` and `delegate_permission/common.handle_all_urls`. With the first alone Android takes the finger, then refuses to make the passkey and does not say why.
- The file must be served without a redirect. Google caches it for up to an hour.
- The server must accept the origin `android:apk-key-hash:<SHA-256 of the signing key, base64url>`. A store that signs the app with its own key adds a second one. So does every fork that publishes its own build.
- Ask with `preferImmediatelyAvailableCredentials = true`. Otherwise, with no passkey on the phone, Android offers another device in a small bar and the app seems to hang.
- It needs Android 9 and a screen lock. Without them, hide the button.

## 4. Sessions

- The key is 256 random bits in base64url, with a short prefix for its kind and version (for example `xs1_…`), so a secret scanner can recognise it. Store only its SHA-256.
- **Web:** cookie `__Host-session` with `HttpOnly`, `Secure`, `SameSite=Strict`, `Path=/`. A second one, `__Host-device`, holds the device key.
- **Android:** sealed with a key in the Keystore, sent as `Authorization: Bearer`. The server gives a key in the cookie or in the answer, never both.
- **The site and its API share one host**, so the cookie is the site's own. If they are on different hosts, pass `/auth/` and `/api/` on from the site's host.
- Every request that changes something must have an `Origin` from a written list, and `Sec-Fetch-Site`, when sent, must be `same-origin`.
- 90 days without use, one year at most.

**The key is renewed about once a day** (after 20 hours):
1. The server makes a new key and marks it "next". The old one still works, so a lost answer signs nobody out.
2. The first request with the new key makes it current. The old one works for one more minute, for requests already on their way.
3. **If the old key comes back later, somebody has a copy.** The session ends for both, and the person is told by email.

Two traps:
- Browser tabs share one cookie. If two renew at once, the session can end by itself. Renew under `navigator.locks`, and ask again inside the lock whether it is still due.
- On Android save the new key **before** its first use. Otherwise a device that loses power in between is signed out.

**Only the answer `SIGNED_OUT` signs an app out.** A timeout, a 500 or no connection never does. When the sign-in does not answer, the API refuses the request with 503, not 401.

**A separate service?** The source app runs the sign-in as its own process because several products use it. **[adapted]** For one app a module inside the same backend is enough. Keep the separate schema and database role, and let the rest of the code call only one function: "whose session is this?".

## 5. "Is it you?" (a fresh sign-in)

These need a code or a passkey used in this session in the last 10 minutes:
- changing the email;
- adding or removing a passkey or Google;
- deleting the account, and downloading its data;
- letting another device in.

How it works:
- **The app does not work out whether it is time.** It asks for the change. On `403 FRESH_SIGN_IN_NEEDED` it opens the "Is it you?" window and then does the same thing again.
- Check it **before** a one-time value is used up or a code is sent, so nobody proves something in vain.
- The confirming code goes to the address of the account, never to one in the request.
- A passkey or Google of **another** person must be refused, not switched to.

Signing out other devices needs only a session, so that it is quick when it matters.

## 6. Changes, and taking them back

Each of these sends an email: a sign-in from a new device, a changed email, a passkey or Google added or removed.

- It goes to **the address from before the change**.
- It has one link, "It was not me", valid for 7 days, once. It works without a sign-in, because the owner may no longer have one.
- The key in the link is **after the `#`**, so it reaches no server log. The page takes it off the address as it loads, and acts only when the person presses a button.
- Pressing it takes the change back, removes every way to sign in added in the last 7 days, ends **all** sessions and cancels the later undo links. Otherwise a thief uses an undo link of their own.
- For those 7 days nobody can open a new account with the address the account was moved away from.
- Changing the email needs a code sent to the new address, and ends every other session.

## 7. Data

**[adapted]** to one app: `account` stands for the source's person and product account together.

| Table | Holds |
|---|---|
| `account` | id, status, random passkey handle, created |
| `account_email` | address as typed, address as compared (unique, `COLLATE "C"`), when verified |
| `passkey` | credential id (unique), public key, algorithm, counter, transports, name, added, last used, removed |
| `session` | account, hash of the device key, device name, rough place, how and when last signed in, last seen, expires, ended and why |
| `session_key` | hash, session, state (`next`, `current`, `old`), when replaced |
| `email_challenge` | purpose, address, HMAC of the code, hash of the device key, network, tries, expires, closed |
| `challenge` | hash of the one-time value, purpose, device, session, expires |
| `account_change` | what changed, the old address, hash of the undo key, expires, undone |
| `security_event` | what happened and when; the service may only add rows. Never an address, a code or a key |

- **Kept for:** codes and challenges 1 day, ended sessions 90 days, changes 30 days after their undo ends, events 12 months.
- The client's address is stored only as an HMAC, enough to count by.
- Deleting the account deletes all of it, at once.
- Two requests can prove the same new address in the same moment. Take an advisory lock on the address before creating the account.

## 8. Extras

**Google (web).** Take it only if people ask for it: it brings a Google Cloud project, a third-party script and, in an open source app, a client id for each installation.
- Verify the ID token on the server with `google-auth-library`: signature, issuer, audience, expiry and your own one-time nonce.
- Find the account by Google's `sub`, never by the email alone.
- Trust Google about the email only when `email_verified` is true and Google runs the mailbox: `gmail.com`, or a token with `hd`. For any other address ask for an emailed code once.
- The source app left it out on Android because Google Play's families policy does not allow it in an app for children. That reason applies to you only if yours is one too.

**A TV or another device without a keyboard.** The device shows a QR code and an 8-character code. A phone that is signed in shows the device's name, place and the same code, and approves it after "Is it you?".
- The device collects its session with a secret that is never on its screen. The request lives for 10 minutes and works once.
- A session made this way never counts as fresh, so it can change nothing about the account and let nobody else in.
- Warn when the two are on different networks.

**A store's reviewer.** Google Play wants sign-in details that need no mailbox. If you publish there, one address from the settings may have a fixed code, stored only as a slow salted hash. That session must never count as fresh. Without the setting this way must not exist.

## 9. The API

| Request | Does |
|---|---|
| `POST /auth/v1/start` | Challenges for a passkey (and Google), before anything is pressed |
| `POST /auth/v1/codes` | Sends a code: `sign_in`, `confirm` or `change_email` |
| `POST /auth/v1/codes/:id` | Answers it |
| `POST /auth/v1/passkey` | Signs in or confirms with a passkey |
| `GET /auth/v1/session` | Who is signed in, and whether renewal is due |
| `POST /auth/v1/session/renew` | A new key |
| `DELETE /auth/v1/session` | Signs out |
| `GET /auth/v1/account` | Email, passkeys and devices, for "My account" |
| `POST /auth/v1/account/passkeys/start`, then `POST …/passkeys` | Adds a passkey |
| `PATCH` and `DELETE /auth/v1/account/passkeys/:id` | Renames, removes |
| `DELETE /auth/v1/account/sessions/:id`, or without the id | Ends one device, or all the others |
| `DELETE /auth/v1/account` | Deletes the account |
| `POST /auth/v1/undo` | "It was not me" |

Refusals are codes, and the app has its own words for each: `WRONG_CODE` (with the tries left), `CODE_ENDED`, `TOO_MANY_CODES` (with the seconds to wait), `EMAIL_NOT_VALID`, `EMAIL_NOT_SENT`, `EMAIL_TAKEN`, `PASSKEY_REFUSED`, `FRESH_SIGN_IN_NEEDED`, `SIGNED_OUT`, `UNDO_ENDED`. `EMAIL_TAKEN` may appear only after the code to that address was right.

## 10. Tests that attack

Run them against a real PostgreSQL. Each must fail to get through:

- the sixth try of a code; many tries at once; a used code; a code on another device; a code after 10 minutes;
- a known and an unknown address: the same answer;
- an address that differs by an accent or a full-width letter;
- a request that tries to put its own words into the email;
- a passkey added without a fresh sign-in, for another person, from another origin, without user verification, or with a challenge of another session;
- a passkey answer sent twice, or with a counter that went back;
- an old session key after a renewal, also when the thief renewed first;
- two first uses of a new key at once: nobody is signed out;
- a change to the account with a session that is not fresh;
- a request from another site, and a key sent in the wrong place (a cookie's in a header, an app's in a cookie);
- an undo link used twice, after 7 days, or by the thief after the owner's.

## 11. Because the code is public

- **Nothing here depends on the code being secret.** It depends on the keys in the settings. So never ship a default or an example key that works.
- The service must **refuse to start** when a setting is missing, too short or used twice. Forgetting `NODE_ENV` must mean production, not development.
- Printing the code in the log when there is no email provider is handy for contributors. Allow it only in development.
- Two keys live outside the database: one for the HMACs, one for encryption if you use it. Number them (`2:<new>,1:<old>`), so one can be changed while old values still open. If the public keys are encrypted, losing that key loses every passkey.
- **Trust the client's address only from your own proxy.** Whoever installs the app behind another one must be able to say which. Otherwise anybody can send a made-up address and pass the limits.
- Add a `SECURITY.md` with a way to report a hole privately.
- **Email carries the whole sign-in.** Each installation needs a provider, SPF, DKIM and DMARC. Watch the provider's daily limit: when it is used up, nobody gets in with a code.
- The page needs a strict Content-Security-Policy: `script-src 'self'`, plus only the hosts you really use.

## 12. Order of work

1. Decide: own code or a library (section 1), and the relying party ID (section 3).
2. Tables, the emailed code, sessions, and their attack tests.
3. The sign-in screen and "My account" with the list of devices.
4. "Is it you?", the emails about changes and "It was not me".
5. Passkeys: web first, then Android.
6. The extras, only if somebody needs them.

Do not open to the public before step 4. Until then a stolen account cannot be taken back.

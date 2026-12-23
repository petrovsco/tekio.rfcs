---
title: Fill a lift's sets from another past session
authors: [Peter Petrov]
created: 2026-12-22
last_updated: 2026-12-23
status: in progress
status_note: on tekio.web develop as v2.2.91 (PR #1), chips picked by Peter; waits on his check on staging.
label: feature
---

# RFC 0117: Fill a lift's sets from another past session

## Summary

Picking an exercise on the Weights log form fills its sets from the last time
it was logged. Until the first set is ticked, the form now also offers the
latest session that was mostly strength, hypertrophy, endurance or power, and
the sessions with the most weight and the most volume.

## Motivation

The last session is the right one to follow only while every session has the
same aim. Someone who trains a lift heavy one day and for volume the next gets
the wrong day's numbers, and has to find the right session in Recent and type
it over.

## Goals

- One tap fills the sets from the session worth following or beating today.
- The last session stays the default, so nothing changes for who wants it.
- Each choice shows its date and its sets.

## Non-Goals

- Suggesting which kind of session to do, or raising any number.
- Home's muscle sheet, which still fills from the last session.
- No schema or API change.

## Proposal

**Checklist (doctrine §4).** 1: sharpens capture on Weights, no new read.
2: no more looking up an older session and retyping it. 3: neither: a control
on an existing capture. 4: a whole past session, as logged. 5: no new number:
sessions are sorted by the rep and hold bands the Adaptations read already
uses.

- "Fill sets from" under the exercise name: Last, Strength, Hypertrophy,
  Endurance, Power, Max weight, Max volume. A kind the log holds no session of
  is not shown, and the row is hidden when every choice is the same session.
- A lift from the plan starts with Plan chosen, its targets on the form.
- Ticking the first set hides the row; taking every set back out returns it.
- A session is the one quality most of its sets trained. A tie goes to the
  narrower band, so fives are strength and twenties are endurance.
- Max weight ties go to more reps at that weight, then to the newer session.
- A hold offers Longest in place of the two maximums. An exercise only done at
  bodyweight has neither.

The choice is made in `src/lib/fillFrom.ts` in tekio.web, where the sets were
already filled.

## Rationale

**One quality per session.** The bands overlap at 5 reps and from 15 up, so a
tie counted for both would offer the same 3 × 5 day as Strength and as
Hypertrophy, and picking the other kind would change nothing.

**Chips or a list.** Chips take one tap and two rows of the form. The list
behind "Change" keeps the form as short as it was and shows every session's
sets before the choice, at two taps. Peter picked the chips on 2026-12-23.

## Acceptance

- [x] Picking an exercise still fills the last session's sets.
- [x] Each choice fills that session's sets and shows its date.
- [x] The choice is gone once a set is ticked.
- [x] A planned lift can move to a past session and back to its plan.
- [ ] Peter has checked it on staging.

## Unresolved questions

None.

---
title: Show the body map before and after in the finish dialog
authors: [Peter Petrov]
created: 2026-12-05
last_updated: 2026-12-05
status: in progress
status_note: built on branch claude/project-thread-0bdlj0 of tekio (v2.2.88); Home's 14-day window of 20 confirmed by Peter 2026-12-05; a screenshot is with him for a direction check.
label: feature
---

# RFC 0115: Show the body map before and after in the finish dialog

## Summary

When the last set of a lift, or of every lift of a superset, is ticked, the
Weights tab asks "Finish it?" in a dialog (tekio v2.2.68, v2.2.73). That dialog
now also shows Home's body map twice, side by side: the muscle read **before**
this entry and **after** it. The muscles the entry reaches are edged in ink on
both, and under the maps a row per reached muscle gives its weighted sets in
the muscle window, before → after ("Target is 20"). Two lines then name the
muscle-linked quality the sets mostly trained: this entry's, and the window's.

![](0115/1-superset-dialog.png)

## Motivation

The finish question is the moment a lift turns into stimulus, and until now the
app answered it with a sentence about ticks. What the person wants to know then
is what the work did to the read the app is built around: which muscles moved,
and how far each is now from its target. Today that answer is two taps away, on
Home, after the dialog has gone.

## Goals

- The dialog shows the read before and after the entry, from the same
  accounting as Home's map: `muscleStates` over `MUSCLE_WINDOW_DAYS`, against
  `MUSCLE_SET_TARGET`, prime movers a whole set and synergists half.
- A muscle the entry reaches is visible even when its shade band does not move.
- The numbers name the window and the target on screen.
- A superset is read as one: the before excludes every lift of it, the after
  includes them all.

## Non-Goals

- No new number. The window, target and level weights are Home's; nothing is
  counted differently here (no `## Grounding` needed: `/ground` exemption 2, a
  shape change that makes no new claim).
- The "N sets aren't ticked" question and the plain Save path are unchanged.
- No callouts or legend in the dialog's maps; they are Home's job.

## Proposal

- `GapMap` gains `compact` (figures only, no callouts, no legend, viewBox
  cropped to the two figures) and `trained` (a set of muscles edged in solid
  ink, drawn like the planned edge of RFC 0098 but in the commit colour).
- `FinishMaps` (Weights tab) takes the two `MuscleState[]` reads, works out the
  muscles whose sets rose, and draws the pair plus the rows, most moved first,
  at most six.
- `WeightsTab` computes both reads once when the question opens: the log
  without the lifts' entries, and the log with the lifts as the form holds
  them (the last tick's write may still be in flight). Read date is today, as
  Home's.
- Under the rows, "This exercise / superset: mostly <quality>, N of M sets" and
  "Last 14 days: mostly <quality>, N of M sets", from `muscleStimulus`'s plain
  per-quality set counts (rep bands as the Adaptations read classifies them; a
  set counts for every quality its band covers, so 6-rep sets count as both
  strength and hypertrophy). Ties are named together. Added at Peter's ask,
  2026-12-05, with the caption changed to "Target is 20".
- With no muscle reached (a lift with no muscle links yet) the dialog is as
  before.

## Rationale

- **Form, not log, for "after".** Ticks write in the background; reading the
  store could show the after one set short.
- **Ink edge on both maps.** A four-band ramp means one exercise often leaves a
  muscle in its band (6 → 9 of 20 stays in the 35–70 % band). The edge says
  where the work landed; the shade and hatch say what it did.
- **Home's 14-day window, not a new one.** The request named "sets per 20
  days"; the map's shading is the 14-day count against 20, and digits that
  disagree with the shading next to them would be a second read of one fact.
  Peter confirmed this on a card, 2026-12-05.

## Acceptance

- [ ] Ticking the last set of a lift shows Before and After maps and the
      per-muscle rows in the finish dialog.
- [ ] A superset's dialog counts every lift of it in After and none in Before.
- [ ] The rows' numbers equal Home's muscle sheet for the same muscle after the
      entry is finished.
- [ ] The dialog names the quality mostly trained by the entry and over the
      last 14 days.
- [ ] A lift with no muscle links shows the dialog as before.
- [ ] Checked on a 412 px phone on staging.

## Unresolved questions

None. The window and target are Home's (Peter, 2026-12-05).

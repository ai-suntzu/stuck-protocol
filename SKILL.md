---
name: stuck-protocol
description: >-
  Rescue routine for a stuck work item. Use when an agent repeats near-identical calls, spends too
  long on one item, or the user says an agent or session "looks stuck". Freezes the item, runs a
  cheap diagnosis, then routes to re-plan / park / justified-continue. Bounded: one re-plan max.
---

# Stuck Protocol

Codifies a manual rescue ritual (halt, diagnose cheaply, decide) so it runs the same way every
time without anyone watching.

## Trigger

- A watchdog or hook warns about repeated calls or too long on one item, OR
- the user says something like "this looks stuck" or "why is this still running", OR
- you notice it yourself: several attempts at the same thing without new information.

## Hard rule: freeze first

The moment the protocol starts: **no more attempts at the stuck item.** Not one more retry "that
might work". The next action is diagnosis, nothing else.

## Step 1: Snapshot (no agents, three lines max)

1. What is the item's done-when (from the plan or task)?
2. What was tried, how many times?
3. What changed between attempts? ("Nothing" is itself the diagnosis: looping.)

## Step 2: Diagnosis (cheap)

Launch ONE small-model sub-agent with the snapshot and the recent evidence (error output, files
touched). It classifies the stall as exactly one of:

| Verdict | Meaning | Signal |
|---|---|---|
| **LOOPING** | Same action repeated, no new information | Attempts differ only cosmetically; same error each time |
| **BLOCKED** | Missing input, permission or resource no retry can conjure | Error names something absent (file, credential, network, approval) |
| **SLOW-BUT-PROGRESSING** | Real forward motion, item sized wrong | Each attempt gets measurably further |

It reports: verdict, one line of evidence, and (if LOOPING) the assumption the loop keeps re-trusting.
Escalate to several reviewers only if the verdict is UNCLEAR or the item is high-stakes (money,
production, someone's data).

## Step 3: Route (exactly one)

- **LOOPING: re-plan once.** Rewrite the approach with the broken assumption named and removed. If
  the re-planned attempt also stalls, go straight to park.
- **BLOCKED: park.** Mark the item blocked with what is missing, what was tried, and what the user
  must provide. Move to the next item.
- **SLOW-BUT-PROGRESSING: continue with justification.** Record the evidence of progress and a new
  explicit time budget ("+30 min, then park regardless").

## Step 4: Record

Append one line to the state file or log:
`[stuck-protocol] <item> | verdict: <LOOPING|BLOCKED|SLOW> | route: <re-plan|park|continue +budget> | <evidence>`

## Bounds (non-negotiable)

- One re-plan per item, ever. A second stall after a re-plan = park.
- Diagnosis is read-only: the diagnoser never edits the work.
- Parking is success, not failure: a parked item with a clear blocker note costs minutes; a ground
  loop costs hours.

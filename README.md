# kristo-aac

Offline, low-cost communication aid for a friend with severe motor impairment.

He cannot speak, but he can move his eyes (up / down) and smile with the left side of his face ("nyengir kiri"). Today his family reads letters A-Z and he signals "yes" with a glance. This project investigates a faster, lower-effort way for him to produce speech — in Indonesian, offline, on cheap hardware.

**Status:** research phase. Nothing is built, purchased, or promised yet.

## What success looks like

- Measured in **words per minute at low fatigue**, with a low error rate and easy correction.
- Runs **offline** on a laptop (first target) or a Raspberry Pi 5 (later, if portability is needed).
- Speaks **Indonesian** with an offline neural voice (Piper has an id_ID voice).
- He can always stop, correct, or spell letter-by-letter. Prediction must never trap him.

## What is known about his input (from his brother, 26 Dec 2026)

- Eyes: up and down (not confirmed as full four-direction).
- Face: a one-sided grimace / smile, left side only.
- He can laugh; he cannot speak.
- Mostly in bed; family moves him around.

These are unverified for repeatability, timing, and fatigue. **Measure first.**

## Non-goals

- No medical claims. This is a communication aid, not a cure or a therapy.
- No patient photos, medical records, or personal identifiers in this repository.
- No purchases, orders, or hardware commitments without the owner's explicit approval.

## Layout

- `docs/inputs.md` — known abilities and what must be measured.
- `docs/brief.md` — the research mandate given to project sessions.
- `docs/AGENTS.md` — rules every session here follows.

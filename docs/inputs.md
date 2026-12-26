# Inputs — what Kristo can do, and what we must measure

Source: WhatsApp chat between the owner and Kristo's brother (Mas Ndhika), 2026-12-26.

## Reported abilities (unverified)

| Channel | Reported | Known limits |
| --- | --- | --- |
| Eyes | moves eyes up and down | left/right not confirmed; steadiness and dwell time unknown |
| Face | "nyengir" — grimace / smile, **left side only** | repeatability, effort, and fatigue unknown |
| Voice | laughs, cannot speak | — |
| Body | mostly in bed; family moves him | any finger, hand, or toe movement unknown |

## Why this matters for design

- Up/down gives **two** discrete signals, not four. Horizontal gaze is unconfirmed.
- A one-sided grimace is a **third** signal, detectable with face-landmark asymmetry, but may be tiring and may be confusable with a natural smile.
- Two or three reliable signals change the interaction model completely: a 3-switch scheme (next / select / back) or a continuous one-axis cursor are both viable. A single switch would force slow scanning.

## Must measure before any UI decision

1. **Reliability** — for each of look-up, look-down, grimace: hits out of 20 attempts.
2. **Hold time** — can he hold a gaze on a target for ~1 second without drifting?
3. **Latency** — time from prompt to his response.
4. **Fatigue** — does accuracy drop after 5 minutes? after 10?
5. **False positives** — do natural movements (blinks, laughter, swallowing) trigger the signal?
6. **Camera setup** — best distance, angle, lighting, and screen position for a webcam.

## Calibration protocol (to be written by the research session)

A short, family-run test: the screen lights a target, the webcam records whether his response matches, and the test reports hit rate per channel. Ten to fifteen minutes, repeatable on different days, no code changes needed between runs.

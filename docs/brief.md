# Research mandate (Phase 0)

Goal: make it fast and low-effort for Kristo to produce Indonesian speech with the movements he actually has — eyes up/down and a left-sided grimace. One metric decides everything: **words per minute at low fatigue, with cheap error correction**.

You are the research session. **Do not build the product.** Produce evidence and a decision-ready recommendation.

## Known context

- Cannot speak; laughs; mostly in bed; family moves him.
- Eyes: up and down (horizontal unconfirmed). Face: left-sided "nyengir" grimace. Any finger/hand movement: unknown.
- Today his family reads letters A–Z and he signals yes with a glance. That is the baseline to beat.
- The owner's ideas (LLM prediction, Raspberry Pi, buttons) are **inputs, not requirements**. You decide the interaction model from evidence.

## Deliverables (all in `docs/`, dated, with links)

1. **`calibration.md`** — a family-runnable protocol (10–15 min) that measures, per channel: hit rate out of 20, hold time, latency, fatigue over 10 minutes, false positives from blinks and laughter, and best camera/lighting setup. Include the exact test design and the pass/fail thresholds for each channel to count as "reliable".
2. **`survey.md`** — current existing solutions with licence and link: OptiKey, Dasher, open AAC projects (CBoard, PiCom, AsTeRICS), webcam gaze (tgaze, EyeTheia, Peekr, Ocula), face-blendshape detection (MediaPipe), and any recent work on LLM-assisted gaze/switch typing (e.g. the ALS eye-gaze typing line of research). For each: what it does, licence, platform, known accuracy/speed, and whether it can be reused.
3. **`options.md`** — three architecture options, each with a rupiah budget table (hardware, licences, assembly), expected words-per-minute class, risks, and maintenance burden. At minimum: (a) laptop-first, (b) Raspberry Pi 5 portable with screen + camera + battery, (c) laptop plus a physical switch/button as a reliability fallback.
4. **`ethics-risks.md`** — consent and dignity, fatigue, false positives, what happens when the model is wrong, data privacy for a person in bed at home, and the role of his doctor/therapist. No medical claims.
5. **`questions.md`** — five questions for his brother that only a person in the room can answer.

## Allowed in this phase

- Reading, searching current sources, and citing them.
- A throwaway browser calibration demo (webcam + MediaPipe, local only) **only if** it genuinely de-risks the protocol. If you build it, put it in `experiments/` and keep it small and offline.
- A budget table in Indonesian rupiah using current retail listings you can cite.

## Not allowed

- Purchasing anything, creating accounts, promising performance, or writing the real app.
- Any photo, video, or personal data of Kristo in the repository.
- Depending on internet access at runtime.

## Reply format

Under 800 words: what you verified (with links), the recommended option and why, the budget headline, the five questions, and the first three things to do next.

# AGENTS.md — kristo-aac

## What this is

An offline, low-cost AAC (augmentative and alternative communication) aid for Kristo, a friend who cannot speak and has very limited movement: eyes up/down and a left-sided grimace. The output is Indonesian speech. This repository is in **research phase**.

## Non-negotiables

1. **Measure before designing.** No UI decisions until a calibration test shows which signals he actually controls, how reliably, and how quickly they fatigue.
2. **Offline by default.** The device must work with no internet. Any online model or API is an option to be justified, never a default.
3. **Indonesian first.** Text prediction, menus, and speech output in Indonesian. Javanese only if he asks for it.
4. **Never trap the user.** Always a letter-by-letter fallback, always a way to stop or erase. A wrong prediction must cost one small gesture, not a restart.
5. **Dignity.** The device is his. He controls volume, speed, and when it speaks. No childish UI, no pity language.
6. **No patient data.** No photos, videos, medical records, addresses, or full names beyond "Kristo" in this repo. Test recordings stay local and are never committed.
7. **No purchases or commitments.** Hardware orders, licences, and payments need the owner's explicit approval.
8. **No medical claims.** This is a communication aid, not a cure. Recommend that his doctor or therapist sees the result; never promise recovery of speech.
9. **Licences stay clean.** Every model, voice, icon, and dataset must be redistributable (MIT / Apache / OFL / CC0 or similar). Record the licence in `docs/`.
10. **Docs first.** Every significant decision goes in `docs/` with the evidence and the date. Two-minute note beats memory.

## Working style

- Optimise the one metric: **words per minute at low fatigue**, with error correction that does not cost more than the mistake.
- Prefer boring, proven parts: laptop, webcam, USB speaker, Piper TTS. A Raspberry Pi 5 comes only if portability is a real need.
- Verify current facts before asserting them. Frameworks, models, and prices change; this project cannot afford a confident wrong answer.
- Keep the interface minimal. If a button does not measurably help, remove it.

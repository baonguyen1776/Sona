# Sona · Feasibility proposal

**Decision:** After five days of testing, is there enough evidence for one developer to spend 15 working days building a prototype?

**Status:** Research in progress. No technology stack, voice provider or budget has been selected.

## Problem and scope

A Vietnamese speaker may be able to follow an English call with captions but still struggle to answer in time. Sona would let them reply in Vietnamese while the other participant hears an English translation that sounds like the speaker. The other participant would not need to install anything.

Test one-to-one calls in Zoom for macOS and in Google Meet on the same Mac. Record the Zoom version and the browser name and version. Evaluate each meeting app separately.

| Direction | Proposed behavior |
| --- | --- |
| English → Vietnamese | Keep the original audio audible. Show Vietnamese captions in a floating window the user can dismiss. Exclude Sona's own replies from the captions. |
| Vietnamese → English | Hold a key to speak privately. On release, send only the synthesized English translation through the virtual microphone. Esc stops playback and clears queued speech. |
| Failure | Show the error and stop sending audio. Never switch automatically to the physical microphone. |

**Design constraint:** Prefer local processing where practical. Keep operating-system permissions, audio capture and virtual microphone routing separate from speech recognition and translation so the latter can be reused on Windows later.

**Out of scope for the first prototype:** Windows and mobile builds, a meeting service, bots, group speaker identification, accounts, billing and model training. Test optional summaries only if the calling experience works.

## Proposed audio paths

The diagram shows the intended behavior, not a chosen implementation. The meeting app must use the virtual microphone. The physical microphone feeds only the push-to-talk buffer.

```mermaid
flowchart TD
    Remote["Remote participant"] -->|English audio| Meeting["Zoom or Google Meet"]
    Meeting -->|Incoming audio only| Capture["Meeting audio capture"]
    Capture --> Captions["English to Vietnamese captions"]
    Captions --> Screen["Local display"]

    Mic["Physical mic"] -->|Hold to speak| PTT["Push-to-talk buffer"]
    PTT -->|Release| Translate["Vietnamese to English"]
    Translate --> Voice["Authorized voice synthesis"]
    Voice --> Gate{"Playback allowed?"}
    Cancel["Esc or fault"] -->|Block and clear queue| Gate
    Gate -->|Yes| Virtual["Virtual mic"]
    Gate -->|No| Silence["Silence"]
    Virtual -->|Translated audio only| Meeting
    Meeting -->|English reply| Remote
```

The playback gate can stop Sona's output, but it cannot stop a meeting app from selecting the physical microphone on its own. The device-loss test must therefore check what the other participant actually hears.

## First five days · v0.0.1 — Feasibility

Use existing tools and manual measurements first. At the end of five days, decide whether to proceed, even if some tests are incomplete. The table lists targets, not results. For each experiment, record the setup, sample count, outcome, limitations and decision in its issue under the [feasibility milestone](https://github.com/baonguyen1776/Sona/milestone/1).

| Day | Experiment | Evidence required |
| --- | --- | --- |
| 1 | Isolate incoming and outgoing audio | In each meeting app, the listener hears the test sample and no original microphone audio. Incoming capture excludes unrelated audio and Sona's own replies. |
| 2 | Compare personal and stock voices | Two independent listeners rate ten matched pairs. The personal voice must average at least 4/5 for identity and at least 4/5 for intonation. |
| 3 | Check meaning and caption delay | In each app, preserve meaning in 10/10 examples **in each direction**. For at least 9/10 incoming examples, display a meaningful Vietnamese fragment within 1 second of English speech onset at the Mac. |
| 4 | Time the complete reply | In each app, test 20 personal-voice replies of 3–8 seconds each. The listener must hear English within 2 seconds of key release in at least 18/20 trials. |
| 5 | Test failures and assess cost | Repeat each fault twice per app. Report leaks, feedback, failed cancellations and stale replies separately. Record peak memory, CPU use and variable cost per call hour. |

### Day 1 · Start without an AI model

1. Join a private call on the Mac and a second device. Use headphones to prevent acoustic leakage. Mute the second device's microphone.
2. On the Mac, select the virtual microphone in the meeting app and leave it unmuted. Route a synthetic English sample to that input only, not to the speakers.
3. While the sample plays, say a distinct Vietnamese test phrase into the physical microphone. The listener on the second device must hear the English sample but not the Vietnamese phrase.
4. Stop the sample and repeat the phrase. The listener must now hear silence. Silence in both steps means the test did not establish a working audio path.
5. Unmute the second device and send English speech to the Mac. Verify that the Mac captures the incoming speech but not the virtual microphone output. Test unrelated audio in another app and, for Meet, in another browser tab.
6. Record the devices, selected inputs, app versions and observations. Repeat the procedure in the other meeting app.

### Controls for days 2–5

- **Day 2 · Voice:** Use the same English lines for both voices. Give each listener the authorized Vietnamese references and 20 randomized, unlabeled English clips. Both listeners must know the speaker's voice and score independently. Rate identity (1 = unrecognizable, 5 = clearly the same person) and intonation (1 = very different, 5 = closely matches the original delivery). Report both voices separately. Two listeners provide preliminary evidence only.
- **Day 3 · Meaning and captions:** Mark the required facts, conditions and intent before testing. Have a bilingual reviewer check every final translation. Fail any missing translation, reversed negation, changed quantity or deadline, or invented commitment. Score timing separately. The clock stops at the first meaningful Vietnamese text on screen, not the English transcript. Count missing captions as misses.
- **Day 4 · Replies:** Use a common clock for key release and the first intelligible English word at the receiving device. Do not use API response time. Count timeouts and missing replies as misses. Report stock and personal voices separately.
- **Day 5 · Faults:** Test Esc during queued and active playback, network loss and recovery, translation failure, denied microphone access, headset changes, loss of the virtual microphone and overlapping speech. Check that cancellation stops output, recovery never replays stale speech and neither Sona nor the meeting app falls back to the physical microphone.

**Stop conditions for all tests:** Stop and fail the setup if the original microphone leaks, unrelated audio enters the capture, feedback occurs, cancellation fails or a stale reply plays. Fix the cause and repeat the affected tests before proceeding. If isolation requires a dedicated browser, document that restriction and retest it.

### Test utterances

These examples illustrate how to score meaning. Complete the set of ten lines per direction before measuring. Use the same inputs across providers and meeting apps.

| Input | What must survive translation |
| --- | --- |
| “Nếu API chưa sẵn sàng thì tôi chưa thể cam kết giao vào thứ Sáu.” | The speaker cannot commit to Friday delivery if the API is not ready. No delivery promise is made. |
| “Tăng từ 15 lên 50 người dùng, không phải 500.” | From 15 to 50 users, not 500. |
| “Don't deploy before 3 PM Singapore time.” | The prohibition, the time and the time zone. |
| “Could you review PR 42 by Thursday?” | A request to review PR 42, not merge it. Thursday is the latest acceptable day, not the only one. |

### Data and cost limits

- Use synthetic material first. Inform participants before capture. Check provider access, licensing, commercial terms, retention and deletion before using personal audio. Do not retain meeting audio by default.
- Before the voice comparison, obtain explicit consent for voice modeling. Require separate authorization before transferring any private audio to an external service. Verify how to delete samples and profiles locally and at the provider. If a prerequisite is missing, mark the dependent trials BLOCKED.
- Keep samples, profiles, transcripts and raw logs out of this public repo and its issues. Delete temporary samples, profiles and derived clips after evaluation, including provider copies. Report only aggregate results and deletion status.
- Set two limits with the maintainer: **total trial spend** (pending; no paid tests without approval) and **maximum variable cost per call hour** (pending; no cost PASS without this limit). Unpriced or unapproved costs are BLOCKED, not zero.
- Record actual usage, pricing date, model, speaking minutes and elapsed call duration. Divide metered charges for the measured calls by their elapsed hours, including silence. Report fixed fees and one-time setup costs separately.

## Decision after day 5

| Result | Next action |
| --- | --- |
| PASS | Proceed only if both meeting apps pass routing, meaning, timing and fault tests, the personal voice passes both ratings, and costs are within the approved limits. Record any limitations. |
| FAIL | Stop on raw mic leakage. For other missed thresholds, isolate the failing stage and retest before adding features. |
| BLOCKED | Record the missing permission, device, budget or provider access. Unavailable access does not prove technical failure. |
| INCONCLUSIVE | Repeat with controlled inputs or more observations. A stock voice is a baseline, not evidence that personal voice works. |

Missing personal-voice access blocks the voice comparison and the personal-voice reply test. Routing, translation and caption tests can continue independently. A prototype limited to a stock voice or one meeting app requires an explicit scope decision; it is not a full pass.

## Remaining 15 working days · conditional plan

| Days | Milestone | Exit check |
| --- | --- | --- |
| 6–10 | v0.1.0 — Core Translation | One complete call in each validated setup with captions, push-to-talk, cancel and visible error states. |
| 11–14 | v0.2.0 — Personal Voice | Add consent, voice preview and profile deletion. Repeat the voice and timing tests in the integrated app. |
| 15–16 | v0.3.0 — Meeting Intelligence | Only if core checks hold: opt-in summary from fictional dialogue. Separate decisions from proposals and link action items to source lines. Otherwise defer. |
| 17–20 | v1.0.0-beta | Run a 30-minute call on each supported setup. Repeat fault checks, document limitations and package a closed trial only if critical checks pass. |

[Back to Sona](../README.md)

# Sona · Feasibility proposal

**Decision to make:** Should one developer spend the next 15 working days building a prototype after a five-day feasibility study?

**Status:** Proposed. No experiments have been reported. The technology stack, voice provider and budget are not yet fixed.

## Problem and scope

A Vietnamese speaker can follow some English calls with captions, but answering a question under time pressure is harder. Asking a client to install a new meeting tool creates another barrier. Sona should work on the speaker's Mac while the client stays in their usual meeting app.

The first test is a one-to-one call on Zoom for macOS and Google Meet in a named browser. Record the browser version. Passing one setup says nothing about another.

| Direction | Proposed behavior |
| --- | --- |
| English → Vietnamese | Keep the original audio audible. Show a floating, dismissible Vietnamese caption. Do not turn Sona's own output back into captions. |
| Vietnamese → English | Hold a key to speak privately. On release, translate and synthesize English into the meeting's selected virtual mic. Esc cancels queued and active speech. |
| Failure | Show the fault and stop sending audio. Never switch to the physical mic automatically. Test what the meeting app itself does when a device disappears. |

**Not in the first prototype:** a meeting service, bots, group speaker identification, Windows, mobile, accounts, billing or model training. Optional summaries are a separate experiment, not a prerequisite for testing calls.

## Proposed audio paths

This diagram describes behavior to test, not an implementation. Only the local participant installs Sona. The meeting app must select the virtual mic; there is no direct route from the physical mic to the call.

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

The playback gate represents the decision to send audio. Cancellation and faults must stop active output and discard pending speech. If the meeting client switches to a physical mic on its own, the gate cannot protect that path. Day 5 tests that case on the receiving device.

## First five days · v0.0.1 — Feasibility

Use one research issue per experiment in the [feasibility milestone](https://github.com/baonguyen1776/Sona/milestone/1). Report the setup, sample count, result and decision there. Use existing tools and manual measurements first. The five days are a time limit, not a promise of a working demo. All thresholds below are proposed, not measured.

| Day | Experiment | Evidence needed | Initial status |
| --- | --- | --- | --- |
| 1 | Isolate meeting audio and route a virtual mic | Test both platforms using the procedure below. Check provider access, terms, retention and deletion before using personal audio. | Not run |
| 2 | Compare personal and stock voices | Two people familiar with the speaker independently rate the same ten English lines in both voices (20 clips per listener), randomized and unlabeled. Report both voices separately. Target a personal-voice mean ≥ 4/5 for **each** of identity and intonation. | Not run |
| 3 | Check bilingual meaning and caption delay | Test ten examples in each direction on each platform. No reversed negation, changed amounts, deadlines or invented commitments. On each platform, at least 9/10 incoming lines show a meaningful Vietnamese fragment within 1 s of English speech onset at the Mac. | Not run |
| 4 | Measure the complete reply path | On each platform, run 20 short replies (3–8 seconds of speech) using the personal voice. At least 18/20 must start at the receiving device within 2 s of key release. Count timeouts and missing replies as misses. | Not run |
| 5 | Repeat fault cases and decide | Run each fault case below twice per platform. Report leaks, replay and feedback separately. Estimate cost per call hour and record peak memory and CPU use. | Not run |

### Day 1 · Start without an AI model

1. Join a private test call with a Mac and a second device. Use headphones to prevent acoustic leakage. Keep the second device muted during outbound checks.
2. Select a virtual microphone in the meeting app. Leave the Mac unmuted and the second device muted. Route a synthetic English sample to that input only, not to the speakers.
3. While the sample plays, say a distinct Vietnamese test phrase into the physical mic. Confirm at the second device that the English sample arrives and the Vietnamese phrase does not.
4. Stop the sample and repeat the phrase. The receiver must hear silence. Silence during step 3 alone is not a pass.
5. Reverse direction: unmute the second device and send English speech to the Mac. Confirm the Mac can capture it without capturing Sona's output. Try unrelated audio in another app and another browser tab. Record any inability to isolate the meeting.
6. Repeat for the other platform. Record app versions, devices, input selections and observed behavior. If any private speech leaks, stop and fix routing before using real voice samples.

### Controls for days 2–5

- **Voice (day 2):** Use the same translated English text for both voices. Listeners score identity (1 = unrecognizable, 5 = clearly the same person) and intonation (1 = very different, 5 = closely matches the original delivery). Provide the authorized Vietnamese reference for each line. Two listeners give preliminary evidence, not a general quality claim.
- **Meaning (day 3):** Before testing, mark required facts, conditions and intent for each line. Have a bilingual reviewer check all final translations. A missing translation or changed requirement fails that case. Require 10/10 correct per direction per platform, independently of caption timing.
- **Faults (day 5):** Test Esc during queued and active playback, network loss and recovery, denied mic access, headset changes, virtual-device loss and overlapping speech. Verify that cancellation stops output and that recovery never sends stale audio. No automatic physical-mic fallback is allowed, even if the meeting client initiates it.
- **Stop conditions:** Raw mic leakage, unrelated audio capture, feedback loops, failed cancellation or stale replay fail the affected setup. Stop immediately on a privacy breach. Fix and repeat before proceeding. If isolation needs a dedicated browser, record that restriction and retest it.

### Test utterances

| Input | What must survive translation |
| --- | --- |
| “Nếu API chưa sẵn sàng thì tôi chưa thể cam kết giao vào thứ Sáu.” | Delivery on Friday is conditional, not promised. |
| “Tăng từ 15 lên 50 người dùng, không phải 500.” | From 15 to 50 users, not 500. |
| “Don't deploy before 3 PM Singapore time.” | The prohibition, the time and the time zone. |
| “Could you review PR 42 by Thursday?” | A request to review, not merge; PR number and deadline. |

Complete the test set before measuring. Keep inputs fixed across providers. For timing, observe key release and the first intelligible English word at the receiving device on a common clock. Do not substitute API response time. Report counts separately for Zoom and Meet and for stock and personal voices.

### Data and cost limits

- Use synthetic material first. Inform participants before capture. Before day 2, obtain explicit consent for voice modeling, separate authorization for any external transfer of private audio, and verify how to delete samples and profiles locally and at the provider. If unavailable, mark dependent trials BLOCKED. Do not retain audio by default.
- Keep samples, profiles, transcripts and raw logs out of this public repo and its issues. Delete temporary samples, profiles and derived clips after evaluation, including provider copies. Report only aggregate results and deletion status.
- Set two limits with the maintainer: **total trial spend** (pending; no paid tests without approval) and **maximum variable cost per call hour** (pending; no cost PASS without this limit). Unpriced or unapproved costs are BLOCKED, not zero.
- Record actual usage, pricing date, model, speaking minutes and elapsed call duration. Divide metered charges for the measured calls by their elapsed hours, including silence. Report fixed fees and one-time setup costs separately.

## Decision after day 5

| Result | Next action |
| --- | --- |
| PASS | Proceed only if both platforms pass routing, meaning, timing and fault tests, the personal voice passes both ratings, and costs are within the approved limits. Record any limitations. |
| FAIL | Stop on raw mic leakage. For other missed thresholds, isolate the failing stage and retest before adding features. |
| BLOCKED | Record the missing permission, device, budget or provider access. Unavailable access does not prove technical failure. |
| INCONCLUSIVE | Repeat with controlled inputs or more observations. A stock voice is a baseline, not evidence that personal voice works. |

Missing personal-voice access blocks days 2 and 4, but independent routing tests can continue. A smaller prototype using a stock voice or one platform requires an explicit scope decision. Do not silently count it as a full pass.

## Remaining 15 working days · conditional plan

| Days | Milestone | Exit check |
| --- | --- | --- |
| 6–10 | v0.1.0 — Core Translation | One complete call in each validated setup with captions, push-to-talk, cancel and visible error states. |
| 11–14 | v0.2.0 — Personal Voice | Add consent, voice preview and profile deletion. Repeat the voice and timing tests in the integrated app. |
| 15–16 | v0.3.0 — Meeting Intelligence | Only if core checks hold: opt-in summary from fictional dialogue. Separate decisions from proposals and link action items to source lines. Otherwise defer. |
| 17–20 | v1.0.0-beta | Run a 30-minute call on each supported setup. Repeat fault checks, document limitations and package a closed trial only if critical checks pass. |

[Back to Sona](../README.md)

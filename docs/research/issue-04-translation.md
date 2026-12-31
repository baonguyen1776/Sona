# Sona #4 · Interim translation and live caption feasibility report

[Issue #4](https://github.com/baonguyen1776/Sona/issues/4) · [Feasibility proposal](../PROPOSAL.md) · Date: 2026-12-31

**Result: `INCONCLUSIVE` — keep Issue #4 open.** Local capability checks and an in-memory `EN → VI` live-caption proof of concept (Brave → Core Audio Process Tap → Apple `SpeechTranscriber` → Apple `TranslationSession`) succeeded qualitatively. Formal 10-case meaning preservation and `≤ 1 s` onset-to-caption timings have not yet been executed in live Google Meet or Zoom calls, and Vietnamese speech recognition (`VI → EN`) is not supported by Apple `SpeechTranscriber` on this Mac.

## Objective and hypothesis

Evaluate whether local speech recognition and translation can preserve critical meeting meaning (conditions, negations, quantities, deadlines, time zones, and intent) in both directions while rendering a meaningful Vietnamese caption fragment within 1 second of incoming English speech onset.

Hypothesis: an on-device recognition and translation pipeline fed directly from Core Audio Process Tap buffers in RAM can meet the caption latency and meaning targets without writing meeting audio to disk or falling back to the physical microphone.

## Test environment

- **Host:** Apple Silicon MacBook Air (`arm64`), macOS `27.2.1` (`26B131`), macOS SDK `27.3`, Swift `6.4.4`, Xcode.
- **Browser (Meet PoC):** Brave Browser `159.1.101.66` (dedicated-browser constraint established in [Issue #2](https://github.com/baonguyen1776/Sona/issues/2)).
- **Audio output:** MacBook Air built-in speakers (`48 kHz`) during the `2026-12-31` in-RAM PoC check; Bluetooth headset compatibility (`HAVIT LIFE NC01H`) via tap-only private aggregate device carried over from `#2`.
- **Isolation:** Experimental macOS capture code lives in an isolated local checkout of `AudioCap` (`BSD-2-Clause` base) and is not committed to this repository.

## Success criteria

From the [feasibility proposal](../PROPOSAL.md) and [Issue #4](https://github.com/baonguyen1776/Sona/issues/4), evaluated **separately** for Google Meet and Zoom:

| Criterion | Pass threshold (per meeting app) |
| --- | --- |
| `EN → VI` meaning preservation | `10/10` synthetic cases preserve required facts, conditions, negation, numbers, deadlines, and intent |
| `VI → EN` meaning preservation | `10/10` synthetic cases preserve required facts, conditions, negation, numbers, deadlines, and intent |
| Incoming caption latency (`EN → VI`) | `≥ 9/10` utterances show a meaningful Vietnamese fragment within `1 s` of English speech onset at the Mac |

## Proposed PoC architecture (in-RAM `EN → VI` caption path)

This diagram describes the experimental `EN → VI` caption path tested locally in the isolated PoC; it is not a finalized production architecture.

```mermaid
flowchart TD
    Brave["Brave Browser (dedicated to Meet)"] -->|"48 kHz stereo Float32"| Tap["Core Audio Process Tap (bundleID prefix match)"]
    Tap -->|"copy inside IO callback"| Conv["AVAudioConverter in RAM (16 kHz mono Int16)"]
    Conv -->|"bounded queue (50 buffers)"| ASR["Apple SpeechTranscriber (en-US, volatile + fastResults)"]
    ASR -->|"updates by utteranceID"| Feed["LiveCaptionFeed actor"]
    Feed -->|"coalesced latest hypothesis"| Trans["Apple TranslationSession (en -> vi, highFidelity)"]
    Trans --> UI["Local Caption UI (RAM only, max 25 lines)"]

    Missing["Missing local model or asset"] -->|"halt start (no auto-download)"| Err["Explicit error state"]
    Stop["Stop or source disconnect"] -->|"invalidate tap, cancel tasks, zero meter"| Idle["Idle (no mic fallback, no disk writes)"]
```

## Actual results

### 1. Local capability checks (`2026-12-30` and `2026-12-31`)

| Check | Observation | Interpretation |
| --- | --- | --- |
| Apple `SpeechTranscriber` availability | `isAvailable == true` | Ready for English testing. |
| English recognition (`en-US`) | 9 English locales supported and installed; preferred input `16 kHz, 1 ch, Int16`; `prepareToAnalyze(in:)` took `115 ms` (`2026-12-30`, startup only) | PASS for local readiness only. |
| Vietnamese recognition (`vi`) | No Vietnamese locale listed as supported or installed | FAIL for Apple `SpeechTranscriber` as sole recognizer (`VI → EN` needs a multilingual candidate). |
| Apple `Translation` (`en → vi`, macOS `26.4+`) | `highFidelity`: `installed`; `lowLatency`: `supported` (not installed) | On-device `en → vi` works with `highFidelity`; `lowLatency` is not installed yet. |

### 2. Text-only on-device `TranslationSession` timing (`2026-12-31`, `highFidelity`, `en → vi`)

Measured via `xcrun swift` on synthetic English test phrases with `ContinuousClock`. These are **text-only translation call durations**, not end-to-end speech-onset-to-caption latency.

| Call | Input type (synthetic) | Duration |
| --- | --- | ---: |
| 1 (cold warmup) | Short greeting (`"Hello."`) | `1049.6 ms` |
| 2 (warm) | 1-word fragment | `151.6 ms` |
| 3 (warm) | 2-word fragment | `165.1 ms` |
| 4 (warm) | Short prohibition sentence | `260.2 ms` |
| 5 (warm) | Conditional release sentence | `387.5 ms` |

### 3. In-RAM Brave → caption PoC (`2026-12-31`, isolated `AudioCap` build)

- **Build check:** `xcodebuild -scheme AudioCap -configuration Debug build` reported `BUILD SUCCEEDED`.
- **Zero persistence / logging check:** `grep` confirmed no `AVAudioFile` or application-support audio directory creation remains in the capture path; recognized speech and translated captions are not logged.
- **Qualitative runtime check (maintainer):** With Brave Browser selected as the tap source, the PoC captured live audio in RAM, displayed the live input level meter, transcribed English speech, and rendered Vietnamese captions live.
- **Key technical findings:**
  1. **Per-app `AssetInventory` reservation:** `xcrun swift` already held an `en_US` reservation, whereas a separate sandboxed app bundle required calling `AssetInventory.reserve(locale:)` before `AssetInventory.status(forModules:)` reported `.installed`.
  2. **Live-caption starvation fix:** Discarding a finished volatile translation whenever a newer English token arrived during the `~150–388 ms` `highFidelity` call stalled Vietnamese output until pauses. Tracking staleness by `utteranceID` (and removing a `30 ms` pre-translation sleep) prevented finished translations from being dropped mid-utterance.
  3. **In-RAM conversion and process isolation:** Combining multi-process Chromium tapping (`bundleID` prefix matching) and a tap-only private aggregate device (from `#2`) with `AVAudioConverter` (`48 kHz` stereo Float32 → `16 kHz` mono Int16) worked without disk I/O.

### 4. Formal live-call benchmark matrix (not yet run)

Dashes indicate unmeasured values, not zero scores.

| Meeting app | `EN → VI` meaning | `EN → VI` captions `≤ 1 s` | `VI → EN` meaning | Status |
| --- | --- | --- | --- | --- |
| Google Meet (Brave) | —/10 | —/10 | —/10 | Not run |
| Zoom for macOS | —/10 | —/10 | —/10 | Not run |

## Reproduction steps

1. Confirm local `SpeechTranscriber` (`en-US`, `vi`) and `Translation` `LanguageAvailability` (`en → vi`, `.lowLatency` vs `.highFidelity`) on macOS `26.4+` without triggering asset downloads.
2. Time warm vs cold `TranslationSession.translate(...)` calls on fictional test phrases matching the [feasibility proposal](../PROPOSAL.md#test-utterances).
3. In an isolated local `AudioCap` checkout (kept out of this repo), replace `AVAudioFile` writes in `ProcessTap.swift` with the in-RAM `AVAudioConverter` → `SpeechTranscriber` → `LiveCaptionFeed` → `TranslationSession` pipeline described above, including `bundleID` prefix matching, tap-only aggregate device creation, and per-app `AssetInventory.reserve(locale:)`.
4. Build in Xcode (`My Mac`), select a dedicated Brave instance, verify live audio level and captions, and confirm stop invalidation clears the level and stops updates without mic fallback.
5. For formal scoring (pending): run the frozen 10 `EN` and 10 `VI` synthetic cases separately on Google Meet and Zoom using the procedure in [docs/PROPOSAL.md](../PROPOSAL.md#controls-for-days-25).

## Known limitations

- **Unmeasured live-call accuracy and latency:** No formal 10-case meaning scores or acoustic onset-to-caption timings have been recorded yet on Google Meet or Zoom.
- **No `VI → EN` Apple recognizer:** Apple `SpeechTranscriber` does not list Vietnamese as supported/installed on this Mac. A multilingual local recognizer (e.g., `whisper.cpp`) still needs formal in-call evaluation.
- **Translation strategy availability:** Only `highFidelity` (`~152–388 ms` warm text-only) is installed for `en → vi`; `lowLatency` is not installed yet.
- **Synthetic speech rate:** Baseline `say -r 150` WPM test clips speak noticeably slower than typical meeting cadence (`~175–190` WPM). Keep slower baseline and faster-rate runs separate when comparing results.
- **Tab isolation boundary:** Core Audio Process Tap isolates applications, not individual browser tabs; Google Meet requires a dedicated browser instance.
- **No virtual microphone integration in this PoC:** This experiment validates inbound `EN → VI` caption capture only.

## Conclusion

- **Classification:** `INCONCLUSIVE`.
- **Issue decision:** Keep **Issue #4 open** until:
  1. Formal `10/10` meaning preservation checks are scored in both directions (`EN → VI` and `VI → EN`) on Google Meet and Zoom separately.
  2. Incoming `EN → VI` caption delay (`≤ 1 s` for `≥ 9/10` utterances) is measured from English speech onset on the Mac in live calls on both platforms.
  3. A `VI → EN` speech recognition candidate is formally evaluated alongside the meeting setup.

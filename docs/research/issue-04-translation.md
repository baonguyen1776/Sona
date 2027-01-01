# Sona #4 · Translation and live caption feasibility report

[Issue #4](https://github.com/baonguyen1776/Sona/issues/4) · [Feasibility proposal](../PROPOSAL.md) · Updated: 2027-01-01

**Result: `INCONCLUSIVE` — keep Issue #4 open (live Google Meet and Zoom trials `BLOCKED`).** Local feasibility experiments are complete enough to stop searching for new translation models for now (Option 1 selected: deterministic weekday/deadline guards around Apple Translation). Formal 10-case live-call evaluations on Google Meet and Zoom remain **`BLOCKED`** due to missing a second test device and an independent bilingual reviewer.

## Objective and hypothesis

Evaluate whether local speech recognition and translation can preserve critical meeting meaning (conditions, negations, quantities, deadlines, time zones, and intent) in both directions while rendering a meaningful Vietnamese caption fragment within 1 second of incoming English speech onset.

Hypothesis: on-device recognition and translation paired with deterministic weekday/deadline safeguards can meet meaning-preservation targets without writing meeting audio to disk or falling back to the physical microphone.

## Test environment

- **Host:** Apple Silicon MacBook Air (`arm64`), macOS `27.2.1` (`26B131`), macOS SDK `27.3`, Swift `6.4.4`, Xcode.
- **Browser (Meet PoC):** Brave Browser `159.1.101.66` (dedicated-browser constraint from [Issue #2](https://github.com/baonguyen1776/Sona/issues/2)).
- **Microphones tested (`VI → EN`):** `HAVIT LIFE NC01H` (Bluetooth headset mic, Step 2) and `MacBook Air Microphone` (built-in mic, Step 3 & 2×2 tuning).
- **Runtimes (isolated local lab, not committed to this repo):**
  - `AudioCap` (`BSD-2-Clause` base) modified for in-RAM `EN → VI` live captions.
  - `whisper.cpp v1.9.6` (Metal) with `ggml-small.bin` (`465 MB`) and `ggml-large-v3-turbo-q5_0.bin` (`547 MB`).
  - `llama.cpp 1.2.0` (temporary MT screening only; downloaded GGUF weights deleted on `2027-01-01`).

## Success criteria

From the [feasibility proposal](../PROPOSAL.md) and [Issue #4](https://github.com/baonguyen1776/Sona/issues/4), evaluated **separately** for Google Meet and Zoom:

| Criterion | Pass threshold (per meeting app) |
| --- | --- |
| `EN → VI` meaning preservation | `10/10` synthetic cases preserve required facts, conditions, negation, numbers, deadlines, and intent |
| `VI → EN` meaning preservation | `10/10` synthetic cases preserve required facts, conditions, negation, numbers, deadlines, and intent |
| Incoming caption latency (`EN → VI`) | `≥ 9/10` utterances show a meaningful Vietnamese fragment within `1 s` of English speech onset at the Mac |

## Proposed research stack (Option 1)

This diagram describes the **proposed** research stack selected after local experiments; it is not a finalized production architecture.

```mermaid
flowchart TD
    subgraph In["EN -> VI (inbound captions)"]
        Meet["Dedicated browser / Zoom (incoming audio)"] -->|"48 kHz stereo Float32"| Tap["Core Audio Process Tap (bundleID prefix)"]
        Tap -->|"copy in IO callback"| Conv["AVAudioConverter (RAM, 16 kHz mono Int16)"]
        Conv -->|"bounded queue (50 buffers)"| EnASR["Apple SpeechTranscriber (en-US, volatile + fastResults)"]
        EnASR -->|"by utteranceID"| GuardEN["Deterministic deadline guard (by -> no later than)"]
        GuardEN --> TrEN["Apple Translation (highFidelity, en -> vi)"]
        TrEN --> UI["Local Caption UI (RAM only, max 25 lines)"]
    end

    subgraph Out["VI -> EN (outbound push-to-talk)"]
        Mic["MacBook Air Microphone (PTT)"] -->|"hold to speak, RAM buffer"| ViASR["Whisper Large-V3-Turbo-Q5 (T0: beam=5, ctx=30s)"]
        ViASR --> GuardVI["Deterministic weekday guard (protect ordinals)"]
        GuardVI --> TrVI["Apple Translation (highFidelity, vi -> en)"]
        TrVI --> Check["Post-translation day check"]
        Check --> TTS["Authorized voice synthesis (Issue #3 / #5)"]
    end

    Stop["Stop / Esc / disconnect / missing asset"] -->|"invalidate tap, cancel tasks, zero meter"| Halt["Silence & explicit error (no mic fallback, no disk writes)"]
```

## Actual results

*Results below come from separate offline/local experiments and cannot be pooled into an overall live-call accuracy figure.*

### 1. Local capability checks (`2026-12-30` and `2026-12-31`)

- Apple `SpeechTranscriber`: `en-US` (plus 8 other English locales) supported and installed (`16 kHz, 1 ch, Int16`, `prepareToAnalyze` `115 ms` startup only). Vietnamese (`vi`) is **not** listed as supported or installed.
- Apple `Translation` (`macOS 26.4+`, `highFidelity`): both `en → vi` and `vi → en` installed; `lowLatency` `en → vi` is `supported` (not installed).
- Apple `Translation` daemon memory usage is system-managed and **unmeasured** (do not report it as `0 RAM`).

### 2. Offline synthetic WAV screening (`2026-12-31`, `say -r 150` WPM)

- **`EN → VI` (`SpeechTranscriber` setup `D`: `fastResults` + warm-up + `Apple Translation highFidelity`):**
  - Final outputs produced: `10/10`.
  - Strict meaning preservation: **`8/10`** (`EN-06` ASR error: `"error rate"` → `"air rage"`; `EN-07` translation deadline-boundary error: `"by Thursday"` → `"trước thứ Năm"` instead of *by Thursday at the latest*).
  - First Vietnamese caption `≤ 1 s`: **`0/10`** (`1272.4–1406.6 ms` on `150 WPM` synthetic WAVs).
- **`VI → EN` (`Whisper Small + prompt C` + `Apple Translation highFidelity`):**
  - Audio-to-English end-to-end: **`5/10`** passed (`VI-02, VI-05, VI-06, VI-07, VI-10`); **`5/10`** failed (`VI-01, VI-03, VI-04, VI-08, VI-09`).
  - Clean-source control (`ĐC`): **`10/10`** preserved meaning on exact Vietnamese written text.

### 3. In-RAM `AudioCap` PoC & qualitative UX observation (`2026-12-31` to `2027-01-01`)

- `xcodebuild` Debug build succeeded; zero `AVAudioFile` / disk audio writes and zero transcript logging in the capture path.
- Key PoC fixes: per-app `AssetInventory.reserve(locale:)` for sandboxed app bundles and `utteranceID`-keyed live updates to prevent translation starvation during continuous speech.
- **Qualitative UX evidence (`2027-01-01`):** The maintainer watched a full IELTS Speaking Band 7.0 video on Brave using Vietnamese captions without pausing. This is **positive qualitative UX evidence only**, not a formal `PASS` on Meet/Zoom gates.

### 4. Real-voice `VI → EN` ASR evaluation (`2027-01-01`, 5 previously failed cases)

- **Step 2 (`HAVIT LIFE NC01H` Bluetooth mic, `Whisper Small + prompt C`):** `0/5` end-to-end (`5/5` clean-source `ĐC` matched). `VI-08` independently reproduced a `+1` day translation shift (`thứ 3 / thứ 5 → Wednesday / Friday`) despite accurate `"dời lịch release"`. Warm `Apple Translation (vi → en)` took `819.6–1098.8 ms`.
- **Step 3 (`MacBook Air Microphone`, separate worker processes on identical in-RAM 16 kHz PCM):**
  - `Small` (`465 MB`): `model_load=10655.1 ms`, `warmup=390.6 ms`, `warm_infer` `361.6 / 390.1 / 472.3 ms` (min/med/max), `peak_rss=862.9 MiB`. Clean-reading cases (`4` cases after documenting a `VI-04` reading slip `"future flag"`): **`2/4` ASR**, **`1/4` end-to-end**.
  - `Large-V3-Turbo-Q5` (`547 MB`): `model_load=9599.5 ms`, `warmup=2010.7 ms`, `warm_infer` `1184.5 / 1201.1 / 1259.1 ms`, `peak_rss=845.5 MiB`. Clean-reading cases (`4` cases): **`4/4` ASR**, **`3/4` end-to-end** (`VI-08` failed strictly at Translation). On the slipped `VI-04` clip, `Small` matched `rollback` while `Turbo` emitted `runback`.
- **2×2 speed-vs-accuracy tuning on `Large-V3-Turbo-Q5` (`MacBook Air Microphone`, `peak_rss=823.3 MiB`, same PCM per utterance):**

| Config | Settings | `warm_infer` min / med / max (ms) | Outcome across 5 cases |
| --- | --- | ---: | --- |
| `T0` | `beam=5, ctx=30s` (default) | 1172.8 / **1209.5** / 1270.2 | **Retained baseline:** `VI-04` matched cleanly (`rollback` & `feature flag`), `VI-09` (`PostgreSQL`) and `VI-03` (`tính năng`) matched, `VI-08` ASR matched (translation shifted days), `VI-01` minor slip (`giao → rào`, preserved condition/non-commitment). |
| `T1` | `greedy (best_of=1), ctx=30s` | 866.8 / **893.4** / 919.1 | Rejected: dropped out-of-prompt `PostgreSQL` (`VI-09`) and `VI-01` (`giao → dạo`). |
| `T2` | `beam=5, dynCtx` (`320–448`) | 284.1 / **307.5** / 521.7 | Rejected: broke `PostgreSQL` (`VI-09`), `VI-01`, and caused 2× repetition hallucination (`VI-03`). |
| `T3` | `greedy, dynCtx` (`320–448`) | 147.6 / **233.3** / 290.1 | Rejected: broke `PostgreSQL` (`VI-09`) and `VI-01`. |

### 5. Text-only MT comparison (`2027-01-01`, `llama.cpp 1.2.0` vs `Apple Translation highFidelity`)

Isolated `llama-server` per GGUF model (`-c 2048 -ngl 99`, `temperature=0`, `max_tokens=128`).

| Engine | File / Memory | Load (ms) | `VI → EN` med (ms) | `EN → VI` med (ms) | Weekday A (dig / wrd) | Weekday B (dig / wrd) | Ordinals (meaning) |
| --- | --- | ---: | ---: | ---: | :---: | :---: | :---: |
| `Apple Translation (highFidelity)` | System-managed (unmeasured) | — | 876–1042 *(after pause)* / 411–587 *(back-to-back)* | 152–388 | `2/6` / `5/6` | `1/5` / `5/5` | `5/5` |
| `HY-MT1.5-1.8B-Q4_K_M` | `1080.6 MiB` / `1411.7 MiB` RSS | `18443.6` | `515.1` | `586.0` | `0/6` / `6/6` | `0/5` / `4/5` | `5/5` |
| `Qwen3-1.7B-Q4_K_M` | `1056.1 MiB` / `1429.8 MiB` RSS | `1153.8` | `359.0` | `441.9` | `0/6` / `0/6` | `0/5` / `0/5` | `5/5` |

- **Consistent cross-engine symptom observed:** all three small engines shifted Vietnamese weekday digits (`thứ 2..7`) incorrectly (without claiming proof of internal model mechanisms).
- **`Qwen3-1.7B-Q4_K_M` disqualified:** shifted every tested weekday both in digits and words (`thứ Hai → Tuesday`), plus `EN-07` error (`"thứ Thứ Tư"`).
- **`HY-MT1.5-1.8B-Q4_K_M` not adopted:** still failed weekday digits (`0/6`, `0/5`), shifted `Hai → Tư` (`4/5`), mistranslated `EN-01` (`"release"` → *"phóng thích họ"*), returned `"trước thứ Năm"` on `EN-07`, took `18.4 s` to load, and added `1.41 GiB` RSS.
- **Cleanup (`2027-01-01`):** Temporary GGUF translation models (`~2.1 GB`) were deleted locally after benchmarking.

### 6. Deterministic weekday and deadline guard probe — Option 1 (`2027-01-01`, text-only)

Tested on-device `Apple Translation (highFidelity)` with two deterministic pre/post rules:
- `VI → EN`: replace `thứ 2..7` / `thứ Hai..Bảy` / `Chủ nhật` with English day names when not preceded by ordinal head nouns (`lần`, `mục`, `phần`, `phiên bản`, `bước`, `ưu tiên`, `ngày`, `người`, etc.), and check that expected day names appear in the output.
- `EN → VI`: rewrite `by <Weekday>` → `no later than <Weekday>` while leaving `before <Weekday>` and non-weekday `by` phrases untouched, and check `"không muộn hơn / chậm nhất / muộn nhất / trễ nhất"` vs `"trước"`.

| Suite | Scope | Automated check | Manual review of logged output |
| --- | --- | --- | --- |
| Suite 1 | `VI → EN` single days (digits, words, `Chủ nhật`) | Digits `6/6`, words `6/6`, Sunday `1/1` | Confirmed expected days and intent (including `"vào thứ Ba." → "on Tuesday"`). |
| Suite 2 | `VI → EN` reschedule ranges (digits & words) | Digits `5/5`, words `5/5` *(presence only — no order check)* | Confirmed `from A to B` chronological order preserved in all `10/10` outputs. |
| Suite 3 | `VI-01..10` clean text | `10/10` expected days present | Confirmed core meaning preserved (`VI-01, VI-07, VI-08` rewritten; 7 others untouched). |
| Suite 4 | `VI → EN` ordinal guards (`8` non-weekday cases) | `8/8` zero false-positive rewrites | Confirmed ordinal meaning preserved in all `8/8` outputs. |
| Suite 5 | `EN → VI` `by` vs `before` & guards (`10` cases) | `10/10` keyword/rewrite checks passed | Confirmed `EN-07` (`"không muộn hơn thứ Năm"`), `before` control (`"trước thứ Năm"`), and non-deadline guards held. |

**Checker limitations audited (`2027-01-01`):**
- **No chronological order check in Suite 2:** the automated helper checked substring presence only (`expected.allSatisfy`), so a reversed range (e.g., `"from Thursday to Tuesday"`) would still pass automatically.
- **Automated keyword checks are not semantic review:** presence flags (`atLatest`, `before`, `day`, `untouched`) cannot replace bilingual review for negation, quantities, intent, or subtle drift.

### 7. Formal live-call benchmark matrix

Dashes indicate unmeasured values, not zero scores.

| Meeting app | `EN → VI` meaning | `EN → VI` captions `≤ 1 s` | `VI → EN` meaning | Status |
| --- | --- | --- | --- | --- |
| Google Meet (Brave) | —/10 | —/10 | —/10 | **BLOCKED** (missing second device / independent reviewer) |
| Zoom for macOS | —/10 | —/10 | —/10 | **BLOCKED** (missing second device / independent reviewer) |

## Known limitations and `#5` latency risk

- **Live calls `BLOCKED`:** No formal 10-case meaning or onset-to-caption timing runs exist on Google Meet or Zoom yet.
- **Guard scope limit:** Text-only fixtures only; ASR errors, `by EOD`, `by 5 PM`, `trước thứ N`, and colloquial expressions are not yet covered.
- **Sequential `VI → EN` latency risk for [Issue #5](https://github.com/baonguyen1776/Sona/issues/5):** `Whisper Turbo Q5` (`~1201 ms` warm) plus `Apple Translation` after a pause (`876–1042 ms`) already totals **`~2.08–2.24 s` sequentially** before TTS synthesis and meeting audio transport. This is **not** an end-to-end `#5` measurement, but indicates overlapping/streaming processing during speech should be analyzed before implementing `#5`.
- **Tab isolation boundary:** Core Audio Process Tap isolates applications, not individual browser tabs; Google Meet requires a dedicated browser instance.
- **Daemon memory unmeasured:** System-managed `Apple Translation` process memory has not been measured separately.

## Conclusion

- **Classification:** **`INCONCLUSIVE`** (live Meet and Zoom gates **`BLOCKED`**).
- **Decision:** Keep **Issue #4 open**. Stop searching for new translation models for now (do not test `TranslateGemma-4B`); retain the Option 1 research stack above and proceed to architectural analysis for **Issue #5** (overlapping/streaming processing while speaking).

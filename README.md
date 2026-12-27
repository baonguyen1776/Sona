# Sona

**Speak Vietnamese. Be heard in English. Still sound like you.**

Sona is a proposed macOS companion for one-to-one calls. The goal is to read Vietnamese captions as someone speaks English, then hold a key to reply in Vietnamese. The other person hears the English translation through the meeting app they already use. Only the person using Sona would install it.

> **Status: feasibility research.** There is no runnable app or installer yet. Voice similarity, latency and compatibility with Zoom and Google Meet are unverified.

## A call with Sona

| Moment | What you see or do | What the other person hears |
| --- | --- | --- |
| They ask, “Can you finish by Friday?” | Read “Bạn có thể hoàn thành chậm nhất vào thứ Sáu không?” alongside the original audio. | Their call continues normally. |
| You hold the talk key | Say “Nếu API chưa sẵn sàng thì tôi chưa thể hứa.” | No audio from your physical mic. |
| You release the key | Press Esc if you need to stop playback. | “If the API isn't ready, I can't promise that yet.” |

The translation must keep the condition intact. Turning “I can't promise” into “I'll do it” is a failed translation, even if it sounds natural.

## What we need to prove

1. **Routing:** Can we send only translated audio, even when the network fails or a headset disconnects?
2. **Voice:** Can listeners recognize the speaker in English, rather than just hear a fluent synthetic voice?
3. **Timing:** Can the remote listener hear the first translated words within two seconds of key release on at least 18 of 20 short replies per platform?

The [proposal and test plan](docs/PROPOSAL.md) defines the first five experiments, decision criteria and boundaries for a one-month prototype. Meeting notes come later, only if the calling experience works.

## How to help

Start with the [research template](.github/ISSUE_TEMPLATE/research.md) for an experiment or the [task template](.github/ISSUE_TEMPLATE/task.md) for a scoped change. See [milestones](https://github.com/baonguyen1776/Sona/milestones) for the sequence and [AGENTS.md](AGENTS.md) for repository conventions.

This repository is public. Use fictional examples and sanitized measurements. Do not post recordings, voice profiles, real meeting transcripts, credentials or private call links.

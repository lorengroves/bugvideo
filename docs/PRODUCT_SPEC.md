# Product specification

## Scope and outcomes

Single-user, local-first macOS 15+ menu bar app. Recordings yield media, aligned marks, keyframes, transcripts, and issue manifests. One-shot clues yield visual context, a note, evidence, a route, and a bounded fix report. Measure targets on a developer machine.

## Journeys

| ID | Trigger and result |
|---|---|
| UJ-001 | Say `bug video on` or use the menu/hotkey; narrate a defect, mark moments, stop with `video off`, then paste the session folder path. |
| UJ-002 | While recording, invoke Box or Lightbox, draw and resize a region, interact through its interior, and dismiss the border with a right click. |
| UJ-003 | Stop the recording, get the session path after the first processing pass, then receive a compiled issue manifest in that same folder. |
| UJ-004 | Press `⌃⌥⌘B`, frame a defect, enter a short note, press Return, continue working, then receive ready, hold, or fixed notifications. |

## Feature inventory

| ID | Required behavior |
|---|---|
| FEA-001 | Capture one display, mic, and optional system audio with ScreenCaptureKit on one host-clock epoch; retain separate audio and playable video. |
| FEA-002 | Implement a state-specific mic-only voice grammar and global hotkeys for start, stop, mark, Box, and Lightbox. |
| FEA-003 | Log editable Box/Lightbox overlays with click-through interiors and exact display geometry. |
| FEA-004 | Detect missing or inaudible microphone signal and show a red HUD plus a visible menu bar no-audio state. |
| FEA-005 | Pass 1 exports transcript/keyframes and copies session path; Pass 2 compiles Issue Manifest with status and retry. |
| FEA-006 | Provide the status glyph, native microphone choice, record toggle, quick actions, last-path action, storage action, and quit action. |
| FEA-007 | Store reports in Application Support; show size and confirm before deleting sessions. |
| FEA-008 | `⌃⌥⌘B` opens a lightbox plus separate compact input. Return hides both within 50 ms and starts background work. No automatic clue clipboard write or menu bar pin. |
| FEA-009 | Request all-display stills before UI; capture process/window facts and AX text/URL; optionally harvest screen history, logs, diagnostics, resources, and audio. |
| FEA-010 | Keep open clues in Application Support; notify when ready, offer Copy path, expire resolved clues seven days after `resolved_at`. |
| FEA-011 | Route through registered repos and eight proof gates; failed gates get one read-only investigation then hold. Promotion or override may dispatch an agent. |
| FEA-012 | Independently verify; cross-family check first 20 auto-promotions. Enforce audio-aware idle, shared six-attempt/four-hour cap, and cross-repo tripwire. |

## Business rules

| ID | Invariant |
|---|---|
| BR-001 | Idle start: full `bug video on`, menu toggle, or hotkey. |
| BR-002 | In recording state, `video off` and `bug video off` stop and enter processing. |
| BR-003 | Recording mark/Box/Lightbox accept `video …`, `bug video …`, or matching hotkeys. |
| BR-004 | Recognize commands from microphone input only, with confidence threshold, endpointing, and cooldown; system playback cannot issue commands. |
| BR-005 | Speech time in the session is `chunkAudioPTS + wordOffset − sessionEpoch`, where epoch is the first microphone sample PTS. Never anchor to transcription completion. |
| BR-006 | From 15–20 Mbps hardware HEVC, extract three frames spanning `t−300 ms` to `t+100 ms`; prefer post-hoc Whisper onset, then calibrated live onset. |
| BR-007 | Recording path copy occurs after Pass 1, before Pass 2. Pass 2 may retry in place, preserving evidence and status. |
| BR-008 | Overlays never become key/main; edit geometry, pass interior clicks, dismiss by right click, log rect/display/scale/time. |
| BR-009 | Clue Return reads note/rect and hides panels in ≤50 ms, without disk, pasteboard, process, model, or network I/O. Check foreground app; never pin or auto-copy. |
| BR-010 | Code scores routing and requires eight gates; canonically re-probe model suggestions read-only. Never promote unknown repos. |
| BR-011 | Focus-capable checks require ≥60 s hardware idle, no audio input, unlocked console, awake display, no full-screen app or screen sharing. Abort if gate closes; forbid raw keyboard/mouse synthesis. |
| BR-012 | Governor shares fix/checker-repair count: six attempts or four active hours; ≤2 clues. Cross-family check first 20 auto-promotions. Consult after each third or two identical failures. Retain open clues; expire resolved after seven days. |

## Measurable goals

| ID | Target and measurement |
|---|---|
| KPI-001 | Three-minute take: `video off` to copied folder path ≤25 s; time Pass 1. |
| KPI-002 | Annotated recordings: mark/speech alignment ±300 ms within three-frame bracket. |
| KPI-003 | Installed status item appears in the Control Center layer-25 probe on every checked build. |
| KPI-004 | Field ≤150 ms, Return ≤50 ms, Tier 0 ≤1 s; use host times and foreground-app samples. |
| KPI-005 | Zero unverified auto-promotions or wrong-repo writes; audit gate proofs/tripwire events. |

## Risks and mitigations

| ID | Risk | Mitigation source |
|---|---|---|
| RISK-001 | False voice activation | BR-001 through BR-004. |
| RISK-002 | Missing status item on auto-hidden bar | FEA-006, KPI-003; [layer-25 gotcha](ARCHITECTURE_AND_GOTCHAS.md). |
| RISK-003 | Screen/mic TCC failure | Stable signing and recoverable permission states; [TCC gotcha](ARCHITECTURE_AND_GOTCHAS.md). |
| RISK-004 | Late transcript timestamps | BR-005/006 and TEST-003. |
| RISK-005 | Focus or click theft by overlays | BR-008/009 and TEST-004/007. |
| RISK-006 | Silent take | FEA-004, TEST-005. |
| RISK-007 | Manifest compiler unavailable | BR-007, TEST-006. |
| RISK-008 | Wrong repository | BR-010/012; [router gates and tripwire](CLUE_AND_ROUTER_CONTRACT.md). |
| RISK-009 | Clue interrupts work or clipboard | BR-009/011, TEST-007/008. |
| RISK-010 | Unbounded repair loop | BR-012; [governor](CLUE_AND_ROUTER_CONTRACT.md). |
| RISK-011 | Sensitive or hostile harvested text | Select evidence, scan before upload, pass data by path, fixed harvest menu and size bounds; [handoff](CLUE_AND_ROUTER_CONTRACT.md). |

Clue targets: harvest ~15 s; evidence typically <40 MB, capped at 150 MB (drop full-display stills first). Query history from `hotkey−30 s` to `send+2 s`, ≤12 target frames. Optional live system audio stops at send or 120 s. Record absent optional tools without failing capture.

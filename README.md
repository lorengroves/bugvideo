# BugVideo + Bug Clue

Open-source macOS 15+ blueprint for AI-native bug capture, fail-closed repo routing, and safe autonomous verification, built for your own coding agent to compile.

**The Problem:** Filing 1 bug only takes 1 minute (screenshot it, switch to your agent, paste it in, explain what it's looking at... and you're stuck if there's motion involved). Now what about filing 30 bugs?

**The Solution:** See a bug? Hit `Control + Option + Command + B`. A lightbox appears that you can move around to target the problem. Type 1-3 words and hit Return. You are back to work in `<= 50 ms`.

![Spotlight lightbox framing a bug with a short note](assets/mocks/lightbox_typed.png)

**What actually happened:** It started collecting multi-display stills the instant you hit the shortcut, recorded the lightbox position while capturing the surrounding context (plus optional Screenpipe pre-roll for motion bugs), and pulled application, window, and debug data where available. Then a fail-closed `> 95%` deterministic router matches your registered repos and routes to the right agent (or holds and asks you if under 95% confidence), verifies the fix without hijacking your keyboard or mouse, and notifies you with before/after proof.

| | Manual filing (`1-5 min`) | BugVideo Walkthrough (`30-90 s` narrated) | Bug Clue (`3 s`) |
|---|---|---|---|
| Trigger | Screenshot, switch apps | Say `bug video on` or hotkey | `⌃⌥⌘B` |
| What you do | Paste and explain | Speak and mark | Frame, type 1-3 words |
| Evidence | Selected stills | Audio-PTS-anchored keyframes, click-through overlays | Instant stills, context |
| Routing | You pick repo and agent | Paste session folder path to your agent | Deterministic, or hold under 95% |

<p align="center">
  <img src="assets/mocks/throbber.png" height="300" alt="Bug status throbber">
  <img src="assets/mocks/notifications.png" height="300" alt="Ready, hold, and fixed notifications">
</p>

<details><summary>See the agent handoff</summary>

![Agent handoff mock](assets/mocks/handoff.png)

</details>

- 50 ms calm capture: no clipboard clobber, no menu-bar reflow.
- Fail-closed deterministic 8-gate routing: never LLM self-scored confidence.
- DAW-safe verification: 60 s HID + no-audio-input idle gate; raw input synthesis banned.

## Build This With Your AI Agent

Copy this into Claude Code, Codex, or Cursor:

```text
Read docs/BUILD_WITH_AI.md and the other spec docs. Execute Wave 1 ->
Wave 2 -> Wave 3. Stop at each wave's tests, run them, and report raw
results and blockers before proceeding. Follow every spec contract.
```

**Prerequisites:** Apple Silicon macOS 15+, Xcode, XcodeGen, macOS permissions (Screen Recording, Microphone, Accessibility, Notifications); Screenpipe and Whisper optional.

## Blueprint Index

- [Product spec](docs/PRODUCT_SPEC.md)
- [Architecture and gotchas](docs/ARCHITECTURE_AND_GOTCHAS.md)
- [Design system](docs/DESIGN_SYSTEM.md)
- [Clue and router contract](docs/CLUE_AND_ROUTER_CONTRACT.md)
- [Build with AI](docs/BUILD_WITH_AI.md)
- [MIT License](LICENSE)

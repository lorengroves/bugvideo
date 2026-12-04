# Build with an AI coding agent

Give the agent this blueprint. Build in three waves; retain test evidence and fictional registry data. Report unvalidated APIs. Screen history and speech models are optional.

## Project skeleton

Start with this fictional XcodeGen `project.yml`. Add `Sources/Resources/Info.plist` with `LSUIElement` true and mic/screen usage descriptions. Keep bundle ID and installed path stable. Entitlements enable sandboxed audio input.

```yaml
name: BugVideo
options:
  bundleIdPrefix: com.example
settings:
  base:
    SWIFT_VERSION: 6.0
    SWIFT_STRICT_CONCURRENCY: complete
    MACOSX_DEPLOYMENT_TARGET: '15.0'
    INFOPLIST_KEY_LSUIElement: YES
targets:
  BugVideo:
    type: application
    platform: macOS
    deploymentTarget: '15.0'
    sources: [Sources]
    settings:
      base:
        PRODUCT_BUNDLE_IDENTIFIER: com.example.bugvideo
        INFOPLIST_FILE: Sources/Resources/Info.plist
        CODE_SIGN_ENTITLEMENTS: Sources/Resources/BugVideo.entitlements
  BugVideoTests:
    type: bundle.unit-test
    platform: macOS
    deploymentTarget: '15.0'
    sources: [Tests]
    dependencies: [BugVideo]
```

```xml
<!-- Sources/Resources/BugVideo.entitlements -->
<plist version="1.0"><dict>
  <key>com.apple.security.app-sandbox</key><true/>
  <key>com.apple.security.device.audio-input</key><true/>
</dict></plist>
```

Layout: `Sources/App/` lifecycle; `Sources/Core/` models/storage/status; `Sources/Capture/` `SCStream`/mic/timebase; `Sources/Voice/` grammar; `Sources/Overlays/` panels/HUD; `Sources/Pipeline/` passes; `Sources/Clue/` capture/harvest/notifications; `Sources/Router/` scoring/governor/adapters; `Sources/Resources/` plist/entitlements/images. Put injectable router/state-machine tests in `Tests/`. Router executable may share pure scoring sources; exclude AppKit.

Verification and single-copy install outline (adapt scheme/archive path):

```sh
xcodegen generate
xcodebuild test -project BugVideo.xcodeproj -scheme BugVideo -destination 'platform=macOS' CODE_SIGNING_ALLOWED=NO
xcodebuild build -project BugVideo.xcodeproj -scheme BugVideo -configuration Release -destination 'platform=macOS'
# Install script outline, after a successful signed Release build:
built_app='build/Release/BugVideo.app' # point at the actual signed output
osascript -e 'tell application id "com.example.bugvideo" to quit' || true
sleep 2
pkill -x BugVideo || true
ditto "$built_app" /Applications/BugVideo.app.new
codesign --verify --deep --strict /Applications/BugVideo.app.new
rm -rf /Applications/BugVideo.app # remove only this known installed copy
mv /Applications/BugVideo.app.new /Applications/BugVideo.app
open -a /Applications/BugVideo.app
```

## Wave 1: macOS capture and UI

Implement capture, UI, and clue collection per [spec](PRODUCT_SPEC.md), [design](DESIGN_SYSTEM.md), [platform notes](ARCHITECTURE_AND_GOTCHAS.md), and [file contract](CLUE_AND_ROUTER_CONTRACT.md).

**Paste to your agent:**

```text
Read the whole blueprint (README.md, docs/*.md, assets/mocks/*.png).
Implement FEA-001..010, BR-001..009, DES-SCR-001..008; deliver source,
resources, and TEST-001..010 evidence. Measure field/Return/Pass 1 time,
mark alignment, evidence size, and fallback time. Report missing optional
sources, blockers, changed files, measurements, and unverified TEST IDs.
Keep recording and clue clipboard/menu-bar rules distinct; record why optional
integrations fail. Stop and report API, permission, or device blockers. Never
claim a manual test passed from simulation.
List commands exactly as run, paste raw output, including failures, and
never claim unrun tests passed.
```

## Wave 2: deterministic router and idle gate

Build a separately testable router with injectable probes per [contract](CLUE_AND_ROUTER_CONTRACT.md) and [platform rules](ARCHITECTURE_AND_GOTCHAS.md).

**Paste to your agent:**

```text
Read the whole blueprint (README.md, docs/*.md, assets/mocks/*.png) and
Wave 1 source/tests. Implement FEA-011..012, BR-010..012; deliver router,
governor, adapters, and TEST-011..014 evidence. Follow schema, formula,
G1..G8, idle gate, and handoff. Test both numeric examples, stale builds,
conflicts, missing roots, checker repairs, DAW input, concurrency,
wrong-repo writes, and resolution TTL. Re-probe model suggestions in code.
Keep suggestions untrusted; never replace a failed gate with model judgment.
Run focus-capable checks only while the idle gate stays open; abort on user
return. Stop and report ambiguity or unavailable integrations.
Report blockers, changed files, scores/gates, and unverified TEST IDs.
List commands exactly as run, paste raw output, including failures, and
never claim unrun tests passed.
```

## Wave 3: local build, sign, and layer-25 verification

Install and inspect the signed build. Use distribution identity `Developer ID Application: YOUR NAME (YOUR_TEAM_ID)` or local development signing; optional LaunchAgent label `com.example.bugvideo`. On macOS 26, Control Center hosts the layer-25 item under its PID; verify with `CGWindowListCopyWindowInfo` and Accessibility.

**Paste to your agent:**

```text
Read the whole blueprint (README.md, docs/*.md, assets/mocks/*.png) and
completed source/tests. Verify FEA-001..012, BR-001..012, TEST-001..015
on the installed build. Deliver `project.yml`, entitlements, `Info.plist`,
signed Release `.app`, reproducible install script, and local proof. Use
stable signing, one installed copy, and LaunchServices. Check TCC, one
process, crash restoration, layer-25 plus AX identity, real narration,
transient popover, missing optional sources, and active DAW input. Record
OS, permissions, timings, screenshot paths, and pass/fail per TEST ID;
fix failures and rerun. Report blockers, changed files, unresolved IDs.
Kill old instances before replacing the app. Stop and report if signing, TCC,
hardware, or OS behavior prevents a check. Never mark an unrun platform test
as passed.
List commands exactly as run, paste raw output, including failures, and
never claim unrun tests passed.
```

## Acceptance matrix

| ID | What | How to verify | Pass criterion |
|---|---|---|---|
| TEST-001 | Recording stream | Record 3 minutes with mic/system audio; inspect tracks. | Playable HEVC, separate mic/system audio, coherent host-clock events. |
| TEST-002 | Voice grammar | Feed idle/recording samples and system playback. | Full idle start; short/full recording forms; playback cannot trigger. |
| TEST-003 | Mark alignment | Speak at known frame changes; compare onset/bracket. | Error ±300 ms; bracket covers `t−300 ms..t+100 ms`. |
| TEST-004 | Box/Lightbox | Resize, click through interior, right-click border. | Correct geometry/events; target stays active; clicks work. |
| TEST-005 | No-mic detection | Select silent then live mic during recording. | Below −52 dBFS warns; audible input clears; menu meter updates. |
| TEST-006 | Recording processing | Stop 3-minute take; delay/fail Pass 2. | Path copied ≤25 s after Pass 1; folder persists with status/retry. |
| TEST-007 | Clue field/focus | Trigger over transient menu; time field/Return, inspect frontmost app. | Field ≤150 ms; dismissal ≤50 ms; original app frontmost; pre-panel still has menu. |
| TEST-008 | Clue clipboard/bar | Set pasteboard sentinel; submit/harvest/resolve with auto-hide. | Sentinel unchanged; no pin/reflow; manual Copy path works. |
| TEST-009 | Evidence fallback | Disable screen history/AX; submit clue. | Tier 0 crop/context ≤1 s; note missing sources; no indefinite wait. |
| TEST-010 | Evidence bounds | Supply many frames/long logs. | ≤12 relevant frames, typical <40 MB, cap 150 MB; drop full-display stills first. |
| TEST-011 | Router gates | Run worked promotion and conflict examples plus missing-root and stale-build cases. | Exact scores and G1–G8; conflict investigates once then holds; no unknown auto-route. |
| TEST-012 | Governor | Simulate repeated failures, same signature, checker repairs, and concurrent clues. | Consult at third/repeated failure; max six attempts/4 h; ≤2 active; attempt 7 denied. |
| TEST-013 | Idle and tripwire | Simulate 61 s HID idle with active DAW input; user return mid-check; unauthorized repo write. | Gate closed for audio; foreground step aborts on input; unauthorized write halts and notifies. |
| TEST-014 | Resolution lifecycle | Feed invalid and valid resolution records; advance clock. | Invalid remains open; accepted record gets app-stamped `resolved_at`; deletion only after seven days. |
| TEST-015 | Installed menu item | Launch signed `.app` directly on auto-hidden menu bar; probe layer 25 and restart after crash. | One status item identified under Control Center; no focus-stealing window; recording pin restored. |

Record each result with build version, OS version, relevant permissions, measured value, and a link to local proof. Do not claim platform checks passed when they were only simulated.

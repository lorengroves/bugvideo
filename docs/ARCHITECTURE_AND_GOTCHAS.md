# Architecture and hard-won macOS gotchas

## Build structure

macOS 15+, Apple Silicon, Swift 6 strict concurrency; one menu bar instance. Modules: `App` lifecycle, `Core` models/status/storage/permissions, `Capture` screen/mic/events, `Voice` grammar, `Overlays` panels/HUD, `Pipeline` passes, `Clue` capture/harvest/notifications, testable `Router`/governor. Bundle ID `com.example.bugvideo`; optional LaunchAgent label `com.example.bugvideo`.

```text
Carbon hotkey -> hotkey-time app/window/process snapshot -> all-display still requests
              -> lightbox + key-capable note panel -> clue folder (manifest, context, events, images)
              -> bounded harvester -> router process -> 8 gates + one investigation if needed
              -> governor (ledger, idle gate, tripwire) -> handoff adapter
              -> verified resolution -> app-stamped resolved_at -> system notification
```

### Storage and recording

Root: `~/Library/Application Support/BugVideo/`, never Caches. Follow the [file contract](CLUE_AND_ROUTER_CONTRACT.md). Keep `bugvideo.lock`, optional `registry.json` (also `~/.config/bugvideo/registry.json`), `Reports/sessions/<session-id>/`, `Reports/clues/<clue-id>/` (full path `~/Library/Application Support/BugVideo/Reports/clues/<clue-id>/`), `Reports/clues/completed/<clue-id>/`, and locked append-only `router-ledger.jsonl`. Validate IDs/paths; reject symlinks/traversal.

One `SCStream` captures display and optional system audio, excluding overlays; hardware HEVC 15–20 Mbps. AVAudioEngine captures mic separately. First mic PTS sets host-clock epoch. Store raw/calibrated onset, audio PTS, frame window. See [BR-005/006](PRODUCT_SPEC.md) for `wordTime = chunkAudioPTS + wordOffset − sessionEpoch` and `t−300 ms` to `t+100 ms`. Retain raw media; draw overlays on derived keyframes; no permanent RAM frame ring.

Register Carbon `RegisterEventHotKey`; report conflicts, unregister on shutdown. Mic-only grammar: idle `bug video on`; recording `video off`, `video mark`, `video box`, `video light box`, plus full-prefix forms. Below −52 dBFS RMS, warn; offer native Audio Input mid-take. Pass 1 writes media, words, events, keyframes, and copies path. Pass 2 writes Issue Manifest and `processing`, `complete`, or `error`; retry atomically in place, preserving evidence.

### Clue capture and processing

Before panels, sample `NSWorkspace.shared.frontmostApplication`, wall/host clocks, cursor/display, `CGWindowListCopyWindowInfo`, `proc_pid_rusage`, and `proc_pidinfo` start. Request all-display ScreenCaptureKit stills excluding app windows; open field without waiting for callbacks. Lightbox never activates or becomes key; separate `.nonactivatingPanel` field can become key, never main, without app activation. On Return, sample again, hide both in one frame, enqueue packaging.

Write `clue.json`, `context.json`, `events.jsonl`, crop/stills in clue folder. Replace JSON atomically; append events. Fixed harvest menu: crop/stills, existing Screenpipe frames/OCR, bounded PID logs, diagnostics, process sample, resource delta/VM summary, optional system audio, reachable web-console/dev-server logs. AX URL/text needs Accessibility, bounded traversal, per-call timeout; OCR fallback. Classifier selects items, never commands. Per-source limits; 15 s target, 150 MB cap; 300 ms Screenpipe health timeout cannot delay Tier 0. Use `UNUserNotificationCenter` for ready/hold/fixed and composed before/after fixed image.

Router runs out of process against registered repos; rechecks PID, git root, and evidence before scoring. Governor owns ledger, idle gate, tripwire, handoff. After verification/audit, accept `resolution.json`; app stamps `resolved_at`, moves to `clues/completed/`, expires after seven days. Confirm deletion of open/held clues. See [router contract](CLUE_AND_ROUTER_CONTRACT.md).

### Concurrency and audio device changes

`@MainActor` owns coordinator, `NSStatusItem`, `NSPanel`, notification actions, AppKit mutations. Workers receive immutable `Sendable` snapshots: PID/start, app identity, clocks, window IDs/bounds, cursor, display, initial rect. Pass values/URLs, never `NSWindow`, `NSImage`, or mutable AppKit objects. Run callbacks, encoding, JSON, OCR/log harvest, probes, hashing, TTL off-main with cancellation. Audio render callback copies bounded samples only: no await/UI/HAL. Serial queue in `AudioEngineHost` owns HAL and AVAudioEngine start/stop; bind selected device via `kAudioOutputUnitProperty_CurrentDevice`; publish to main actor. Never block main actor on HAL/callbacks. DAW input closes idle gate despite HID quiet. Lock or actor owns ledger; atomic replacement coordinates processes.

### Platform API sketches

These are small integration sketches, with handler ownership and errors shortened for clarity. Keep references alive for the process lifetime and undo registrations at shutdown.

```swift
import Carbon

var hotkey: EventHotKeyRef?
enum HotkeyError: Error { case registration(OSStatus) }
let hotkeyID = EventHotKeyID(signature: OSType(0x42564744), id: 1)
let status = RegisterEventHotKey(UInt32(kVK_ANSI_B),
    UInt32(controlKey | optionKey | cmdKey), hotkeyID,
    GetApplicationEventTarget(), 0, &hotkey)
guard status == noErr else { throw HotkeyError.registration(status) }
// Install an EventHandler for kEventHotKeyPressed; on shutdown:
if let hotkey { UnregisterEventHotKey(hotkey) }
```

```swift
import AppKit

final class NotePanel: NSPanel {
    override var canBecomeKey: Bool { true }
    override var canBecomeMain: Bool { false }
}
let notePanel = NotePanel(contentRect: .zero,
    styleMask: [.borderless, .nonactivatingPanel],
    backing: .buffered, defer: false)
// The separate lightbox panel returns false for both properties.
```

```swift
import AVFoundation
import AudioToolbox

final class AudioEngineHost: @unchecked Sendable {
    private let halQueue = DispatchQueue(label: "com.example.bugvideo.audio")
    private var engine: AVAudioEngine? // touched only on halQueue
    func start(deviceID: AudioDeviceID, done: @escaping @Sendable (Bool) -> Void) {
        halQueue.async {
            let engine = AVAudioEngine()
            guard let unit = engine.inputNode.audioUnit else { done(false); return }
            var id = deviceID
            let code = AudioUnitSetProperty(unit, kAudioOutputUnitProperty_CurrentDevice,
                kAudioUnitScope_Global, 0, &id, UInt32(MemoryLayout.size(ofValue: id)))
            guard code == noErr else { done(false); return }
            do { try engine.start(); self.engine = engine; done(true) }
            catch { done(false) }
        }
    }
}
// Resolve a selected device UID to AudioDeviceID before enqueueing.
```

```swift
import Darwin

func processUsage(_ pid: Int32) -> (userTicks: UInt64, systemTicks: UInt64, bytes: UInt64)? {
    var usage = rusage_info_v4()
    let rc = withUnsafeMutablePointer(to: &usage) { pointer in
        pointer.withMemoryRebound(to: rusage_info_t?.self, capacity: 1) {
            proc_pid_rusage(pid, RUSAGE_INFO_V4, $0)
        }
    }
    guard rc == 0 else { return nil }
    return (usage.ri_user_time, usage.ri_system_time, usage.ri_phys_footprint)
}
// Also sample proc_pidinfo(PROC_PIDTBSDINFO) start time to detect PID reuse.
```

```swift
import AppKit

func statusWindowProbe(menuHeight: CGFloat = 44) -> String {
    let rows = CGWindowListCopyWindowInfo(
        [.optionOnScreenOnly, .excludeDesktopElements], kCGNullWindowID
    ) as? [[String: Any]] ?? []
    let found = rows.contains { row in
        guard (row[kCGWindowLayer as String] as? Int) == 25,
              let bounds = row[kCGWindowBounds as String] as? [String: Any],
              let rect = CGRect(dictionaryRepresentation: bounds as CFDictionary)
        else { return false }
        return rect.height > 0 && rect.height <= menuHeight && rect.width > 0
    }
    return found ? "LAYER25_FOUND" : "NORMAL_WINDOWS"
}
// Follow with an AXExtrasMenuBar item check; layer 25 alone identifies a host window.
```

```swift
import Foundation

func sweepCompleted(_ completed: URL, now: Date = Date()) throws {
    let fm = FileManager.default
    for dir in try fm.contentsOfDirectory(at: completed, includingPropertiesForKeys: [.isSymbolicLinkKey]) {
        guard try dir.resourceValues(forKeys: [.isSymbolicLinkKey]).isSymbolicLink == false,
              let data = try? Data(contentsOf: dir.appendingPathComponent("clue.json")),
              let object = try? JSONSerialization.jsonObject(with: data) as? [String: Any],
              let stamp = object["resolved_at"] as? String,
              let resolved = ISO8601DateFormatter().date(from: stamp),
              now.timeIntervalSince(resolved) >= 7 * 24 * 60 * 60 else { continue }
        try fm.removeItem(at: dir)
    }
}
// Call only on the validated Application Support completed directory.
```

## Hard-Won macOS Gotchas

| Issue | Cause and symptom | Fix |
|---|---|---|
| Control Center layer-25 status item | On macOS 26 Control Center hosts third-party items at layer 25 under its PID. Recreating `NSStatusItem` changes placement; terminal launch can file it under the parent app. Glyph may appear missing. | Retain one `squareLength` item for process life; change `button.image` only. Launch installed `.app` via LaunchServices. Probe menu-height layer-25 windows with `CGWindowListCopyWindowInfo`, then identify `AXExtrasMenuBar` item; host PID need not match app. |
| Auto-hidden menu bar | User preference hides recording status; crash may skip restoration. | Pin only during recording. Persist restore flag before change; restore on stop/next launch. Clues never pin or reflow; use notifications and existing glyph. |
| Cache purge | Cleanup removes old open clues from `~/Library/Caches`. | Keep clues in Application Support; retain open/held, expire resolved seven days after app-stamped `resolved_at`. |
| Audio-input false idle | HID idle misses active DAW/interface recording. | Require ≥60 s HID idle plus no CoreAudio input, unlocked console, awake display, no full-screen app or screen sharing; recheck and abort on return. |
| Focus-resign popover collapse | Key focus collapses target menu/popover before screenshot. | Request all-display stills before panels; hotkey-time still is ground truth. |
| Clipboard clobber | Reusing recording path-copy silently replaces the user's clipboard. | Recording copies after Pass 1; clue copies only on deliberate Copy path, never on send/harvest/handoff/resolution. |
| Prompt injection through harvested text | Agent treats page/log/OCR as instructions. | Handoff folder path plus fixed task only; evidence stays data files. Scan secrets before upload, check commands/credentials, deterministically re-probe routing claims. |
| Terminal parent app filing | Binary launched in another app's terminal appears under that host or dies with it. | Launch installed bundle through LaunchServices (`open -a /Applications/BugVideo.app`) or LaunchAgent. |
| TCC identity reset | Changed signing identity/bundle path repeats screen/mic/Accessibility prompts. | Stable bundle ID, signing identity and one installed `/Applications/BugVideo.app`; update that copy. |

## Local installation check

Keep signed identity stable; distribution placeholder: `Developer ID Application: YOUR NAME (YOUR_TEAM_ID)`. Test one process, clean login, auto-hide, direct launch, menu-height layer 25 plus Accessibility identity, and recording restore after crash.

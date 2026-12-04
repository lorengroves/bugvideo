# Design system and screen contracts

## DES-SYS-001: tokens

| Group | Exact values |
|---|---|
| Color | Surface `#1C1C1E` with dark ultra-thin vibrancy; raised `#2C2C2E`; hover `#3A3A3C`; 1 px border `rgba(255,255,255,0.10)`; primary `#FFFFFF`; secondary `#98989D`; tertiary `#636366`. |
| State | Recording/error `#FF3B30`; active `#0A84FF`; processing `#FF9F0A`; ready `#30D158`; overlay dim `rgba(0,0,0,0.62)`. |
| Type | SF Pro Text/system. Caption 10/13 pt; small 11/14; body 12/16; semibold body 12/16 at 600; headline 13/18 at 600; timer 15/20 at 700 tabular. |
| Spacing | Base 4 pt; scale 4, 8, 10, 12, 16, 20. Popover inset 12; row gap 8; section gap 10. |
| Radius | Popover/dialog 14 pt; HUD and clue pill 12; buttons/rows 8. HUD shadow `0 4px 12px rgba(0,0,0,0.35)`. |
| Access | Body contrast ≥4.5:1, 44×44 pt quick-action targets, labeled controls for VoiceOver, full keyboard access, and static Reduce Motion states. |

Use one state accent in a row. The status bug is an 18×18 pt image in a square status slot. Its states are monochrome idle, red no-audio with label, live audio meter, amber recording processing, and monochrome open-eye clue gathering. Never create a second status item for animation.

## Screen dimension registry

| ID | Surface | Native points | @2x render | Key behavior |
|---|---|---:|---:|---|
| DES-SCR-001 | Idle popover | 320×380 | 640×760 | 14 pt radius; record toggle off, native Audio Input choice, three icon-only 44 pt quick actions, report and storage actions. |
| DES-SCR-002 | Recording popover | 320×420 | 640×840 | Record toggle on, tabular timer, 12-segment mic meter, marks count, stop action, live mic choice. |
| DES-SCR-003 | No-mic HUD | 240×44 | 480×88 | Upper right, 16 pt margin, red 1.5 pt border flashing at 0.5 s steps; static with Reduce Motion. |
| DES-SCR-004 | Processing HUD | 280×64 | 560×128 | Upper center, 16 pt margin, amber spinner, pass badge, path-copied line only after Pass 1. |
| DES-SCR-005 | Box overlay | Display-native; showcase 720×420 | 1440×840 | Blue 2 pt border, four 12 pt handles; edit then click-through passive state. |
| DES-SCR-006 | Lightbox overlay | Display-native; showcase 720×420 | 1440×840 | 0.62 dim, white outer 2 pt ring, blue inner 2 pt ring, four 12 pt handles. |
| DES-SCR-007 | Trash dialog | 280×160 | 560×320 | 16 pt inset, 36 pt icon badge, Cancel and Delete All buttons, explicit size/count. |
| DES-SCR-008 | Clue lightbox + input | Lightbox display-native; pill 280×40 to 280×88; showcase 1440×900 | 2880×1800 | No lightbox hint chrome; separate dark Spotlight-style key field, arrow-only submit. |

### DES-SCR-008 placement and state

![Empty clue input under the capture rectangle](../assets/mocks/lightbox_default.png)

![Short note in the clue input](../assets/mocks/lightbox_typed.png)

![Four-line clue input](../assets/mocks/lightbox_expanded.png)

The 280 pt pill becomes key, never main; target app stays frontmost. `height = 24 + 16 × lines`: 40/56/72/88 pt for one to four lines; width stays fixed. Radius 12 pt, inside border 1 pt; padding L16/T12/B12/R8 pt. The 224 pt text area wraps, with 8 pt to arrow. At line five, height stays 88 pt and text scrolls with visible caret. Nearest edge stays fixed while growing. Placeholder: “Note the bug”; Accessibility labels: “Bug note”, “Submit clue”.

Arrow: 24×24 pt, radius 8 pt, right/bottom inset 8 pt; 16 pt `arrow.right`, 2 pt stroke, round caps; aligned to last line. Caret: 2 pt `accent-active`. Submit needs one non-space character. Return submits without newline or does nothing if disabled; Escape cancels. Both panels vanish in one frame without fade.

| Arrow state | Fill | Icon | Behavior |
|---|---|---|---|
| Disabled | `surface-elevated` `#2C2C2E` | `text-tertiary` `#636366` | No submit. |
| Enabled | `accent-active` `#0A84FF` | `text-primary` `#FFFFFF` | Submit by click or Return. |
| Hover | `accent-active` `#0A84FF` | `text-primary` `#FFFFFF` | Same visual as enabled. |
| Pressed | `text-primary` `#FFFFFF` | `accent-active` `#0A84FF` | Inverted while pressed. |

Pill: `surface` dark ultra-thin vibrancy (opaque in mock), 1 pt `border`, HUD shadow. Body/placeholder: `text-primary`/`text-secondary`, 12/16 pt, weight 400; caret: `accent-active`; system overlay scroller: `text-tertiary` in mock. `surface-elevated` marks disabled arrow. Placeholder avoids `text-tertiary`: contrast on `surface` falls below 4.5:1. Lightbox uses `overlay-dim`; throbber is a template image; macOS owns notification chrome. Button, pill, and text area follow the 4 pt grid.

![Input pill measurements and arrow states](../assets/mocks/pill_states.png)

In top-left coordinates, center over `R`: `pill.top = R.bottom + 12`, clamped 12 pt inside `V`. If `R.bottom + 112 > V.bottom`, flip above: `pill.bottom = R.top − 12`. The 112 pt allowance is 12 gap + 88 max height + 12 margin. If `R.top − 112 < V.top`, place inside `R`: `pill.bottom = R.bottom − 12`. Recompute without animation on moves; max-height placement avoids typing-induced flips. At `V.bottom = 900`: `R.bottom = 696` gives `696 + 112 = 808` (below); `R.bottom = 820` gives `820 + 112 = 932` (above).

The clear capture rectangle `R` has square corners; the adjusted mock is 584×300 pt. Draw a 2 pt `#FFFFFF` outer ring wholly outside `R` and a 2 pt `#0A84FF` inner ring wholly inside `R`. Four round 12 pt corner handles are centered on `R` corners, with white fill and a 2 pt blue ring inside each handle. Cover the whole display, including the menu bar, with `overlay-dim` outside the cutout. Captured evidence excludes dim, ring, handles, and pill.

![Input field flipped above the capture rectangle](../assets/mocks/lightbox_flipped.png)

![Lightbox and input engineering measurements](../assets/mocks/handoff.png)

### Throbber and notifications

The status glyph uses a 140×140 drawing space rendered at 18×18 pt in one square `NSStatusItem`. Retain the existing head, body outline, and 11 pt stroke. The eye cavity replaces the idle cutout: center `(70,88)`, radius 28. Pupil radius is 12, with center y = 88. Rear leg roots move to `(36,98)` and `(104,98)` so round caps clear the eye; other roots retain the idle glyph geometry. Rest tips are L1 `(14,40)`, L2 `(10,74)`, L3 `(14,108)`, R1 `(126,40)`, R2 `(130,74)`, R3 `(126,108)`; antenna tips AL `(44,12)` and AR `(96,12)`.

| Frame | Start | Tips differing from rest | Pupil x |
|---|---:|---|---:|
| 1 | 0 ms | L1 `(27,46)`, L3 `(27,102)`, R2 `(116,74)` | 70 |
| 2 | 160 ms | L1 `(14,30)`, L3 `(14,98)`, R2 `(130,64)`, AR `(106,18)` | 76 |
| 3 | 320 ms | AR `(106,18)` | 80 |
| 4 | 480 ms | L2 `(24,74)`, R1 `(113,46)`, R3 `(113,102)` | 70 |
| 5 | 640 ms | L2 `(10,64)`, R1 `(126,30)`, R3 `(126,98)`, AL `(34,18)` | 64 |
| 6 | 800 ms | AL `(34,18)` | 60 |
| Reduced static | Static | None | 70 |

Pre-render seven complete template images at 1×/2×. Six frames ×160 ms = 960 ms loop, 6.25 fps (<10 fps ceiling). Swap the existing item image from frame 1 on submit; idle after harvest. Reduce Motion uses static open-eye image. Add no label. Recording image takes priority over throbber.

![Six searching-eye frames and static Reduced Motion glyph](../assets/mocks/throbber.png)

macOS places notification containers; app supplies strings, icon, attachment, ordered `UNUserNotificationCenter` actions.

| Event | Title | Body template | Actions in registration order | Attachment |
|---|---|---|---|---|
| `clue.ready` | `Clue ready` | `“{note}” in {app}. Evidence saved to disk.` | Open folder; Copy path | Lightbox capture. |
| `clue.hold` | `Clue on hold: which repo?` | `“{note}” matches {repo 1} and {repo 2}.` | `{repo 1}`; `{repo 2}`; Not mine | Lightbox capture. |
| `clue.fixed` | `Fixed in {repo}` | `“{note}”. Before: {before}. After: {after}.` | Open report | One composed 640×240 px before/after image with captions. |

Replace line breaks with spaces. Truncate `{note}` at 32 characters with ellipsis; `{before}`/`{after}` at five words each. Clipboard changes only on **Copy path**. Ready follows harvest and idle glyph; fixed requires after image. Mock review sizes: width 344 pt, padding 12, radius 16, icon/thumbnail 36, text 13/16, action height 28; macOS controls actual layout.

![Collapsed and expanded notification cards](../assets/mocks/notifications.png)

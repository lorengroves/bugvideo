# Clue, router, and handoff contract

Files are local UTF-8; JSON uses stable keys and ISO 8601 UTC. Fsync temporary siblings before atomic replacement. Append one locked JSON event per line. `~` abbreviates the developer home. Open clues live under `~/Library/Application Support/BugVideo/Reports/clues/<id>/`; completed clues move to `clues/completed/<id>/`.

## Machine-readable schema core

JSON Schema draft 2020-12 covers five handoff files; apply the `events.jsonl` schema per line. Also validate worktree identity, nonce, subject visibility, and matching before/after rectangles.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$defs": {
    "clue.json": {
      "type": "object",
      "required": ["id", "note", "app", "status", "created_at", "resolved_at", "evidence"],
      "properties": {
        "id": {"type": "string", "minLength": 1},
        "note": {"type": "string"},
        "app": {"type": "string"},
        "status": {
          "enum": [
            "captured",
            "harvested",
            "investigating",
            "held",
            "routed",
            "routed_override",
            "external",
            "fixing",
            "fix_failed",
            "checker_pending",
            "verified",
            "resolved",
            "halted_wrong_repo_edit"
          ]
        },
        "created_at": {"type": "string", "format": "date-time"},
        "resolved_at": {
          "type": ["string", "null"],
          "format": "date-time"
        },
        "evidence": {
          "type": "object",
          "additionalProperties": {"type": "string"}
        },
        "attempt_count": {"type": "integer", "minimum": 0, "maximum": 6},
        "attempt_history": {
          "type": "array",
          "items": {"type": "object"}
        },
        "auto_promotion_ordinal": {
          "type": ["integer", "null"],
          "minimum": 1
        },
        "investigation_opened": {"type": "boolean"},
        "open_attempt": {
          "type": ["object", "null"]
        },
        "checker": {
          "type": ["object", "null"]
        }
      },
      "additionalProperties": true
    },
    "events.jsonl-line": {
      "type": "object",
      "required": ["event", "clue", "at"],
      "properties": {
        "event": {"type": "string", "minLength": 1},
        "clue": {"type": "string", "minLength": 1},
        "at": {"type": "string", "format": "date-time"}
      },
      "additionalProperties": true
    },
    "evidence-item": {
      "type": "object",
      "required": ["type", "repo", "weight", "proof"],
      "properties": {
        "type": {
          "enum": ["P1", "P2", "P3", "P4", "P5", "U1", "U2", "C1", "C2", "L1", "H1"]
        },
        "repo": {"type": "string"},
        "weight": {"type": "number"},
        "proof": {"type": "object"}
      },
      "additionalProperties": false
    },
    "routing.json": {
      "type": "object",
      "required": [
        "clue",
        "decision",
        "repo",
        "scores",
        "runner_up",
        "gates",
        "evidence",
        "discarded",
        "prior",
        "stale_build",
        "running_commit",
        "subject_fraction",
        "override"
      ],
      "properties": {
        "clue": {"type": "string"},
        "decision": {
          "enum": ["promote", "investigate", "hold", "external", "override"]
        },
        "repo": {
          "type": ["string", "null"]
        },
        "scores": {
          "type": "object",
          "additionalProperties": {"type": "number"}
        },
        "runner_up": {
          "type": ["number", "null"]
        },
        "gates": {
          "type": "object",
          "required": ["G1", "G2", "G3", "G4", "G5", "G6", "G7", "G8"],
          "properties": {
            "G1": {"type": "boolean"},
            "G2": {"type": "boolean"},
            "G3": {"type": "boolean"},
            "G4": {"type": "boolean"},
            "G5": {"type": "boolean"},
            "G6": {"type": "boolean"},
            "G7": {"type": "boolean"},
            "G8": {"type": "boolean"}
          },
          "additionalProperties": false
        },
        "evidence": {
          "type": "array",
          "items": {"$ref": "#/$defs/evidence-item"}
        },
        "discarded": {
          "type": "array",
          "items": {"type": "object"}
        },
        "prior": {
          "type": ["number", "null"]
        },
        "stale_build": {"type": "boolean"},
        "running_commit": {
          "type": ["string", "null"]
        },
        "subject_fraction": {"type": "number", "minimum": 0, "maximum": 1},
        "override": {"type": "boolean"}
      },
      "additionalProperties": false
    },
    "investigation.json": {
      "type": "object",
      "required": ["items"],
      "properties": {
        "items": {
          "type": "array",
          "items": {
            "type": "object",
            "required": ["type", "repo", "check_cmd", "expected"],
            "properties": {
              "type": {
                "enum": ["P1", "P2", "C1", "C2", "L1"]
              },
              "repo": {"type": "string"},
              "check_cmd": {
                "type": "array",
                "items": {"type": "string"}
              },
              "expected": {
                "oneOf": [
                  {"type": "string"},
                  {
                    "type": "array",
                    "items": {"type": "string"}
                  }
                ]
              }
            },
            "additionalProperties": false
          }
        }
      },
      "additionalProperties": false
    },
    "resolution.json": {
      "type": "object",
      "required": ["verification_passed", "audit_passed", "merge_approved", "repo", "report", "before", "after"],
      "properties": {
        "verification_passed": {"type": "boolean"},
        "audit_passed": {"type": "boolean"},
        "merge_approved": {"type": "boolean"},
        "repo": {"type": "string", "minLength": 1},
        "report": {"type": "string", "minLength": 1},
        "before": {"type": "string", "minLength": 1},
        "after": {"type": "string", "minLength": 1},
        "before_image": {"type": "string"},
        "after_image": {"type": "string"}
      },
      "additionalProperties": false
    }
  }
}
```

## Files and schemas

Examples are version 1. Keep required keys even when `null` or empty; preserve extensions. Confine `evidence` and `report` paths to the clue folder; reject traversal and symlinks.

### `clue.json`

`id`, `note`, `app`, `created_at`, `resolved_at`, and `evidence` identify and describe a clue; `status` tracks its state. The governor alone changes `attempt_count`, `attempt_history`, `auto_promotion_ordinal`, `investigation_opened`, `open_attempt`, and `checker`. The app preserves extensions when stamping resolution.

`status` takes the schema enum values; the tripwire sets `halted_wrong_repo_edit`.

```json
{
  "id": "clue-20261204-104500-a1b2", "note": "total clipped", "app": "Invoice Demo",
  "status": "harvested", "created_at": "2026-12-04T10:45:00Z", "resolved_at": null,
  "evidence": {"crop": "crop.png", "hotkey_display_1": "display-1.png", "screen_history": "unavailable"},
  "attempt_count": 0, "attempt_history": [], "auto_promotion_ordinal": null,
  "investigation_opened": false, "open_attempt": null, "checker": null
}
```

`context.json` holds `hotkey`/`send` snapshots, cursor, display ID/bounds, `initialRect`, `finalRect`, `stillRequestsBeforeInput`. Snapshots hold frontmost app PID/name/bundle ID/executable, wall/host times, window IDs/PIDs/titles/bounds/layers, PID start seconds/microseconds, user/system CPU nanoseconds, and footprint. Rectangles use top-left Quartz global points. Record missing values.

### `events.jsonl`

Preserve event order; never rewrite. `event`, `clue`, and `at` identify what happened, to which clue, and when.

```json
{"event":"hotkey","clue":"clue-20261204-104500-a1b2","at":"2026-12-04T10:45:00Z","display_id":1}
{"event":"submitted","clue":"clue-20261204-104500-a1b2","at":"2026-12-04T10:45:03Z","dismiss_ms":28}
{"event":"harvested","clue":"clue-20261204-104500-a1b2","at":"2026-12-04T10:45:12Z","bytes":1843200}
```

### `routing.json`

This file is a proof record, not model prose. Code supplies routing proof; models cannot edit it. `clue`/`decision`/`repo` identify the choice; `promote` requires all gates. `scores`, `runner_up`, `prior`, `stale_build`, and `running_commit` explain ranking; `gates`, `subject_fraction`, `evidence`, `discarded`, and `override` record proof and exceptions. Each evidence item gives `type`, `repo`, `weight`, and `proof`.

```json
{
  "clue":"clue-20261204-104500-a1b2", "decision":"promote", "repo":"acme-web",
  "scores":{"acme-web":46.9897,"acme-ios":-3.0103,"acme-api":-3.0103},
  "runner_up":-3.0103,
  "gates":{"G1":true,"G2":true,"G3":true,"G4":true,"G5":true,"G6":true,"G7":true,"G8":true},
  "evidence":[{"type":"P1","repo":"acme-web","weight":30,"proof":{"commit":"a1b2c3d"}},{"type":"U1","repo":"acme-web","weight":12,"proof":{"host":"web.acme.example"}},{"type":"H1","repo":"acme-web","weight":8,"proof":{"alias":true}}],
  "discarded":[],"prior":-3.0103,"stale_build":false,"running_commit":"a1b2c3d",
  "subject_fraction":0.91,"override":false
}
```

### `investigation.json`

One read-only `items` investigation may propose `check_cmd`/`expected` per repo. Router rebuilds argv and verifies build-stamp commit, PID cwd, bounded PID logs, or literal search. Ignore confidence and arbitrary commands.

```json
{"items":[{"type":"C2","repo":"acme-web","check_cmd":["git","-C","/home/developer/projects/acme-web","grep","-I","-l","-F","-e","Total due by Dec 18"],"expected":["Total due by Dec 18"]}]}
```

Rescore once; if gates fail, write `hold`. Preserve evidence hashes; finish within 600 s of investigation start. Initial evidence needs live PID-start match and hotkey wall time from one second future to 120 seconds old. Rescore needs the 600 s window and live P2 or static P1/C1/C2/L1 proof.

### `resolution.json`

Accept only true `verification_passed`, `audit_passed`, and `merge_approved`; require `repo`, `report`, `before`, and `after`. App then stamps `resolved_at`. Optional `before_image`/`after_image` must match `context.json` final rectangle. First 20 automatic promotions need separate nonce/ordinal-bound cross-family checker approval of route and fix.

```json
{
  "verification_passed":true,"audit_passed":true,"merge_approved":true,
  "repo":"acme-web","report":"report.md",
  "before":"Total overlaps its label","after":"Total and label are distinct",
  "before_image":"before.png","after_image":"after.png"
}
```

## User repo registry

Store fictional `registry.example.json` at `~/.config/bugvideo/registry.json` or `~/Library/Application Support/BugVideo/registry.json`. Resolved roots must equal `git rev-parse --show-toplevel`; dedupe by `--git-common-dir`, exclude missing/duplicates. Default to headless verification.

```json
{
  "version":1,
  "repos":[
    {"repo_id":"acme-web","root":"/home/developer/projects/acme-web","bundle_ids":[],"team_id":"","dev_ports":[4173],"domains":["web.acme.example"],"title_patterns":["Invoice Demo"],"aliases":["invoice"],"docs":{"prd":"docs/PRODUCT.md","eng":"docs/ENGINEERING.md","design":"docs/DESIGN.md"},"design_system":"docs/DESIGN.md","verify_headless":"npm test"},
    {"repo_id":"acme-ios","root":"/home/developer/projects/acme-ios","bundle_ids":["com.example.acmeios"],"team_id":"EXAMPLETEAM","dev_ports":[],"domains":[],"title_patterns":["Acme iOS"],"aliases":["ios"],"docs":{"prd":"docs/PRODUCT.md","eng":"docs/ENGINEERING.md","design":"docs/DESIGN.md"},"design_system":"docs/DESIGN.md","verify_headless":"xcodebuild test"},
    {"repo_id":"acme-api","root":"/home/developer/projects/acme-api","bundle_ids":[],"team_id":"","dev_ports":[8080],"domains":["api.acme.example"],"title_patterns":[],"aliases":["api"],"docs":{"prd":"docs/PRODUCT.md","eng":"docs/ENGINEERING.md","design":""},"design_system":"","verify_headless":"python3 -m unittest"}
  ]
}
```

## Deterministic deciban router

Score each repo's strongest verified item per family: process `P` (P1 build stamp/commit 30; P2 live PID/port → cwd → git root 20; P3 executable paths 17; P4 signed bundle/team 15; P5 unsigned bundle 10), address/title `U` (U1 registered domain 12; U2 title pattern 5), content `C` (C1 ≥2 distinctive literals 12; C2 one 6), PID logs `L` (L1 bounded repo-tied log 10), alias `H` (H1 whole-word alias 8). Literals: 12–200 characters, unique across roots; search failure proves nothing.

For `N ≥ 2` roots, `prior = −10 × log10(N − 1)`; `score(repo) = prior + Σ over P,U,C,L,H [max verified weight in that family]`. Fewer fail closed. If running commit is not ancestor of candidate HEAD, subtract 6 from top candidate, then reorder and compute margin. Stale penalty cannot replace a gate.

| Gate | Exact condition |
|---|---|
| G1 | Top score ≥ 13 decibans. |
| G2 | Top score minus runner-up ≥ 13 decibans. |
| G3 | At least one P item for the top repo. |
| G4 | At least two distinct evidence families for the top repo. |
| G5 | No P item or exact-domain U1 item identifies another repo. |
| G6 | Top is a valid registered, existing git root. |
| G7 | Evidence fresh under the live PID/time and immutable-evidence rules above. |
| G8 | One target subject window occupies ≥0.75 of the final rectangle, accounting for occlusion. |

**Worked example 1, promotion:** three valid repos give `prior = −10log10(2) = −3.0103`. For acme-web, P1 30 + U1 12 + H1 8 = 50, so score 46.9897. Other repos have no evidence, each −3.0103; margin 50. Suppose the PID is live, capture age 12 s, subject fraction 0.91 and no conflicting P/U1. G1–G8 all pass. If a U2 title also matches acme-web, U remains 12, because U1 is stronger; score does not rise. If the running commit is stale, subtract 6: top 40.9897 and margin 44; gates still pass in this example, with `stale_build: true` recorded.

**Worked example 2, hold after investigation:** with three roots, acme-ios receives P5 10 + H1 8, giving 14.9897, while acme-api receives U1 12, giving 8.9897. The margin is only 6, so G2 fails. G5 also fails because U1 identifies acme-api, even though acme-ios has a process anchor and two families. The first decision is `investigate`; a single read-only investigation may propose a fact, but if no new verified evidence removes the conflict, the second decision is `hold`. A model cannot raise the score or waive G5.

Unregistered domain without process proof gives `external`. User selection records `override` for registered repo; Not mine holds. Bind worktree/git common directory and snapshot roots before handoff. Writes outside authorized worktree halt and notify.

## Loop governor, idle gate, and handoff

Lock ledger and shared fix/checker-repair counter: six attempts or 14,400 active seconds; deny attempt 7. Consult another model family after each third or two identical consecutive failures; after failure 6, consult on split/reroute/abandon, then hold. ≤2 active clues. First 20 **automatic** promotions need cross-family route and fix/verification review in separate nonce-bound checker record. Repairs count; checker cannot reset limits or validate unregistered route.

Focus-capable work needs HID idle ≥60 s, **no active CoreAudio input**, unlocked console, awake display, no full-screen app or screen sharing. Recheck; abort/requeue on closure without failed-fix count. V2 permits process-addressed Accessibility, browser evaluation, CLI; forbids raw mouse/keyboard synthesis. Prefer headless verification.

Adapter inputs: validated clue directory, registered repo root, immutable proof, fixed task, cancellation token. Return job ID/events; report start, outputs, exit, verification, proposed writes. Write only authorized worktree/clue results. Governor wraps attempt lock, tripwire, conditional idle gate, timeout, secret/command checks. Adapters: Folder+Clipboard (manual Copy path), Claude Code CLI, Cursor, Codex CLI, custom script. Automatic handoff sends clue folder **path only** plus fixed instruction; OCR/log/page text stays untrusted data. Put executable names/flags in local adapter config, never evidence.

```swift
protocol ClueHandoffAdapter {
    func submit(clueDirectory: URL, repoRoot: URL, routingProof: URL,
                taskTemplate: String, cancellation: CancellationToken) async throws -> HandoffJob
    func events(for job: HandoffJob) -> AsyncStream<HandoffEvent>
    func cancel(_ job: HandoffJob) async
}
```

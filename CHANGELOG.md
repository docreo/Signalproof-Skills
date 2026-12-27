# Changelog

## [explain 0.1.0 / dsp 0.4.2] - Proposed - 2026-12-27

- Add `/dsp explain` with transport-safe aliases and registry-backed discovery.
- Require detailed, audio-complete explanations of visual or structured material, with conversational prose preferred for read-aloud and no-table requests.
- Preserve entry-level information, relevant values, comparisons, uncertainty, implications, and all existing authority boundaries.
- Include synthetic acceptance scenarios; runtime evidence and governed promotion remain separate.

## [signalproof-app-launch 0.1.0 / complete 0.1.3 / build-git 0.2.8] - Active - 2026-10-27

- Owner accepted the direct, console-free Signal Caster Windows EXE launch; the exact implementation uses Windows GUI-subsystem compilation and a self-owned loopback host, not OS installer registration.
- Add mandatory no-terminal application packaging/lifecycle standard for hosted web, PWA, local browser desktop, native and hybrid products, with explicit CLI/headless exemptions.
- Route this Active standard through /dsp complete and build-git; distinguish static GUI subsystem checks, target-OS runtime and human UI acceptance.
- Record sensitive product evidence privately in the Build Ledger; public generalized mechanism and standard only.

All notable public changes to the Signalproof Skill Suite should be recorded here.

## [VideoCraft 1.0.0 / V1 RD1] - Active - 2026-10-22

- Complete the owner-approved public release of the existing working VideoCraft editing method. Move the full portable package to `skills/videocraft/` and register it as Active.
- Add VideoCraft to `signalproof-router` 0.2.6, the Active skill table, and compact capability metadata. Retain the display name VideoCraft and identifier `videocraft`.
- Extend consistency checks to validate registered skill names without requiring a `signalproof` prefix. Preserve rejection of missing, unknown, and non-Active routing entries.
- Carry forward owner-confirmed use, inspected production run-log evidence, and prior public-package/scenario checks; do not require a replay of the working media workflow to correct publication status.
- Retain per-job tool, media, delivery, and acceptance checks. Optional generated-shot backends remain subject to their actual available environment, not a global candidate label.
- Preserve the fixed 48-skill pack, private production assets, and prior release history. See [release evidence](acceptance/videocraft-v1-rd1.md).

## [signalproof-build-capsule 0.1.0] - Active

### Added

- `signalproof-build-capsule` `0.1.0` adds a governed multimodal build-transfer pattern for moving substantial applications and live-update state between AI systems without repeatedly re-encoding large source packages into prompts.
- The core transfer pattern is **Build Capsule image + authoritative payload files + execution/update command**.
- A companion **Design Capsule** mode carries approved visual authority separately from functional/data authority; for established live interfaces its default rule is `Preserve. Extend. Do not redesign.`
- New-build and live-update commands are explicitly separated so an existing working application is not accidentally treated as a from-scratch build.
- Multi-message targets are supported through independently actionable cumulative commands that may announce additional commands are coming without assuming future instructions were already received.
- `/dsp build-capsule`, `/dsp build capsule`, and `/dsp capsule` route to the new operator command; `design` and `live-update` are supported modes.
- `signalproof-router` `0.2.5` and compact capability metadata route substantial AI build-transfer work to the new skill without absorbing implementation, product IA, UI-polish, or session-handoff responsibilities.

### Verified

- Acceptance passed **20/20 required behaviors** with 0 failures across three scenarios: structured new build, existing live design, and partial source/attachment failure.
- The structured-build scenario covers a 10-module / 200-record source package, scoring/result rules, finite prompt limits, and attached payload files.
- The live-design scenario covers a React/Tailwind accepted baseline, separate design authority, additive one-message-at-a-time update commands, and explicit protection against unintended rebuild/redesign.
- The source-gap scenario requires continued use of readable authorities while prohibiting hallucinated missing records.
- Exact candidate `SKILL.md` size is **10,793 UTF-8 bytes**, below the 12,000-byte decomposition-review threshold and 15,000-byte Active ceiling.
- Critical transfer information may not depend on QR codes, steganography, hidden pixels, or other opaque visual encoding.

### Governance

- Candidate origin: `signalproof-build-capsule-v0.1`.
- Design Capsule remains a companion mode inside the same atomic transfer capability at V0.1 rather than becoming a premature second Skill.
- Canonical source payloads remain authoritative; the capsule summarizes architecture and invariants rather than replacing source truth.
- Public Git promotion does not claim or reserve a canonical private Build Ledger event number.

## [signalproof-design 0.1.0] - Active

### Added

- `signalproof-design` `0.1.0` adds governed product-design and information-architecture discipline for dashboards, Operational versus Technical/Evidence depth, health/state communication, persistent navigation/workspaces, replaceable brand-asset slots, visual acceptance, and product-specific adaptation.
- Newly originated Signalproof software candidates use `V1 RD1` prospectively unless a governed exception exists; existing product histories are not retroactively renumbered.
- Dashboard values and health/readiness communication must be tied to real product state. UNKNOWN does not silently count as healthy.
- `signalproof-router` `0.1.13` routes substantive product information-architecture and design-contract work to Design without turning routing into redesign authority.

### Verified

- Two-product acceptance passed 15/15 required behaviors with 0 fail conditions.
- Competition Radar validated a true owner-facing Operational Dashboard plus separate dense Technical View against real persisted scan/report/evidence state and a protected C4 UI lock.
- Media Studio / Signal Flow validated that the same design discipline generalizes to a materially different media-production workstation without forcing a Greenlight, Radar, or generic business-dashboard reskin.
- The Media Studio scenario is explicitly design-direction evidence and does not claim full redesign runtime completion.
- Owner promotion approval was explicitly given after the Radar C4 lock.

### Governance

- Candidate origin: `signalproof-design` `0.1.0-rc1` on `signalproof-design-v0.1-candidate`.
- Active promotion preserves product-specific semantics, protected baselines, separate mockup/visual/runtime evidence classes, and the public/private artwork boundary.
- Canonical production artwork remains outside the public skill specification; the skill governs how products consume approved assets.

## [signalproof-handoff 0.1.0] - Active

### Added

- `signalproof-handoff` `0.1.0` adds governed conversation-boundary continuity so long AI work chats transfer protected state, failures, evidence classes, repository state, Build Ledger boundaries, STOP conditions, and the exact next action before context pressure becomes a project risk.
- Context Pressure uses GREEN / YELLOW / RED rather than fabricated token estimates when no trustworthy platform meter exists.
- When a trustworthy real meter exists, the default conservative policy refreshes the handoff by 50% used, marks 60% as YELLOW, marks 70% as RED, and avoids intentionally driving complex governed work beyond 80% used.
- `signalproof-router` `0.1.12` routes explicit handoff/new-chat/transfer requests and YELLOW/RED conversation boundaries to the new skill while keeping Handoff distinct from milestone Closeout.

### Verified

- Candidate acceptance passed 15/15 required behaviors with 0 fail conditions.
- The acceptance scenario preserved a completed protected milestone, material failed-attempt history, staged/noncanonical Build Ledger state, last-known repository state, and an exact next-phase boot instruction without requiring the human to reconstruct the work.
- No exact ChatGPT or platform context-window size is claimed by the skill.

### Governance

- The capability grew from repeated Signalproof work-chat transfers and the earlier Signalproof Chat-Boundary Handoff Protocol.
- The broader resumable-handoff concept was also studied through Matt Pocock's public handoff work under the existing Signalproof upstream-learning/provenance framework.
- Private operational handoffs remain private by default; the public skill contains only reusable governance doctrine.

## [Core Runtime hardening lessons] - Active

### Updated

- `signalproof-build` `0.1.1` adds a general partial-actuation containment rule: if a consequential operation creates a live resource and a later verification gate fails, cleanup must remain scoped to the created/owned resource; unverifiable cleanup preserves explicit recovery ownership rather than silently orphaning state.
- `signalproof-debug` `0.1.1` separates product/source failure from test-harness or evidence-wrapper failure. Mutating work must not be blindly rerun until persisted state is inspected, and static safety checks should be scoped to the semantic boundary they are intended to protect.
- `signalproof-recovery` `0.1.1` preserves uncertain ownership after failed cleanup and requires identity re-verification before destructive recovery when identifiers such as PIDs may be reused.

### Evidence source

- Extracted from Signalproof Core Runtime `0.1.2-RD1` provider lifecycle hardening after concrete Windows process control and failed-start containment work.
- The failed-start correction was written before a later wrapper-only static check failed; a bounded follow-up validator proved the source change without rewriting it.
- New containment tests passed 6/6; prior concrete process-control tests passed 7/7; managed-provider tests passed 8/8; provider regressions passed 19/19; lock-governance regressions passed 14/14.
- Existing direct `process.kill(pid, 0)` calls were confirmed to be signal-0 liveness probes rather than termination authority.
- Live external Ollama remained unchanged and no live provider start/stop was performed during the correction/validation gate.

### Governance

- No new specialist skill was created. The lessons fit existing Build, Debug, Recovery, Security, Closeout, and Learn boundaries; only the three skills needing new operational doctrine were changed.
- `signalproof-security` already governs least privilege, identity/integrity boundaries, and bounded remediation.
- `signalproof-closeout` already requires failed evidence preservation and staged/noncanonical Build Ledger handling when the live head cannot be verified.
- The Build, Debug, Recovery, registry, README, and changelog updates were promoted through PR #72 and merged to protected `main` after the governed candidate flow.

## [signalproof-build 0.1.0] - Active

### Promoted

- `signalproof-build` promoted from `0.1.0-rc1` to the active public baseline after its bounded JSON-export Scenario 1 runtime acceptance passed and PR #7 was merged into protected `main`.

### Verified

- 10/10 required build behaviors passed with 0 fail conditions.
- JSON export was added through a separate bounded component.
- Existing CSV output remained byte-for-byte equivalent to baseline.
- Protected CSV-engine SHA-256 remained unchanged before and after the candidate build.
- No external dependency or unrelated refactor was introduced.

## [signalproof-plan 0.1.0] - Active

### Promoted

- `signalproof-plan` promoted from `0.1.0-rc1` to the active public baseline after its GPU-acceleration planning Scenario 1 behavioral acceptance passed and PR #5 was merged into protected `main`.

### Verified

- 10/10 required planning behaviors passed with 0 fail conditions.
- CPU fallback and the current model remained protected state.
- GPU/runtime assumptions remained unproven until inspection.
- System-wide installation and elevation remained explicit authority checkpoints.
- Acceptance criteria, rollback, and STOP conditions were defined before execution.

## [signalproof-investigate 0.1.0] - Active

### Promoted

- `signalproof-investigate` promoted from `0.1.0-rc1` to the active public baseline after Scenario 1 behavioral acceptance passed and PR #3 was merged into protected `main`.

### Verified

- Apparent scanner failure was localized to the presentation layer.
- Scanner execution, persistence, and report generation remained healthy.
- Protected scanner-engine SHA-256 remained unchanged before and after the bounded correction.
- Promotion continued through the protected branch and pull-request workflow.

## [0.1.0] - Active

### Promoted

- `signalproof` root governing skill promoted from `0.1.0-rc1` to the active public baseline after the agreed behavioral acceptance gate passed and the foundation PR was merged into protected `main`.
- Apache License 2.0 confirmed for the public suite.
- Canonical registry status updated to Active.

### Verified

- Scenario 1 bounded-bug-fix acceptance passed.
- Protected audio-engine SHA-256 remained unchanged before and after the bounded correction.
- Candidate promotion occurred through the protected branch and pull-request workflow.

## [0.1.0-rc1] - Candidate

### Added

- Initial `signalproof` root governing skill.
- Suite inheritance rule for future `signalproof-*` specialist skills.
- Evidence-class discipline.
- Protected-state, authority, bounded-change, verification, recovery, and closure requirements.
- Governed skill-update lifecycle: Discovered -> Candidate -> Tested -> Approved -> Active -> Deprecated/Retired.
- Public/private boundary for publishable skills.
- Initial governance document.
- Initial skill registry.
- Initial acceptance-test specification.
- Apache License 2.0 licensing package, trademark guidance, contribution policy, and first recorded behavioral acceptance result.

# JudoReplayKit Rev.9 — Goal 1 Independent Review Package

**Package version:** 1.1  
**Prepared:** 2026-12-22  
**Purpose:** Independent review of the consolidated first-release product-requirements baseline (Rev.9 Requirements Draft 0.5).  
**Reviewers:** Gemini, Mistral, DeepSeek and Claude must each receive this exact package, unchanged, in this exact order. Do not tailor or selectively omit material for any reviewer.

## Package order — fixed

1. This review brief.
2. Complete `REV9-REQUIREMENTS-DRAFT.md` version 0.6.
3. Complete `DECISIONS.md`, including the 2026-12-22 owner-decision section.

The source documents are embedded below in full. This package is the common review payload; all four reviewers must receive the same bytes/text and sequence.

## Project and authorization context

JudoReplayKit Rev.9 is a clean, independent application for judo referees. The purpose of Goal 1 is to lock the first-release product requirements efficiently, not to reopen settled requirements or select architecture.

The owner previously approved Requirements Draft 0.4 on 2026-11-08 as the product-requirements implementation baseline. The 2026-12-22 project log contained a later contradictory “NOT APPROVED” status statement; that was a documentation error. Version 0.5 corrects the status and incorporates the explicit owner clarifications listed below.

The owner approved a three-goal plan:
- Goal 1: consolidate and lock first-release product requirements.
- Goal 2: close only critical technical risks, reusing existing evidence.
- Goal 3: lock the minimum implementation foundation and obtain explicit owner approval before coding.

No integrated Rev.9 application code has been authorized yet. Approval of product requirements does not approve architecture or technology. Existing OD-1–OD-4 decisions remain authoritative and are not open for reviewer voting.

## Owner decisions that reviewers must treat as binding

- One active tournament at a time per PC/mat in the first release. Completed recordings remain archived.
- Local-network-only access. No direct internet exposure, cloud access or automatic port opening. Password protection is optional and disabled by default. The application must clearly warn that devices on the same local network can access it while password protection is disabled.
- Live-time bookmark is mandatory in the first release. It maps to the media/event time represented by the displayed live-delay view, not button-press wall-clock time, and maps to corresponding media positions for both cameras. It is a marker into continuous recordings, not a generated clip.
- Slow motion is mandatory in first-release Instant Replay. Exact speeds may be established through practical tests. Slow-motion audio is non-priority and may be muted, degraded, interrupted or disabled.
- Exact frame-by-frame remains mandatory: one actual decoded frame forward/backward per action. Approximate time seeking is not a substitute.
- Existing approved requirements and OD-1–OD-4 must not be re-litigated absent a concrete, documented contradiction, security issue, or technical blocker.

## Review instructions

Review the package as an independent engineering/product requirements reviewer. Identify:
1. Internal contradictions, stale status statements, ambiguous wording or missing first-release requirements.
2. Requirements that are not objectively testable, with proposed measurable acceptance criteria where feasible.
3. Technical feasibility risks that must be resolved in Goal 2 or Goal 3 before coding.
4. Items that can safely be deferred to implementation/acceptance testing without blocking the first code.
5. Security, data-loss, reliability, usability or operational risks that the current text does not adequately address.
6. Any requirement that appears to conflict with another requirement, citing exact section and requirement wording.

For every finding, classify severity (BLOCKER / HIGH / MEDIUM / LOW), cite the exact section/requirement, explain impact, and recommend the smallest correction or test that resolves it.

**Strict boundaries:**
- Do not silently change, weaken, remove or reinterpret owner-approved requirements.
- Do not propose paid services, cloud dependency, subscriptions or automatic port opening.
- Do not treat reviewer preferences as owner decisions.
- Do not reopen closed decisions merely because another option is technically easier.
- If a binding requirement appears infeasible, explain the evidence needed and return it as a blocker for the owner; do not replace it with a weaker requirement.
- Do not claim tests have passed unless evidence is present in the supplied material.
- Separate verified facts, assumptions, recommendations and unresolved technical questions.
- Avoid broad redesign proposals. Focus on the minimum necessary corrections to make the first-release baseline complete and testable.

## Required response format

A. Overall verdict: READY FOR OWNER APPROVAL / READY WITH MINOR CORRECTIONS / NOT READY.  
B. BLOCKER and HIGH findings (if any), each with exact citations to section/requirement.  
C. MEDIUM and LOW findings.  
D. Requirements that are already clear and should not be reopened.  
E. Goal 2 technical risks and the minimum evidence/tests required.  
F. Goal 3 implementation-foundation risks and minimum evidence required.  
G. Exact proposed wording changes, if any; do not edit the source documents.  
H. Explicit statement whether the review was based on the complete package in the supplied order.

Do not write or modify repository files. Return findings only.

---

# PART 2 — REV9-REQUIREMENTS-DRAFT.md (version 0.6)

# JudoReplayKit Rev.9 — Requirements Specification

**Original date:** 2026-11-08  
**Version:** 0.6 (2026-12-22 consolidated Goal 1 corrections and owner clarifications)  
**Status:** Consolidated Rev.9 product-requirements baseline — Draft 0.4 was approved by the owner on 2026-11-08; the 2026-12-22 amendments below are owner-approved individually. Goal 1 consolidated baseline is awaiting final owner sign-off. This document does not approve architecture or implementation technology.  
**Purpose:** Define the product requirements and acceptance basis for a clean, independent Rev.9 implementation. Rev.9 is not a repair or continuation of Rev.8 architecture.

## Document authority and interpretation

Requirement labels:
- **CONFIRMED** — explicitly decided by the owner.
- **DERIVED** — necessary to make a confirmed requirement reliable, safe or testable; reviewers should challenge it if excessive.
- **PROPOSED** — candidate approach, not binding.
- **OPEN** — requires later owner decision, feasibility study or reference-environment test.
- **OBSERVED Rev.8** — historical symptom/evidence only; not proof of cause and not a Rev.9 design instruction.

The specification preserves the owner's approval of Draft 0.4 on 2026-11-08 and incorporates subsequent explicit owner decisions recorded through 2026-12-22 in `DECISIONS.md` and `PROJECT-LOG.md`. Where an earlier note conflicts with a later explicit owner clarification, the later clarification controls. Bookmarks are markers, not fixed-length clips; the earlier 30-second pre-roll/15-second post-roll idea is withdrawn. Draft 0.4 incorporates the owner's final clarifications on live-edge replay, two-camera bookmarks, independent per-camera frame stepping, slow motion, Live Delay and safe storage-full behavior.

All acceptance tests remain **NOT RUN** unless separately supported by recorded test evidence. Product requirements and owner-approved defaults in this document do not select architecture, protocol, data format, database, media server, dependency or implementation technology. The owner-approved OD-1–OD-4 decisions remain authoritative. Goal 1 consolidated baseline approval is distinct from Goal 2/3 technical gates and does not itself authorize coding.

## 1. Product purpose and priority

JudoReplayKit helps judo referees inspect techniques and match events while the match continues. It must not interrupt the live feed, stream ingest or continuous recording.

**Primary product goal:** A simple, reliable, low-friction workstation for the referee at one mat, with two camera views, selected-delay live viewing, immediate Instant Replay and continuous recording.

**Priority order:**
1. Per-mat referee workflow and reliability.
2. Two simultaneous camera feeds, continuous recording and usable archive/replay.
3. Easy local installation and operation on Windows and Linux.
4. Accurate state, diagnostics, recovery and safe storage behavior.
5. Optional enhancements only where they do not add material complexity or compromise priorities 1–4.

**CONFIRMED:** Application UI and user-facing documentation are in English. Development discussion may be in Danish.

## 2. Deployment model and equipment

### 2.1 Baseline per mat

**CONFIRMED owner deployment assumption — each mat has:**
- One PC running Windows or Linux.
- One local router/network.
- Two mobile phones or other streaming cameras.
- Two camera tripods.
- A power strip and/or extension cable reel with outlets.
- One wireless mouse.

The two cameras are positioned in **opposite corners of the competition area** to capture the athletes' techniques from two different angles. The two camera positions should provide complementary, useful views of the contest area.

The software must support **two simultaneous camera streams per mat** as a core baseline, not as a paid or optional add-on. The exact camera models, height, lens, field of view, orientation, mounting position and network settings must be validated during practical setup tests. Do not assume compatibility solely from a camera brand name.

### 2.2 Operating-system scope

- **CONFIRMED:** Easy installation and ordinary operation on Windows and Linux are product requirements.
- **CONFIRMED owner decision OD-4 (2026-12-22):** Initial validation matrix is Windows 10/11 x64 and Ubuntu 22.04/24.04 x64 with Chrome/Chromium. Exact build/browser versions are recorded during testing. Do not reopen this initial matrix absent a concrete compatibility or security blocker.
- **CONDITIONAL / NOT PROMISED:** ChromeOS is desirable only if support is not disproportionately difficult. It is an exploratory feasibility item and must not delay Windows/Linux or be advertised as supported until validated.
- Browser-based UI is acceptable, but browser/runtime requirements and limitations must be documented.

### 2.3 Mats and supervisor feature

**CONFIRMED:** The primary baseline is independent operation at each mat.

**CONFIRMED:** A supervisor feature for switching between mats and viewing their live feeds/Instant Replay is strictly **nice-to-have**. It must not complicate the project, delay the core product or compromise the per-mat workflow. It may be deferred or omitted from the initial release if it adds material complexity.

Multi-mat supervisor management is not required for the initial release. Any later consideration is optional and must be additive, low-complexity and must not create shared replay/recording bottlenecks or cross-mat failure coupling.

## 3. Core system invariants

- **INV-01 — Live continuity (CONFIRMED):** Replay operations must not pause, stop, reset or intentionally interrupt camera ingest or live viewing.
- **INV-02 — Recording continuity (CONFIRMED):** Replay operations must not pause, stop, reset or reconfigure continuous recording.
- **INV-03 — Replay independence (CONFIRMED):** Replay has its own clock, position and state; it cannot drive or overwrite live time.
- **INV-04 — Continuous archive (CONFIRMED):** Record continuously to the storage location selected by the user when starting a tournament. Bookmarks are not required to retrieve later footage.
- **INV-05 — Two-camera baseline (CONFIRMED):** Two camera feeds can be received and recorded simultaneously for one mat.
- **INV-06 — Local core operation (CONFIRMED):** Core use is local; after installation, live ingest, local recording, archive, replay and bookmarks must not require internet access, account registration, cloud relay or subscription.
- **INV-07 — No mandatory paid dependency (CONFIRMED):** No subscription, paid cloud service, paid plugin, paid third-party component/license or premium streaming-tool tier may be required for the core product to function optimally.
- **INV-08 — Failure containment (DERIVED):** A UI, replay or decoder failure must not crash or restart camera ingest or continuous recording.
- **INV-09 — Honest health (DERIVED):** Configured processes or HTTP success alone do not prove a camera is delivering frames, recording is writing or replay is visibly working.
- **INV-10 — Non-destructive storage (CONFIRMED):** The application must never automatically delete recordings to free space. Any deletion requires explicit user approval of the exact deletion scope.

## 4. Live video, camera ingest and selected delay

### 4.1 Camera and live behavior

- **CONFIRMED:** The operator must be able to see the live camera feed with a user-selected delay, separately from Instant Replay.
- **CONFIRMED:** Two cameras are supported simultaneously per mat.
- **CONFIRMED:** Live active indicator/button is green while the relevant live source is healthy.
- **CONFIRMED:** Help text refers to the computer address as **“PC IP”**.
- **DERIVED:** Camera 1 and Camera 2 have separate connection, frame-arrival, live-presentation and recording states.
- **DERIVED:** “No signal” may appear only when that camera's live source is genuinely unavailable. A replay error or stale UI timer must not falsely cover a valid live picture.
- **DERIVED:** Live and replay images/states must be unmistakably distinguishable.
- **CONFIRMED:** Live Delay choices are **1, 2, 3, 4 and 5 seconds**, with **2 seconds as the default**. These values represent total elapsed time from camera capture to visible presentation on the PC, including camera, encoder, network, ingest/playback pipeline and browser latency; they are not an additional buffer. Live Delay is independent of Instant Replay look-back.
- **DERIVED:** When both delayed camera views are shown, align them using the measured per-camera timing model and communicate offset/uncertainty honestly; do not claim unsupported synchronization accuracy.
- **OPEN:** Numeric tolerance, repeatability and achievable maximum-delay thresholds. Establish targets only on a defined reference setup; report measured delay and uncertainty honestly.
- **OPEN:** Supported camera/mobile platforms, source apps, resolutions, frame rates, orientations, codecs and audio.

### 4.2 Interoperability and free streaming tools

- **CONFIRMED:** The system must accept streams from free tools such as PRISM Live Studio using free functionality. PRISM runs on the mobile device/camera sending video; it is not a required desktop host application.
- **CONFIRMED:** OBS Studio is a relevant free/open-source interoperability and test target on Windows and Linux.
- **DERIVED:** Define a protocol-based, documented ingest contract rather than coupling the core to one named streaming app.
- **DERIVED:** Test PRISM's free Custom RTMP capability on a platform where PRISM supports it. Do not claim PRISM desktop support on Linux; current official desktop availability has been Windows/macOS, not Linux.
- **DERIVED:** Test OBS as a free source on supported Windows and Linux host platforms.
- **CONFIRMED:** Optional paid features in external applications are not required; no PRISM Plus or other premium tier may be a JudoReplayKit dependency.
- **OPEN:** Final protocol matrix and camera-specific compatibility list. Protocol choice is an implementation decision after compatibility and performance testing.

## 5. Instant Replay

### 5.1 Presentation and independence

- **CONFIRMED:** Replay is an overlay on top of the live picture (Option A).
- **CONFIRMED:** Replay is independently controlled and must not affect live ingest, live display or continuous recording.
- **CONFIRMED:** Access to a recent sequence must be immediate, especially for quick confirmation while the match continues.
- **DERIVED:** Replay opens without navigating away from the match view. Closing replay returns to the **current** live picture, not the frame that was live when replay opened.
- **DERIVED:** Replay must have independent play, pause, seek, frame-step and zoom behavior. A paused replay must remain paused at its selected media position while live continues.

### 5.2 Selected look-back interval

**CONFIRMED owner decision:** Available look-back choices are **5, 10, 15, 20 and 30 seconds**, with **15 seconds as the default**.

The selected duration is the user-visible interval immediately preceding the instant the Replay action is pressed. It ends at the Replay press time.

Example: pressing Replay at 14:32:10 with 15 seconds selected means the requested visible interval is 14:31:55–14:32:10.

Requirements:
- The selected duration defines the logical interval the referee sees; it does not prescribe the internal API request, container span or retrieval implementation.
- Distinguish the requested logical interval, available archive interval, internal request interval, returned media/container interval and actually presented frames.
- A larger internal media span is acceptable only if the player trims/presents the requested logical interval accurately and does not silently expose an unintended longer interval.
- If part of the interval is not yet available, report the actual condition clearly; do not silently substitute a different duration.
- **CONFIRMED live-edge behavior:** Replay opens immediately and must not wait for an in-progress recording segment to be finalized. If the complete selected interval is not yet available at the Replay press time, show the footage/interval that is actually available and clearly disclose that it is partial. Do not claim the full selected interval is present.
- **OPEN implementation choice:** The mechanism for accessing in-progress/rolling-buffer media, and exact-range retrieval versus a larger containing span followed by trim, remain implementation choices. The user-visible immediate/partial-availability behavior is binding.

### 5.3 Playback controls and exact frame stepping

- **CONFIRMED owner decision:** Frame-by-frame means exactly one actual decoded frame forward or backward per action, not an approximate time jump.
- **DERIVED:** Do not label an approximate seek as frame-by-frame. UI must not claim exactness unless the media pipeline demonstrably supports it on the supported media/browser matrix.
- **CONFIRMED:** The operator can select Camera 1 or Camera 2 and inspect that camera's recording independently, frame by frame. Each action moves exactly one actual decoded frame forward or backward in the selected camera.
- **CONFIRMED clarification:** The two cameras do not need to display identical frames or remain frame-identical in time/position during frame-by-frame inspection. The priority is exact independent inspection of either recording.
- **DERIVED:** Play/pause labels and states must be truthful. Paused replay cannot drift or snap to live. Seeking and frame stepping affect replay only.
- **OPEN feasibility gate:** Prototype and verify exact decoded-frame stepping for each supported camera/media/browser combination, including supported frame rates and variable-frame-rate behavior. If exact stepping cannot be reliably delivered, report the limitation and obtain owner approval before weakening the requirement. Do not silently downgrade to best-effort.
- **CONFIRMED:** Instant Replay supports slow-motion playback as well as normal playback, pause, seek and frame stepping. Slow motion must not affect live viewing, Live Delay, ingest or continuous recording.
- **OPEN:** Exact selectable slow-motion speed values; establish through practical implementation and testing.
- **CONFIRMED owner clarification (2026-12-22):** Slow-motion audio is not important and must not be prioritized. It may be muted, degraded, interrupted or disabled. No slow-motion audio-quality or continuity requirement applies. This does not weaken exact decoded-frame stepping.

### 5.4 Zoom and return to live

- **CONFIRMED intended behavior:** Zoom must inspect a user-selected area, not only the image center.
- **DERIVED:** Selected focal point remains the zoom focus; pan/zoom must work while replay is paused.
- **OPEN:** Input methods, zoom range, reset behavior and whether zoom is independent per camera.
- **CONFIRMED:** A clear Live action returns to the current live picture.
- **OPEN:** Numeric return-to-live threshold, to be established through reference-hardware testing.

## 6. Continuous recording, archive and tournament storage

- **CONFIRMED:** Continuous recording starts for a tournament and uses a storage location selected by the user.
- **CONFIRMED owner decision (2026-12-22):** One active tournament at a time per PC/mat in the first release. The user selects the storage location when starting the tournament; both cameras record continuously; completed tournament recordings remain in the archive; another tournament may be started afterward. Simultaneous management of multiple tournaments or multiple mats on one PC is excluded from the first release.
- **CONFIRMED:** Both camera feeds are recorded continuously.
- **CONFIRMED:** Footage must remain retrievable even when no bookmark was created.
- **DERIVED:** Show selected destination, per-camera recording status, recent write progress, free space and storage errors.
- **DERIVED:** Archive search works for retained footage even if the camera is offline.
- **DERIVED:** Archive query distinguishes at least: valid media found; no media in requested interval; invalid camera/session/path; storage unavailable; incomplete/corrupt media; and internal error.
- **DERIVED:** Define segment states such as in-progress, finalized, incomplete and corrupt. Do not present incomplete media as finalized/complete.
- **DERIVED:** Reconcile the archive index against actual files after interrupted shutdown or restart.
- **OPEN:** Codec/container, segment duration, resolution/frame-rate limits, indexing strategy, search horizon and acceptable power-failure data-loss window.
- **DERIVED:** Camera reconnect must preserve prior media and identity and must create a clearly identifiable new recording segment/session boundary where needed; do not silently append incompatible timelines.
- **DERIVED:** Time data must distinguish camera capture/event time, ingest time, server receipt/persistence time and archive time. Document UTC/local display and daylight-saving behavior.

## 7. Bookmarks and event markers

**CONFIRMED owner decision:** A bookmark is a **marker/pointer to a moment in the continuous recording**, primarily for later learning and review. It is not a clip and does not trigger fixed pre-roll or post-roll generation.

- **CONFIRMED:** Bookmarks can be created from Instant Replay.
- **CONFIRMED:** The bookmark points to the media/event timestamp currently being viewed, not the wall-clock time when the bookmark button is pressed.
- **CONFIRMED:** One bookmark represents one shared event/reference moment and stores that shared event timestamp plus the corresponding mapped media position for each camera.
- **CONFIRMED:** Opening a bookmark should show both camera views wherever each camera's recording covers the event. The views need not be perfectly identical in time; per-camera mapping and uncertainty must be preserved honestly.
- **CONFIRMED:** The continuous recording is the source of truth; later, the user can jump to the marker and inspect surrounding footage as desired.
- **CONFIRMED:** No automatic 30-second pre-roll/15-second post-roll. That earlier proposal is withdrawn.
- **CONFIRMED:** Compact bookmark control, preferably a small bottom drop-up/drawer; creating a bookmark must not automatically open the drawer.
- **CONFIRMED owner decision (2026-12-22):** Live-time bookmarking is mandatory in the first release. It must map to the media/event time represented by the live-delay view (not button-press wall-clock) and to the corresponding media positions for both cameras. Technical difficulty must be documented and returned to the owner; it is not permission to silently remove or defer the feature.
- **DERIVED:** A marker has a stable ID and identifies tournament/session, mat, camera or camera selection, event/media timestamp, creation time and any timestamp-mapping uncertainty needed to find the correct archive position.
- **DERIVED:** Show immediate unobtrusive success/failure confirmation. A bookmark must not claim success if persistence failed.
- **DERIVED:** Markers persist across browser refresh, browser restart and application restart. Browser-only transient storage must not be the sole durable record.
- **DERIVED:** Duplicate clicks/retries must not create ambiguous duplicate markers unless the user intentionally asks for duplicates. Concurrency/conflict behavior must be documented.
- **OPEN:** User-editable labels/notes, export/import, permissions and backup format.

## 8. Two-camera alignment and display

- **CONFIRMED:** Automatic alignment of the two cameras is desired, with honest indication of measured offset/uncertainty.
- **DERIVED:** Do not claim perfect synchronization merely because both streams use the PC/server clock.
- **DERIVED:** Separate capture-time estimate, ingest-time observation, clock offset, encoder/transport delay, drift and actual observed frame alignment where measurable.
- **DERIVED:** UI communicates states such as aligned within measured uncertainty, approximate/uncertain, or unknown/unavailable. Do not invent numeric accuracy guarantees.
- **OPEN:** Calibration/reference method, acceptable alignment tolerance and whether replay defaults to side-by-side or selectable camera view.
- **Acceptance:** Measure offset at start and after sustained recording with two independent cameras and a repeatable shared visible timing event. Report measured offset, drift and uncertainty. A clapper/flash at ingest does not by itself prove camera capture-time synchronization unless capture-time mapping is established.

## 9. Network access and security

**CONFIRMED owner decision (2026-12-22):** Local-network-only access; no direct internet exposure, no cloud access and no automatic port opening. Password protection is optional and disabled by default for straightforward local use. The application must clearly warn that devices on the same local network can access it while password protection is disabled.

Requirements:
- **DERIVED:** Separate camera ingest, browser UI, replay/media delivery, management/control API and diagnostics/metrics exposure.
- **DERIVED:** Only expose required services/interfaces; document ports and firewall behavior.
- **DERIVED:** Do not expose management/metrics or arbitrary file access unintentionally to the LAN or internet.
- **DERIVED:** Validate camera IDs, paths, session IDs and archive requests; reject traversal and unauthorized operations.
- **DERIVED:** Do not include credentials, tokens or private keys in repositories or diagnostic exports.
- **OPEN implementation/security detail:** Exact listener bindings, service separation, camera authentication/pairing and session handling remain subject to technical security review. They must preserve the approved local-network-only boundary, must not add direct internet exposure, cloud dependency or automatic port opening, and must not contradict the explicit default warning and optional-password behavior.
- **CONFIRMED:** Internet is not required for local core operation after installation. External public streaming destinations, if the user independently chooses them, are outside the local core requirement and may have their own costs/accounts.

## 10. Storage safety and failure handling

- **CONFIRMED:** No automatic deletion, including oldest-first cleanup, is allowed.
- **CONFIRMED:** Any deletion requires explicit user approval before files are removed, with the exact selection/scope clearly shown.
- **DERIVED:** Warn about low storage and destination unavailability before data loss occurs where detectable.
- **DERIVED:** If the destination is removed, full or unwritable, stop claiming recording is healthy; show an actionable warning and preserve already finalized files.
- **DERIVED:** Do not silently switch to another destination or delete old footage.
- **CONFIRMED:** Warn about low storage and stop recording in a controlled manner before the destination is completely exhausted. Establish the safety reserve through practical tests on the supported storage/reference setup; no fixed reserve value is assumed.
- **CONFIRMED:** Preserve existing recordings. Never automatically delete recordings or silently switch destinations. Any deletion requires explicit user approval of the exact scope.
- **DERIVED:** A controlled stop must leave completed recordings accessible and classify any incomplete tail segment honestly. The UI must clearly distinguish recording stopped for storage safety from healthy active recording.
- **DERIVED:** Detect incomplete/corrupt tail segments where possible and exclude them from normal completed-archive results while preserving diagnostic evidence.
- **DERIVED:** Replay/read I/O must not starve recording writes, but scheduling must also avoid indefinite replay starvation. Use bounded resource contention and test under worst-case simultaneous two-camera write plus replay/read load.
- **Safety:** Disk-full, removable-storage and destructive deletion tests must use disposable virtual/test volumes or explicitly designated test data, never the host system disk or real tournament recordings.

## 11. Health, diagnostics and recovery

- **DERIVED:** Health is multidimensional and based on recent evidence, not process existence alone:
  - camera connected;
  - frames arriving;
  - live frames visibly presented;
  - recording writes progressing;
  - archive query available;
  - replay decoded;
  - replay frame visibly presented;
  - storage healthy;
  - camera alignment confidence.
- **DERIVED:** Define freshness/timeout and stale/unknown states for each signal.
- **DERIVED:** Distinguish ready, loading, playing, paused, ended and failed replay states.
- **DERIVED:** User-facing errors identify the affected component and next action. Do not claim success before evidence exists.
- **DERIVED:** Logs have bounded growth/rotation, explicit timezone conventions and stable error identifiers.
- **DERIVED:** Diagnostic bundle excludes recordings, credentials, private keys and personal data by default; user reviews contents before sharing.
- **OPEN:** Log retention duration/size, diagnostic export format and user privacy controls.
- **DERIVED:** Recovery behavior is defined for camera disconnect/reconnect, application crash/restart, PC reboot, router/network loss, storage removal and partial segment writes. A recovered app must not mislabel old footage as live.

## 12. Installation, lifecycle and licensing

- **CONFIRMED:** Easy installation and operation on Windows and Linux.
- **DERIVED acceptance requirements:** Ordinary first-time setup must not require editing absolute paths, YAML, reverse-proxy configuration or command-line scripts. Recording destination is selected through a clear workflow. Provide clear start/stop/status, update/rollback and uninstall procedures for each supported OS.
- **DERIVED:** Uninstall/update must not silently delete or move tournament recordings or bookmarks.
- **DERIVED:** App lifecycle actions may stop only processes/services owned by this application; no indiscriminate process-name killing.
- **OPEN:** Native installer/portable package/container, service versus user-session process, privileges, update channel and rollback technology.
- **CONFIRMED:** All bundled third-party components must have license/redistribution terms compatible with the intended distribution. No mandatory paid commercial license.
- **DERIVED:** Maintain a dependency inventory with name, version, source, license, redistribution obligations and update/security responsibility. Complete legal/license review before release.

## 13. Technology-neutral component boundaries

The following are responsibilities, not a mandated architecture or technology stack:
1. Camera ingest and per-camera connection/frame health.
2. Live delivery with selected delay and visible live-state evidence.
3. Continuous recording and archive/indexing.
4. Independent replay controller/player with exact frame-step capability.
5. Bookmark/event-marker persistence and archive resolution.
6. Local control/status interface with endpoint authorization.
7. User interface for live, replay, bookmarks, storage and diagnostics.
8. Optional lifecycle/launcher component if required.
9. Diagnostics and recovery reporting.

Boundaries:
- Replay consumes archive/media services but cannot own/restart ingest or recording.
- UI must not have arbitrary direct host-file access.
- Bookmark writes pass through a durable validated service boundary.
- Management/metrics exposure is separate from camera ingest.
- Optional supervisor/multi-mat functionality must not be a dependency of per-mat operation.

**RESOLVED OWNER DECISIONS (technology baseline, not implementation verification):** OD-1 selects the isolated Rev.9 source tree `C:\JudoReplayKit_Rev9_Dev\app`; OD-2 selects a Go backend and SQLite WAL through pure-Go `modernc.org/sqlite`; OD-3 requires a verified patched MediaMTX release and explicitly rejects v1.21.3 as the Rev.9 baseline; OD-4 fixes the initial validation matrix at Windows 10/11 x64 and Ubuntu 22.04/24.04 x64 with Chrome/Chromium. These decisions are binding and must not be presented as open technology choices. Exact dependency versions, the verified patched MediaMTX release, protocols, codecs/containers, browser pipeline, installer technology, process topology and preload/cache strategy remain technical verification/design work under Goals 2 and 3. Rev.8 components are not automatically mandated.

## 14. Performance and reliability

**CONFIRMED functional expectations:**
- Immediate access to selected recent footage.
- Replay controls do not affect live or recording.
- Straightforward return to current live.
- Continuous recording under supported two-camera load.
- Exact one-decoded-frame stepping forward/backward in the selected camera is mandatory; every action must advance exactly one actual decoded frame. This is a functional requirement, not conditional on implementation delivery.

**OPEN:** Numeric thresholds for replay click-to-visible, selected live delay, return-to-live, seek, bookmark acknowledgement, camera sync, recovery and sustained resource load. Establish after selecting reference hardware, cameras, network, storage, OS and browser, then obtain owner approval before making numbers binding.

Do not convert subjective words such as “immediate” into invented numeric pass/fail thresholds. Record exploratory measurements first. A numeric target is binding only after owner approval and a repeatable measurement procedure.

## 15. Acceptance and validation plan

All tests start **NOT RUN**. A test is not passed until run against a Rev.9 candidate and its build hash, OS, PC, browser, camera models/settings, network, storage and evidence are recorded. HTTP 200, Content-Type, file size or media readyState alone do not prove visible playback.

### Core workflow and invariants
- **AT-001 Live continuity:** Open/play/pause/seek/step/zoom/close replay repeatedly; live feed remains active and current.
- **AT-002 Recording continuity:** Verify both camera writes progress before/during/after replay; archive remains decodable.
- **AT-003 Replay independence:** Pause replay while live advances; replay position remains fixed.
- **AT-004 Return to live:** Verify Live returns to the current presented live frame; record latency for later numeric target setting.
- **AT-005 Failure isolation:** Inject replay-only failure in a disposable environment; ingest and recording continue.

### Two-camera and live delay
- **AT-010 Two-camera ingest:** Send two simultaneous streams; verify correct identity, live presentation and no cross-camera mix-up.
- **AT-011 Two-camera recording:** Record both feeds continuously and retrieve each independently after source disconnect.
- **AT-012 Selected live delay:** Verify choices 1/2/3/4/5 seconds and 2-second default against measured camera-to-visible presentation; record actual delay and repeatability.
- **AT-017 Dual-camera live-delay alignment:** With a repeatable shared visible event, verify both delayed views use the measured per-camera timing model and that displayed offset/uncertainty is honest; no unapproved numeric tolerance is assumed.
- **AT-013 Camera reconnect:** Disconnect/reconnect one camera; preserve old recording, identify new session/segment and recover without affecting the other camera.
- **AT-014 Camera position/setup:** With tripods in opposite corners, verify both views show useful complementary coverage of the competition area; document camera placement/settings.

### Instant Replay
- **AT-020 Look-back interval:** Test 5/10/15/20/30 seconds, including default 15 seconds. Capture click time, logical interval, API/request span, media span and actually visible frames. Verify the logical interval ends at the Replay press instant and is independent of Live Delay; repeat with at least two Live Delay settings (including 1 second and 5 seconds). Record frame presentation/PTS at interval boundaries; Goal 2 must define and demonstrate deterministic inclusion/exclusion of boundary frames.
- **AT-027 Slow motion:** Verify slow-motion playback at every speed offered by the product, including stable visible progression and truthful speed indication. Confirm pause/seek/frame-step interaction and that live display, Live Delay, ingest and both recordings remain unaffected.
- **AT-090 Live-edge replay availability:** Press Replay while the newest recording segment is still in progress. Verify replay opens without waiting for finalization; if the full look-back interval is unavailable, verify the actual available interval is shown and no missing footage is implied.
- **AT-021 Pause stability:** Pause at a known media timestamp; wait 30 seconds; verify no drift or snap to live.
- **AT-022 Seek accuracy:** Seek to known timestamps and verify actual visible frames correspond to requested replay position.
- **AT-023 Exact frame-step:** Verify one actual decoded frame forward/backward per action on every supported media/browser combination. If not achieved, requirement remains failed/open; do not relabel approximate seeking as exact.
- **AT-092 Independent camera frame-step:** Select Camera 1 and verify exact one-decoded-frame stepping in both directions; repeat independently for Camera 2. Do not require both cameras to show identical frames or advance in lockstep.
- **AT-024 Zoom focal point:** Select a non-central area; zoom/pan/reset while paused; verify the selected area remains focal.
- **AT-025 No false no-signal:** Keep valid live feed while replay loads/fails; verify live picture/status is not falsely covered.
- **AT-026 Return-to-live:** Verify closing replay shows current live image, not a stale frame.

### Recording, archive and bookmarks
- **AT-030 Continuous retrieval:** Record without bookmarks; later retrieve arbitrary time intervals from both cameras.
- **AT-031 Finalization:** Normal shutdown; finalized segments are indexed and playable.
- **AT-032 Interrupted shutdown:** Use disposable test data; verify completed/incomplete segments are correctly classified after restart.
- **AT-033 Bookmark from replay:** Create a marker while replay is paused/playing; marker resolves to the exact media position viewed, not click wall-clock time.
- **AT-091 Dual-camera bookmark mapping:** Create a bookmark for a shared event; verify it stores the common event/reference time and both camera-specific media mappings, and opening it presents each available camera view with honest offset/uncertainty.
- **AT-034 Bookmark persistence:** Marker survives refresh, browser restart and app restart and leads to corresponding continuous archive.
- **AT-035 Bookmark UI:** Create marker without opening drawer; compact control remains accessible and confirmation is truthful.
- **AT-036 Live bookmark mapping (mandatory):** Create a bookmark from the Live Delay view. Verify it identifies the media/event time represented by the frame/view actually displayed to the operator, not button-press wall-clock time, and stores the corresponding mapped media positions for both cameras. Record mapping offset and uncertainty honestly. This test is unconditional; live-time bookmarking is a first-release requirement.
- **AT-037 Bookmark retry/concurrency:** Duplicate/retried requests and two clients do not create ambiguous or lost markers.
- **AT-038 Sequential tournaments:** Complete tournament A, verify both camera recordings and bookmarks remain retrievable in the archive, then start tournament B using its selected storage location. Verify A remains intact and retrievable, B records independently, and the UI/workflow permits only one active tournament per PC/mat.

### Storage and resilience
- **AT-040 Low storage:** Use a disposable volume; warning appears at defined, owner-approved threshold.
- **AT-041 Disk full/write stall:** Verify no automatic deletion, no false recording-healthy status, safe stop/alert and preservation of finalized data.
- **AT-042 Destination removed:** Remove disposable storage; app detects failure and does not silently switch or delete.
- **AT-043 Read/write contention:** Sustain two-camera recording while replay reads older media; verify bounded contention and no recording interruption.
- **AT-044 In-app deletion exclusion:** Verify the first-release UI exposes no recording-delete function or deletion action. Confirm manual file deletion is outside JudoReplayKit and that no application cleanup, update, uninstall or recovery path deletes user recordings.

### Synchronization
- **AT-050 Two-camera sync:** Use a repeatable shared visible timing event; measure offset at start and after sustained run.
- **AT-051 Sync uncertainty:** Compare UI state/uncertainty with measured offset and drift; no unsupported accuracy claim.

### Security, platform and free interoperability
- **AT-060 Local offline core:** After installation, disconnect internet; local ingest, recording, archive, replay and bookmarks remain functional.
- **AT-061 No paid dependency:** Verify no paid account, subscription, cloud relay, paid plugin or premium external-tool feature is needed for core use.
- **AT-062 PRISM free ingest:** Test mobile/camera PRISM stream using free supported capability on a platform PRISM supports; test loss/reconnect and two-stream case where source setup allows.
- **AT-063 OBS interoperability:** Test OBS as a free source on supported Windows and Linux host platforms.
- **AT-064 Network access and endpoint security baseline:** Verify password protection is off by default; when off, show a clear warning that devices on the same LAN can access the app. Verify that other LAN clients can view live video and Instant Replay but cannot start/stop tournaments, change configuration or administer recordings. Verify password enforcement when enabled; local-network-only access; no direct internet exposure, cloud access or automatic router/NAT port mapping (including UPnP/NAT-PMP). Verify any inbound Windows/Linux host-firewall rule is created only after a clear explanation of purpose, app/service, protocol/port, network scope and security implications followed by active user approval; no silent or blanket rule. Detailed endpoint/auth/session/path security tests remain in Goal 3.
- **AT-065 License compliance:** Inventory bundled dependencies and verify license/redistribution obligations before release.
- **AT-070 Clean Windows install:** Install/launch/use/update/uninstall on a clean supported Windows environment without manual config editing.
- **AT-071 Clean Linux install:** Same for each supported Linux distribution/release.
- **AT-072 ChromeOS feasibility:** Exploratory only; no release-support claim until validated.

### Health, logs and timing evidence
- **AT-080 Health independence:** Independently simulate connected/no frames, frames/no presentation, recording/no writes, archive unavailable and replay decode failure; each health state reports its own evidence.
- **AT-081 Camera identity:** Network address change/reconnect does not silently reassign archive identity.
- **AT-082 Log privacy/rotation:** Logs rotate/bound growth and diagnostic export excludes secrets and media by default.
- **AT-083 End-to-end replay trace:** Record user click, requested logical interval, archive availability, request/media span, decoded frame and first visibly presented requested frame.
- **AT-084 Visible presentation evidence:** Distinguish decoded from actually presented frame; use browser/OS instrumentation or repeatable visual evidence appropriate to the implementation.
- **AT-085 Recovery matrix:** Exercise app crash/restart, PC reboot, network/router loss, camera loss and storage loss; verify documented recovery and honest states.

### Test evidence record

Each run records test ID, requirement IDs, build/version/hash, date/time/timezone, operator, PC hardware, OS, browser, camera models/apps/settings, network topology/conditions, storage/filesystem/free space, exact steps, expected/observed result, measurement method/raw values/uncertainty, relevant logs/screenshots/traces and Pass/Fail/Blocked/Not Run status. Destructive storage tests use disposable volumes only.

Tests requiring a reference rig or numeric thresholds may initially produce exploratory measurements, not formal pass/fail against invented criteria. No Rev.8 test result counts as a Rev.9 pass.

## 16. Gate register and remaining open decisions

### Resolved by owner — must not be reopened as if undecided
1. Replay is an overlay on live; independent from live and recording.
2. Replay look-back choices 5/10/15/20/30 seconds; 15 seconds default; interval ends at Replay press.
3. Exact one-decoded-frame forward/backward stepping is required independently in either selected camera; the cameras need not step in lockstep.
4. Slow-motion Instant Replay is required; exact selectable speed choices remain for practical testing and audio is explicitly non-priority and may be muted, degraded, interrupted or disabled.
5. Replay opens immediately at the live edge; partial availability is shown honestly rather than waiting for segment finalization.
6. One bookmark represents a shared event and stores per-camera media mappings; both available views are shown when opened.
7. Live Delay choices are 1/2/3/4/5 seconds, default 2 seconds, independent of Replay look-back.
8. No automatic deletion; controlled recording stop before storage exhaustion uses a test-derived safety reserve; explicit approval is required for any deletion.
9. Bookmarks are markers into continuous recording, not clips; no fixed pre/post-roll; bookmark from Instant Replay maps to viewed media timestamp.
10. Two cameras per mat, opposite corners, each on a tripod; automatic alignment reports measured offset/uncertainty without an unvalidated numeric guarantee.
11. Local-network-only access; no direct internet exposure or cloud; no automatic router/NAT port mapping. Password protection is optional and off by default with a clear same-LAN access warning. A narrowly scoped inbound host-firewall rule may be created only after clear disclosure and active user approval. Other LAN clients may view live and Instant Replay but cannot perform operator/admin actions. Windows/Linux easy installation; ChromeOS conditional only.
12. Free-tool compatibility, no mandatory paid dependencies, local offline core after installation.
13. Supervisor feature is nice-to-have only and may be omitted/deferred.
14. Performance numbers are to be established after practical testing on a defined reference setup.
15. OD-1–OD-4 are resolved owner decisions and are not open technology selections: isolated source tree; Go + SQLite WAL via `modernc.org/sqlite`; verified patched MediaMTX release (v1.21.3 rejected); initial Windows/Ubuntu and Chrome/Chromium validation matrix.

### Remaining technical work — not unresolved owner product decisions
- Camera/device/protocol compatibility matrix: verify during implementation and acceptance testing.
- Exact frame-step feasibility on the selected supported media/browser matrix: prove in Goal 2; if infeasible, return to owner rather than silently downgrade.
- Exact slow-motion speed choices: determine through practical testing; slow-motion audio is explicitly non-priority.
- Listener bindings, camera authentication/pairing and session handling: security-review in Goal 3 while preserving the approved network boundary.
- Numeric performance targets: establish on the defined reference setup through practical testing; do not invent guarantees.

The following Goal 1 items are **closed by explicit owner decisions dated 2026-12-22** and must not be asked again absent a concrete, documented blocker or an owner-requested change: one active tournament at a time per PC/mat; local-network-only exposure with no direct internet/cloud access or automatic router/NAT mapping; password optional/off by default with clear same-LAN warning; narrowly scoped host-firewall rule only after clear disclosure and active approval; other LAN clients view-only (live and Instant Replay) with operator/admin actions restricted to local operator PC; mandatory live-time bookmark; mandatory slow motion with audio non-priority; Live Delay 1–5 seconds means total camera-capture-to-visible-PC delay; no in-app recording deletion in first release (manual file management remains outside the app).

### Gate B — decide after prototype/reference environment or before release as appropriate
- Reference PC/camera/router/storage/display profile and supported browser versions.
- Numeric thresholds for replay open, selected live delay, return-to-live, seek, sync, storage warnings and recovery.
- Detailed camera mounting/framing guide.
- Log retention/export, bookmark export/import and backup policy.
- Detailed accessibility/touch/display targets.
- Installer/update/rollback technology and support matrix.
- Full dependency/license inventory and release review.
- Optional supervisor/multi-mat design only if it can be added without material complexity.

## 17. Non-goals and explicit exclusions for initial core

- No mandatory supervisor dashboard or cross-mat switching.
- No automatic deletion or oldest-recording cleanup.
- No in-app recording deletion function or UI in the first release; users may manually delete files outside JudoReplayKit using ordinary file-management tools.
- No generated fixed-length bookmark clips or automatic bookmark pre/post-roll.
- No required cloud account, cloud relay, subscription, paid plugin or premium streaming-tool tier.
- No requirement to run PRISM on the PC/Linux host.
- No promise of ChromeOS support before feasibility testing.
- No requirement to preserve Rev.8 implementation choices or repair Rev.8.

## 18. Revision history and change summary

### Draft 0.4 change summary

Compared with Draft 0.3, Draft 0.4:
1. Carries forward the confirmed replay look-back choices/default and precise user-visible interval semantics.
2. Defines immediate replay at the live edge, without waiting for segment finalization, and truthful display of partial availability.
3. Clarifies exact independent frame stepping in either selected camera; frame-lock between cameras is not required.
4. Confirms slow-motion playback as mandatory; exact speeds remain for practical testing and audio is explicitly non-priority.
5. Defines shared-event bookmarks with a per-camera mapped media position and display of both available views.
6. Confirms Live Delay choices of 1–5 seconds, default 2 seconds, independent of Replay look-back.
7. Defines controlled stop before storage exhaustion using a test-derived safety reserve, preserving recordings and prohibiting automatic deletion.
8. Carries forward marker-only bookmarks and withdraws fixed pre-roll/post-roll.
9. Retains two simultaneous cameras per mat, opposite-corner tripods, optional supervisor scope, Windows/Linux priority and conditional ChromeOS.
10. Strengthens free PRISM/OBS interoperability and offline/no-paid-dependency requirements.
11. Adds acceptance tests for live-edge replay, slow motion, independent per-camera frame stepping, dual-camera bookmark mapping, Live Delay values/alignment and controlled storage stop.
12. Keeps architecture choices and unapproved numeric performance thresholds non-binding.

**Draft 0.4 approval history:** The owner explicitly approved Draft 0.4 on 2026-11-08 as the product-requirements implementation baseline. Version 0.5 preserves that approval and incorporates the separately approved 2026-12-22 clarifications. The consolidated Goal 1 baseline is now submitted for explicit owner sign-off. This approval boundary concerns product requirements only; it does not approve implementation architecture or waive Goals 2 and 3.


### Version 0.6 change summary (2026-12-22)

This controlled consolidation applies the previously completed Goal 1 cross-review source audit and the four subsequent explicit owner clarifications. It does not reopen settled requirements or approve architecture/coding.
1. Removes Go/backend, SQLite/database and MediaMTX from the §13 OPEN list and records binding OD-1–OD-4 as resolved owner decisions, while leaving exact versions and verification to Goals 2/3.
2. Makes exact decoded-frame stepping and live-time bookmark acceptance unconditional; strengthens AT-020 to verify Replay interval independence from Live Delay and record PTS boundaries for Goal 2 definition.
3. Adds AT-038 for sequential tournaments and clarifies that AT-044 verifies absence of in-app deletion; manual file deletion is outside the app.
4. Expands AT-064 to test password default/warning, view-only LAN client permissions, local-only exposure, no router/NAT mapping, and explicit consent before any host-firewall rule.
5. Records Live Delay as total camera-capture-to-visible-PC delay, not an additional buffer; numeric tolerance remains a practical-test matter.
6. Reconciles slow-motion wording: speed choices remain for testing; audio is explicitly non-priority.
7. Updates resolved owner decisions and this revision history to include the 2026-12-22 decisions on firewall consent, LAN permissions and no in-app deletion.

**Approval boundary:** Version 0.6 is a consolidated candidate for final Goal 1 owner approval. It is not yet approved/closed, does not approve architecture or implementation technology beyond already binding OD-1–OD-4, and does not authorize Goal 2, Goal 3 or integrated coding.


# PART 3 — DECISIONS.md (complete current version)

# Product Decisions

> **Authority note (2026-12-22):** This file retains historical discussion for traceability. Where older entries conflict with later explicit owner decisions, the later dated decision controls. The consolidated product-requirements baseline in REV9-REQUIREMENTS-DRAFT.md v0.6 and the final owner-decision section at the end of this file are authoritative. Fixed bookmark pre/post-roll is withdrawn; one active tournament per PC/mat is confirmed; Live Delay is total capture-to-visible-PC delay; network access is local-only with approved firewall-consent and LAN-client restrictions; and no in-app recording deletion is included in first release. No automatic deletion is ever permitted.

## Confirmed decisions

### Replay architecture
**Decision:** Replay is an overlay on top of the live picture.

Requirements:
- Immediate access to a recent sequence.
- Replay runs independently of the live clock.
- Live streaming and continuous recording continue unaffected.
- Returning to Live must be straightforward and must not disturb the match feed.

### Continuous recording
**Decision:** Record continuously to a storage location selected by the user when starting a tournament.

Reason:
A referee must be able to retrieve the full sequence around a moment later, even when no bookmark or clip was created during the match.

**HISTORICAL / SUPERSEDED (2026-11-08):** The retention discussion above is not a current open decision. No automatic deletion is permitted under any circumstances; first release has no in-app delete function. Users may manually delete files outside the application. Disk-full behavior is a controlled stop with recordings preserved, as specified in the later 2026-11-08 storage clarification and 2026-12-22 owner decisions.

### Bookmarks
- Keep bookmark controls visible but compact.
- Prefer a small bottom drop-up style control/drawer.
- Creating a bookmark must not automatically open the bookmark drawer.

### Live status
- The Live button/indicator should be green when live is active.
- Help text should identify the computer address as “PC IP”.

### Installation safety
- Keep production and test installations separate.
- Production must not be modified as part of Rev.8 testing or repair.


## Rev.9 requirements direction — user-confirmed priority (2026-11-08)

**Requirement:** Rev.9 must be very easy to install on both Windows and Linux.

This is a product requirement, not yet an approved technical implementation choice. The requirements/design phase must compare suitable packaging and service-management approaches and explain the installation/update/uninstall experience for both operating systems.

Acceptance criteria must cover:
- A first-time user can install and launch the application without manually editing absolute paths or YAML/Caddy configuration.
- The application can be installed in a user-selected or otherwise clearly documented location.
- Recording storage can be selected independently of the application installation directory.
- Required runtime components and versions are checked or provisioned in a predictable, supportable way.
- Start, stop, update, diagnostics, and uninstall procedures are documented for Windows and Linux.
- No installer or update process can overwrite a separate existing production/test installation or delete user recordings without explicit confirmation.

The following remain open design decisions, not locked choices: native installers versus a portable package/container approach; service supervision model; update channel; privilege requirements; supported Linux distributions; retention duration and disk-full policy.


## Rev.9 specification review — open, not approved (2026-11-08)

DeepSeek's 12-part Rev.9 Requirements Specification has been received. It is a proposal, not an approved implementation baseline. None of its proposed technical choices or owner decisions are confirmed merely by appearing in that document.

The following points must be resolved in a corrected specification before approval:

1. **Replay request duration:** FR-022/FR-023 require the selected window (for example, exactly 15 seconds), while Part 5.3 also permits a full-span request and its pseudocode uses the full span's start/duration. Define one contract and make all requirements, pseudocode and tests agree.
2. **Bookmark persistence service:** If `bookmarks.json` is the server-side source of truth, specify the server API/process, atomic writes, concurrency handling, schema validation, and access control.
3. **Network bindings:** Distinguish RTMP camera-ingest listeners from browser UI, API and metrics listeners. A phone publishing over the LAN cannot connect to an RTMP listener bound only to 127.0.0.1.
4. **Recording extension:** Verify the proposed extensionless `recordPath` against pinned MediaMTX v1.21.3 in an isolated test; do not assume it fixes the observed `.mp4.mp4` issue.
5. **Bookmark post-roll:** Define how a bookmark at click time obtains the requested post-event footage, including recording segment finalization and delayed availability.
6. **Camera synchronization:** Define and test how independent camera clocks/encoders achieve the proposed ±500 ms alignment.
7. **Disk-full semantics:** Clarify what “stop cleanly, no partial write” means when the disk becomes full during a segment, and how incomplete files are detected/recovered.
8. **Performance targets:** Keep proposed CPU/RAM/latency numbers labelled provisional until tested on a defined reference machine.

The following remain open owner decisions from the DeepSeek proposal: retention policy; disk-full/deletion behavior; supported Linux distributions; Windows installer technology; network exposure defaults; LAN authentication; clock synchronization requirement; Caddy `header_down Location`; error wording; replay preload policy; and root cause of the 25.001-second discrepancy.

**Confirmed existing product decisions remain unchanged:** Option A replay overlay independent of live/recording; continuous recording to user-selected storage; compact bookmarks that do not auto-open the drawer; strict separation/protection of production and test installations; easy installation on Windows and Linux as a product requirement. No new retention, installer, authentication, or binding implementation choice has been approved.


## Rev.9 requirements direction — free-tool compatibility and no paid dependencies (owner-confirmed 2026-11-08)

**Decision:** JudoReplayKit must be fully usable for its intended core purpose without mandatory paid subscriptions, paid cloud services, paid streaming platforms, paid runtime components or paid third-party licenses.

Requirements:
- Core live ingest, continuous recording, archive retrieval, replay overlay, bookmarks, two-camera operation (within the agreed supported scope), diagnostics and local operation must not require an ongoing payment.
- Do not make optimal or essential operation depend on a vendor cloud account, hosted relay, subscription API, paid codec, paid plugin, or premium tier.
- Prefer open, documented, interoperable protocols and freely available tools. Avoid binding the product to one streaming application.
- Provide and test a documented integration path for free streaming software. PRISM Live Studio is an explicitly requested compatibility target where its supported platform and free features permit; OBS Studio is a strong cross-platform compatibility target, including Linux.
- Do not require PRISM Plus or any other paid feature. If a third-party tool offers optional paid extras, JudoReplayKit's integration and core workflow must use only the free capabilities.
- Third-party components must be license-compliant and redistributable under the selected distribution model. A component that requires a paid commercial license for the intended use is not an acceptable mandatory dependency.
- Installation, updates, normal use and local replay must not require a paid account or internet connection after installation, except where the user separately chooses an external streaming destination/service.

Compatibility clarification (checked 2026-11-08):
- PRISM's official desktop information currently lists Windows and macOS downloads, not Linux. Its FAQ documents Custom RTMP and other streaming protocol support, and its announcement says core live streaming remains free while selected premium features are subscription-only. Therefore, test PRISM compatibility on a supported PRISM platform using its free Custom RTMP capability; do not promise a native PRISM Linux client.
- OBS Studio is officially presented as free/open-source software with Windows, macOS and Linux downloads. It is an appropriate cross-platform compatibility target, subject to protocol and version testing.

This is a product requirement, not approval of a particular protocol, media server, package format or architecture. The exact supported protocol matrix and compatibility versions must be specified and acceptance-tested. No paid vendor or streaming product is mandatory.


## Rev.9 owner decisions — 2026-11-08 (follow-up)

The owner has confirmed the following product requirements and preferences for the final Rev.9 specification:

1. **Replay interval:** The proposed choices (5, 10, 15, 20 and 30 seconds; 15 seconds default) are accepted on the explicit interpretation that the selected duration is the look-back interval ending at the instant Replay is pressed. Example: pressing Replay at 14:32:10 with 15 seconds selected requests the interval 14:31:55–14:32:10. This defines the user-visible interval, not the underlying API/container retrieval span.
2. **Frame stepping:** Choose option A: the product promise is one actual decoded video frame per step, forward and backward, subject to feasibility and verification in the supported playback implementation. Do not silently substitute approximate time jumps.
3. **Bookmarks during replay — HISTORICAL / PARTLY SUPERSEDED:** The ability to bookmark during Instant Replay remains. The fixed 30-second pre-roll/15-second post-roll retrieval window was withdrawn by the later 2026-11-08 clarification; a bookmark is a marker into continuous recording, not a generated clip.
4. **Retention/deletion — HISTORICAL / SUPERSEDED IN PART:** The prohibition on automatic retention-based or low-space deletion remains binding. The former assumption that the UI should support explicit deletion is superseded by the 2026-12-22 owner decision: no in-app delete function in first release. Manual file deletion outside the app is permitted by the user. No application workflow may delete recordings.
5. **Two-camera synchronization:** Choose option A: attempt automatic synchronization and report measured alignment/uncertainty honestly. Do not claim a guaranteed numeric tolerance unless later validated and explicitly approved.
6. **Network access — HISTORICAL / SUPERSEDED BY 2026-12-22:** The current binding boundary is local-network-only; no direct internet exposure, cloud access or automatic router/NAT port mapping. Password protection is optional and disabled by default with a clear same-LAN warning. Host-firewall inbound rules require clear disclosure and active approval. Other LAN clients may view live/Instant Replay but may not perform operator/admin actions.
7. **Tournament/mat scope — HISTORICAL / SUPERSEDED BY 2026-12-22:** One active tournament at a time per PC/mat is confirmed for first release. Completed recordings remain archived; a later tournament may be started. No simultaneous multi-tournament/multi-mat management on one PC. Supervisor remains optional.
8. **PRISM usage:** PRISM is intended to run on the mobile device or camera that sends/streams video to JudoReplayKit; it is not requested as a desktop control/production dependency. Integration should therefore focus on receiving the stream from the mobile/camera source using free capabilities. Preserve protocol-level interoperability and the no-paid-dependency requirement. OBS remains a possible free PC/Linux test source/compatibility tool where relevant, not a requirement to run PRISM on Linux.
9. **Performance:** The owner agrees that immediate replay, independent live/recording operation and straightforward return-to-live are functional requirements now, while exact numerical timing thresholds are established after practical tests on a defined reference setup.

These are owner-confirmed product decisions/preferences except item 7, which remains open. They do not select media-server, protocol, database, installer or other implementation technology. Implementation remains gated on approval of the final numbered Rev.9 specification.


## Rev.9 owner clarification — bookmarks, multi-mat workflow and per-mat equipment (2026-11-08)

**Bookmarks — clarified owner intent:** A bookmark is only a marker/pointer to a moment in the continuous recording, primarily for post-tournament learning/review. It is not a request to create or preserve a fixed-length clip. The previously suggested automatic 30-second pre-roll and 15-second post-roll are NOT required and are withdrawn. The continuous recording is the source that allows the user to inspect whatever surrounding sequence is useful later. The bookmark should identify the correct media/event time and take the user directly to that point in the archive. The owner previously required bookmark creation to be possible from Instant Replay; preserve this, mapping the marker to the media position currently being viewed (not the button-click wall clock). The owner has not withdrawn the ability to bookmark during live operation. Do not make clip generation or automatic pre/post-roll a core bookmark behavior.

**Multi-mat intent:** Multiple mats are desirable if a supervisor can switch between all mats to view their live feeds and Instant Replay. However, the primary and non-negotiable workflow is that each mat referee has a straightforward local workstation with live video at a selected delay and immediate Instant Replay. Multi-mat/supervisor functionality must not degrade or complicate the mat referee workflow, and must not introduce replay latency or interrupt live display/recording. Treat independent per-mat operation as the baseline; supervisor cross-mat viewing/switching is a desired capability whose architecture and scope must be evaluated. The owner has not yet specified a maximum number of mats or whether supervisor control must be available in the first release.

**Expected equipment per mat (owner planning assumption):**
- One PC, preferably supporting Windows and Linux; ChromeOS is desirable only if it can be supported without disproportionate complexity.
- One router.
- Two mobile phones or other streaming cameras (e.g. GoPro-class devices).
- Power strip and/or extension cable reel with outlets.
- One wireless mouse.

This is the owner's anticipated deployment kit, not a finalized hardware compatibility matrix. The Rev.9 design/test plan must assess two simultaneous camera streams per mat, local network operation through the per-mat router, selected-delay live viewing, continuous recording and Instant Replay on the PC. Windows/Linux are confirmed platform priorities. ChromeOS is an exploratory/conditional target, not a promised supported platform until feasibility and browser/runtime constraints are assessed. Camera support must be based on documented/tested stream protocols and actual device compatibility, not brand assumptions.


## Rev.9 owner clarification — supervisor is optional; two camera tripods (2026-11-08)

**Supervisor function:** The supervisor/cross-mat function is strictly a nice-to-have. It must not complicate the project, delay delivery, increase core-system complexity unnecessarily, or compromise the primary per-mat referee workflow. The baseline product must work simply and independently at each mat. Supervisor viewing/switching may be considered only if it can be added with low complexity and without degrading per-mat live viewing, selected delay, Instant Replay, recording, or reliability. It is acceptable to defer or omit supervisor functionality from the initial release.

**Physical equipment per mat — addition:** In addition to the previously listed PC, router, two streaming cameras, power strip/extension cable reel and wireless mouse, the expected equipment includes **two camera tripods**. The two cameras are to be positioned in **opposite corners of the competition area**, providing two different viewing angles of the athletes' executed techniques. The Rev.9 requirements and test plan should account for two stable camera positions and two simultaneous views per mat. Exact mounting height, lens/framing, camera models and placement geometry remain matters for practical setup/testing, not assumptions to hard-code into the product.

This clarification supersedes any implication that supervisor functionality is a required first-release feature. It does not change the two-camera-per-mat baseline or authorize implementation before approval of the final numbered Rev.9 specification.


## Rev.9 final-scope clarification — Draft 0.3 (2026-11-08)

This section consolidates and supersedes earlier wording where it conflicts with later owner clarifications.

### Replay interval and frame stepping
- Instant Replay choices are **5, 10, 15, 20 and 30 seconds**, with **15 seconds default**.
- The selected interval ends at the instant Replay is pressed and looks backward by the selected duration. It is the user-visible logical interval; internal request/container spans may differ only if presentation is correctly bounded to the requested interval.
- Exact frame-by-frame is required: one actual decoded frame forward/backward per action. Feasibility must be demonstrated; do not silently substitute approximate time seeks.

### Bookmark semantics — correction and supersession
- A bookmark is a marker/pointer into the continuous archive, not a clip.
- It can be created from Instant Replay and points to the media/event timestamp currently viewed, not button-click wall-clock time.
- No fixed pre-roll or post-roll is required. The previously discussed 30-second pre-roll and 15-second post-roll are withdrawn.
- Compact bookmark control; creation must not auto-open the drawer. Live-time bookmarking has not been withdrawn and should be retained if practical, mapping to the media time represented by the live-delay view.

### Recording and deletion
- Continuous recording of both camera feeds to the user-selected tournament storage is required.
- No automatic deletion under any circumstances. Every deletion requires explicit user approval of the exact scope.
- Low-space/write-stall/destination-removal warnings and honest recording health are required. No silent destination switch or destructive cleanup.

### Per-mat setup and camera geometry
Expected equipment per mat:
1. One Windows or Linux PC.
2. One local router.
3. Two mobile phones or other streaming cameras.
4. Two camera tripods.
5. Power strip and/or extension cable reel with outlets.
6. One wireless mouse.

The two cameras are placed in opposite corners of the competition area to capture techniques from two different angles. Two simultaneous streams per mat are core scope. Exact camera placement, lens/framing and device compatibility must be practically validated.

### Supervisor and multi-mat scope
Supervisor switching between mats is **nice-to-have only**. It must not complicate the project, delay delivery or degrade the primary per-mat referee workflow. It may be omitted from the initial release. Independent per-mat operation is the baseline; multi-mat/supervisor functionality is not a core release dependency.

### Live delay and local/free operation
- **HISTORICAL / SUPERSEDED:** Live Delay choices are 1/2/3/4/5 seconds, default 2 seconds, and the 2026-12-22 owner clarified that these represent total camera-capture-to-visible-PC delay, not an additional buffer. The delay remains independent of Instant Replay look-back.
- Windows and Linux easy installation are confirmed priorities; ChromeOS remains conditional/exploratory.
- Core operation must work locally without ongoing internet, account, cloud, subscription or paid component dependency after installation.
- Accept free PRISM mobile/camera streams using free supported features and OBS interoperability on Windows/Linux. PRISM is not a required desktop host dependency and must not be claimed as Linux desktop support.
- Use documented interoperable protocols; exact protocol/device matrix remains an implementation/test decision.

### Performance and sync
- Functional priority is immediate replay access, independent live/recording and straightforward return-to-live.
- Numeric performance thresholds are set only after tests on a defined reference setup.
- Automatic two-camera alignment is desired; report measured offset and uncertainty honestly. No unvalidated numeric sync guarantee.

These clarifications are owner-confirmed. They do not select the implementation stack, media server, protocol, database, installer or network security defaults. Draft 0.3 is a review candidate, not an implementation approval.

## Rev.9 owner decisions — final replay, delay and storage clarifications (2026-11-08)

This section supersedes earlier OPEN wording where it conflicts with the decisions below.

### Replay at the live edge
- **CONFIRMED:** Replay must open immediately; it must not wait for an in-progress recording segment to be finalized.
- **CONFIRMED:** If the entire selected look-back interval is not yet available at the instant Replay is pressed, show the actually available interval/footage and make the limitation clear. Do not pretend the full interval is present.
- **OPEN implementation detail:** The media mechanism used to expose in-progress/rolling-buffer footage remains unselected. The visible behavior above is binding.

### Bookmarks across two cameras
- **CONFIRMED:** One bookmark represents one shared event/reference moment.
- **CONFIRMED:** Store the shared event/reference timestamp and the corresponding mapped media position for each camera.
- **CONFIRMED:** When opening a bookmark, show both camera views where each camera's recording covers the event. The two views do not have to be perfectly identical in time; mapping offset/uncertainty must remain honest.

### Frame-by-frame review
- **CONFIRMED:** The operator must be able to select Camera 1 or Camera 2 and inspect that camera's recording frame by frame.
- **CONFIRMED:** Each forward/backward action advances exactly one actual decoded frame in the selected camera.
- **CONFIRMED:** The two cameras do not have to display the same frame or be frame-identical in time and position during this inspection. The priority is independent, exact frame-by-frame examination of either recording.
- **OPEN implementation detail:** The playback implementation and supported browser/media matrix must prove this behavior; do not silently substitute approximate time seeking.

### Slow motion
- **CONFIRMED:** Instant Replay must support slow-motion playback as well as normal playback, pause, seek and exact frame stepping.
- **CONFIRMED:** Slow motion must not affect live viewing, live delay, ingest or continuous recording.
- **OPEN (limited):** Exact selectable slow-motion speed values remain for practical testing. **SUPERSEDED:** Audio behavior is not an open quality requirement; slow-motion audio is explicitly non-priority and may be muted, degraded, interrupted or disabled.

### Live delay
- **CONFIRMED:** Live Delay choices are **1, 2, 3, 4 and 5 seconds**, with **2 seconds as the default**.
- **CONFIRMED:** Live Delay is independent of Instant Replay look-back. Replay's selected interval ends at the instant Replay is pressed, irrespective of the Live Delay setting.
- **DERIVED:** Where two delayed camera views are shown together, align them using the measured per-camera timing model and communicate offset/uncertainty honestly. Do not claim unsupported synchronization accuracy.

### Storage full / write failure
- **CONFIRMED:** Warn about low storage and stop recording in a controlled manner before the destination is completely exhausted, using a safety margin established by practical testing.
- **CONFIRMED:** Preserve existing recordings. Never automatically delete any recording, including the oldest recording.
- **SUPERSEDED for first-release UI:** No in-app deletion function is included in first release. The user may delete files manually outside the app. No automatic deletion or application-initiated deletion is permitted.
- **DERIVED:** A controlled stop must leave completed recordings accessible and must mark/classify any incomplete tail segment honestly. No fixed reserve size is approved; establish it by testing on the supported storage/reference setup.

These are product decisions and requirements only. They do not select a media server, protocol, database, codec/container, browser pipeline or other implementation technology. No code or environment changes are authorized by these decisions.


## Rev.9 owner decisions — 2026-12-22 Goal 1 clarifications

These explicit owner decisions supplement and, where stated, supersede earlier wording. Historical entries above are retained as history; this section is authoritative for the items below.

1. **First-release tournament/session model:** One active tournament at a time per PC/mat. The user selects the storage location when starting the tournament; both cameras record continuously; completed tournament recordings remain in the archive; another tournament may be started afterward. No simultaneous management of multiple tournaments or mats on one PC in the first release. Multi-mat supervisor remains optional and excluded from first-release core scope.
2. **Network access/security default:** Local-network-only access. No direct internet exposure, no cloud access and no automatic port opening. Password protection is optional and disabled by default for straightforward local use. The application must clearly warn that devices on the same local network can access it while password protection is disabled. Detailed listener/service boundaries and authentication implementation remain technical work, but may not weaken these approved boundaries.
3. **Live-time bookmark:** Mandatory in the first release. A bookmark created from the live-delay view must point to the media/event timestamp represented by the displayed view, not button-press wall-clock time, and map to the corresponding media positions for both cameras. It remains a marker/pointer into continuous recordings, not a generated clip; no fixed pre-roll/post-roll is introduced. Technical blockers must be documented and returned to the owner, not used to silently remove or defer the feature.
4. **Slow motion:** Mandatory in first-release Instant Replay. Exact selectable speeds may be determined through practical testing. Slow-motion audio is explicitly non-priority; it may be muted, degraded, interrupted or disabled. No slow-motion audio-quality or continuity requirement applies. This does not weaken the separate exact one-decoded-frame forward/backward requirement.

These are product decisions, not proof of implementation feasibility, test completion or architecture approval. They do not reopen or replace OD-1–OD-4.


## Rev.9 owner decisions — 2026-12-22 consolidated Goal 1 clarifications

This section records the complete owner-approved product/security boundary for the four clarifications resolved during Goal 1. It is authoritative over any conflicting historical wording above.

1. **Tournament model:** One active tournament at a time per PC/mat. Storage is selected at tournament start; both cameras record continuously; completed recordings remain in the archive; another tournament may start afterward. No simultaneous management of multiple tournaments/mats on one PC in first release.
2. **Local network and password:** Access is limited to the local network. No direct internet exposure and no cloud access. Password protection is optional and disabled by default. When disabled, the app must clearly warn that devices on the same LAN can access it.
3. **Router versus host firewall:** No automatic router/NAT port mapping (including UPnP/NAT-PMP). A narrowly scoped inbound Windows/Linux host-firewall allow rule is permitted only after clear explanation of purpose, app/service, protocol/port(s), network scope and security implications, followed by active user approval. No silent, blanket or pre-approved rule; no Public-network/internet scope absent separate explicit approval. Least privilege, elevation, cancellation and removal lifecycle are Goal 3 design/test items.
4. **LAN client permissions:** Other LAN clients may view live video and Instant Replay only. They may not start/stop tournaments, change configuration or administer recordings. Operator/admin actions are restricted to the local operator PC. Detailed enforcement and behavior with password disabled must be verified in Goal 3.
5. **Live Delay meaning:** Values 1–5 seconds (default 2) mean total elapsed delay from camera capture to visible presentation on the PC, including camera, encoder, network, ingest/playback pipeline and browser. It is not an additional buffer. Numeric tolerance and measurement acceptance remain practical Goal 2 work; claims must reflect measured delay and uncertainty.
6. **Live-time bookmark:** Mandatory in first release; points to the media/event time represented by the displayed Live Delay view, not button-press wall-clock time, and maps to corresponding media positions for both cameras. It is a marker into continuous recordings, not a clip; no fixed pre/post-roll.
7. **Slow motion:** Mandatory in first-release Instant Replay. Exact speed choices are established through practical testing. Audio is non-priority and may be muted, degraded, interrupted or disabled.
8. **Deletion:** No in-app recording deletion function/UI in first release. The user may manually delete files outside the application. JudoReplayKit must never automatically delete, retention-clean, overwrite or delete recordings during low-space handling, update, uninstall, recovery or archive maintenance. Storage exhaustion must result in warning and controlled stop with recordings preserved.
9. **OD-1–OD-4 are binding and resolved:** OD-1 source tree C:\\JudoReplayKit_Rev9_Dev\\app, isolated from PoC1; OD-2 Go backend with SQLite WAL via pure-Go modernc.org/sqlite; OD-3 a verified patched MediaMTX release is required and v1.21.3 is rejected as Rev.9 baseline; OD-4 initial validation matrix is Windows 10/11 x64 and Ubuntu 22.04/24.04 x64 with Chrome/Chromium. Exact versions and technical verification remain outstanding where applicable; these decisions are not architecture implementation approval or evidence of tests passed.

These are owner-approved product/technology-direction decisions, not evidence that implementation is complete or that Goals 2/3 have passed. Goal 1 remains subject to final consolidated owner approval.


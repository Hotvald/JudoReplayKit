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

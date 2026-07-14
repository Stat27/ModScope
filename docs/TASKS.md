# ModScope Task Plan

This is the initial implementation backlog. Tasks are ordered within each milestone and use stable IDs so commits and future issues can reference them.

## Status Legend

- `[ ]` Not started
- `[~]` In progress
- `[x]` Complete
- `[!]` Blocked; add the reason directly below the task

## Definition of Done

A task is complete when:

- The behavior is implemented within the stated scope.
- Relevant automated tests pass.
- Errors, empty states, and cancellation are handled.
- User-facing behavior is documented where necessary.
- Formatting, linting, and type checks pass.
- No credentials, machine-specific paths, or generated noise are committed.

## Milestone 0A: Repository Foundation

- [ ] **FND-001: Select a project license.** Record the decision and add `LICENSE` before accepting external contributions.
- [ ] **FND-002: Initialize the Rust workspace.** Create separate crates for core domain logic, protocol/acquisition, persistence, and CLI where the spike confirms those boundaries.
- [ ] **FND-003: Scaffold the Tauri 2 desktop application.** Add the React and TypeScript frontend without implementing product screens.
- [ ] **FND-004: Establish development commands.** Provide single commands for setup, desktop development, tests, linting, formatting, and production builds.
- [ ] **FND-005: Configure quality checks.** Enable Rust formatting and linting, TypeScript checking, frontend linting, and unit tests.
- [ ] **FND-006: Add continuous integration.** Run checks and Linux builds on each proposed change.
- [ ] **FND-007: Define contribution conventions.** Document supported toolchain versions, commit expectations, task IDs, and review requirements.
- [ ] **FND-008: Create architecture decision records.** Add a lightweight ADR template and record consequential technical selections.

**Milestone complete when:** a clean checkout can run documented checks and build the empty Linux desktop shell and CLI.

## Milestone 0B: Technical Spikes

- [ ] **SPIKE-001: Evaluate Rust Modbus libraries.** Verify maintained TCP/RTU support, cancellation, raw frame access, error fidelity, and license compatibility.
- [ ] **SPIKE-002: Prove a headless TCP read.** Read known registers from a simulator and capture timing, raw request, raw response, and decoded result.
- [ ] **SPIKE-003: Prove a headless RTU read.** Test real or paired virtual serial endpoints, including CRC failure and timeout behavior.
- [ ] **SPIKE-004: Test Linux serial discovery.** Enumerate ports, `/dev/serial/by-id` aliases, permission failures, removal, and reconnection.
- [ ] **SPIKE-005: Benchmark candidate data grids.** Render and update realistic register counts without layout instability or input lag.
- [ ] **SPIKE-006: Benchmark candidate chart libraries.** Sustain live updates, pause/zoom interaction, and bounded memory usage.
- [ ] **SPIKE-007: Validate AppImage packaging.** Build and launch on at least two supported Linux environments.
- [ ] **SPIKE-008: Build a hardware test matrix.** List available adapters, simulators, devices, baud rates, function codes, and failure scenarios.

**Dependencies:** `FND-002`, `FND-003`, and `FND-004` unblock most spikes.

**Milestone complete when:** each spike has a short decision record, measurements, limitations, and a clear accept/reject result.

## Milestone 0C: Domain and Data Contracts

- [ ] **CORE-001: Define address types.** Separate protocol offsets from user-facing reference notation and test conversion boundaries.
- [ ] **CORE-002: Define connection state.** Model disconnected, connecting, connected-idle, polling, degraded, reconnecting, and faulted transitions.
- [ ] **CORE-003: Define sample quality.** Include good, stale, timeout, protocol exception, transport error, and decoding error.
- [ ] **CORE-004: Define register values.** Represent raw words/bits separately from decoded and scaled values.
- [ ] **CORE-005: Define project schema v1.** Cover connections, devices, groups, definitions, settings, and layout references.
- [ ] **CORE-006: Define device-profile schema v1.** Cover types, widths, byte order, units, scaling, limits, access, and descriptions.
- [ ] **CORE-007: Define session schema v1.** Cover samples, requests, responses, events, timing, and audit entries.
- [ ] **CORE-008: Add schema fixtures and migrations.** Commit representative versioned examples and migration tests.
- [ ] **CORE-009: Define frontend command/event contracts.** Generate or validate TypeScript representations from the Rust domain boundary.

**Milestone complete when:** mocked acquisition events can flow from Rust to a frontend table using the same types intended for real data.

## Milestone 1A: Connection and Acquisition Engine

- [ ] **ENG-001: Implement transport abstraction.** Provide TCP and RTU implementations with cancellation and raw-frame observation.
- [ ] **ENG-002: Implement connection state machine.** Ensure every transition produces a structured reason and timestamp.
- [ ] **ENG-003: Implement TCP configuration.** Support host, port, unit ID, timeout, and bounded reconnect policy.
- [ ] **ENG-004: Implement RTU configuration.** Support port, baud, data bits, parity, stop bits, unit ID, timeout, and inter-frame timing.
- [ ] **ENG-005: Implement read operations.** Support functions 01, 02, 03, and 04 with strict response validation.
- [ ] **ENG-006: Implement poll scheduler.** Add cancellable schedules, per-connection serialization, and bounded rates.
- [ ] **ENG-007: Add conservative read batching.** Merge adjacent ranges only within configured device and boundary rules.
- [ ] **ENG-008: Publish timestamped samples.** Include source, quality, latency, and request evidence identifiers.
- [ ] **ENG-009: Add structured diagnostics.** Classify permissions, network failures, timeouts, CRC errors, malformed responses, and Modbus exceptions.
- [ ] **ENG-010: Add acquisition integration tests.** Cover slow, disconnected, malformed, and intermittently failing devices.

**Milestone complete when:** the CLI can configure multiple groups, poll them, report quality, and exit cleanly under faults.

## Milestone 1B: Desktop Workbench

- [ ] **UI-001: Build the application shell.** Add sidebar, toolbar, tabbed workspace, inspector, and status bar with resizable persistent panes.
- [ ] **UI-002: Build project empty state.** Offer direct TCP connection, RTU connection, and open-project actions.
- [ ] **UI-003: Build connection editor.** Validate configuration and show transport-specific fields and errors.
- [ ] **UI-004: Build connection navigation.** Show global and per-connection lifecycle and polling state.
- [ ] **UI-005: Build register-group editor.** Configure function, start address, length, poll interval, and display notation.
- [ ] **UI-006: Build virtualized register table.** Use stable columns, keyboard navigation, selection, filtering, and pinning.
- [ ] **UI-007: Add value representations.** Support decimal, hex, binary, ASCII, signed, unsigned, float, and double.
- [ ] **UI-008: Add byte/word-order controls.** Preview transformations without issuing new device reads.
- [ ] **UI-009: Display quality correctly.** Distinguish live, stale, timeout, exception, transport, and decoding states without hiding last-known values.
- [ ] **UI-010: Build register inspector.** Show definition, raw words, decoded value, timing, quality, and linked request evidence.
- [ ] **UI-011: Add light and dark themes.** Verify contrast, dense table readability, and non-color state indicators.
- [ ] **UI-012: Add keyboard and accessibility support.** Define focus order, menus, tooltips, labels, and reduced-motion behavior.

**Dependencies:** `CORE-001` through `CORE-009`, plus `ENG-002`, `ENG-006`, and `ENG-008`.

**Milestone complete when:** a user can create a connection and register group, start polling, interpret values, inspect failures, and navigate without a mouse.

## Milestone 1C: Persistence, Writes, and Evidence

- [ ] **DATA-001: Implement atomic project save/open.** Preserve a recoverable previous version on interrupted writes.
- [ ] **DATA-002: Persist workspace state.** Restore tabs, panes, columns, register groups, and selected connection.
- [ ] **DATA-003: Implement project recovery.** Detect invalid or interrupted saves and offer a non-destructive recovery path.
- [ ] **WRITE-001: Implement write operations.** Support functions 05, 06, 15, and 16 without automatic retries.
- [ ] **WRITE-002: Add project read-only mode.** Make state globally visible and enforce it in the backend.
- [ ] **WRITE-003: Add guarded write confirmation.** Show device, unit, address, type, current value, proposed value, and encoded bytes.
- [ ] **WRITE-004: Add write audit events.** Record initiation, encoded request, response, result, time, and source action.
- [ ] **TRACE-001: Capture request/response evidence.** Use bounded storage and allow capture to be disabled.
- [ ] **TRACE-002: Build traffic inspector.** Filter and display timestamps, transaction/unit, function, address, latency, decoded fields, and raw bytes.
- [ ] **TRACE-003: Link samples to traffic.** Navigate from a table value or error to its producing request.
- [ ] **DATA-004: Add CSV register-map exchange.** Provide mapped import preview, validation, and deterministic export.
- [ ] **DATA-005: Add CSV sample export.** Include timestamps, quality, raw data, decoded values, and definition metadata.

**Milestone complete when:** projects survive restart, every write is guarded and auditable, and users can inspect the exact traffic behind a displayed value.

## Milestone 1D: Trends, Packaging, and MVP Release

- [ ] **TREND-001: Implement bounded live data buffers.** Prevent long sessions from growing frontend memory without limit.
- [ ] **TREND-002: Build live trend view.** Add selected series, pause, zoom, cursor readout, quality gaps, and units.
- [ ] **REL-001: Create production AppImage workflow.** Produce versioned artifacts with build metadata.
- [ ] **REL-002: Add application diagnostics.** Expose version, platform, configuration locations, and sanitized runtime logs.
- [ ] **REL-003: Run accessibility and responsive-layout checks.** Test common desktop sizes and high-DPI scaling.
- [ ] **REL-004: Execute hardware test matrix.** Record results across TCP, RTU, adapter, timing, disconnect, and error scenarios.
- [ ] **REL-005: Perform write-safety review.** Verify read-only enforcement, confirmation correctness, audit integrity, and absence of implicit retries.
- [ ] **REL-006: Write MVP user documentation.** Cover installation, permissions, first connection, addressing, decoding, writes, capture, and recovery.
- [ ] **REL-007: Publish MVP release candidate.** Include known limitations and a structured feedback path.

**MVP complete when:** every Phase 1 exit criterion in [ROADMAP.md](ROADMAP.md) passes and no critical protocol, data-integrity, recovery, or write-safety issue remains open.

## Post-MVP Backlog

These tasks should not displace unfinished MVP reliability work.

- [ ] **DIAG-001: Implement indexed session recording and offline replay.**
- [ ] **DIAG-002: Build Register Interpretation Lab.**
- [ ] **DIAG-003: Build bounded TCP unit-ID and RTU address discovery.**
- [ ] **DIAG-004: Add snapshot and baseline comparison.**
- [ ] **DIAG-005: Export and import sanitized diagnostic bundles.**
- [ ] **MAP-001: Add reusable device-profile editor.**
- [ ] **MAP-002: Add spreadsheet register-map importer with column mapping.**
- [ ] **SIM-001: Implement deterministic TCP server simulation.**
- [ ] **SIM-002: Implement RTU server simulation.**
- [ ] **SIM-003: Add generated values and fault injection.**
- [ ] **TEST-001: Define visual test-sequence schema and editor.**
- [ ] **TEST-002: Execute sequences in the desktop app and headless CLI.**
- [ ] **TEST-003: Generate human-readable and machine-readable reports.**
- [ ] **ADV-001: Add custom request builder and advanced function codes.**
- [ ] **ADV-002: Add multi-device comparison matrix.**
- [ ] **ADV-003: Add derived local values.**
- [ ] **SEC-001: Prototype Modbus/TCP Security and certificate inspection.**

## Immediate Work Queue

Start with these tasks in order:

1. `FND-001` - select the license because it constrains dependency and contribution choices.
2. `SPIKE-001` - evaluate Modbus libraries before shaping crates around an unsuitable API.
3. `FND-002` and `FND-003` - scaffold the workspace and desktop shell.
4. `FND-004` through `FND-008` - make the repository repeatable and enforce checks.
5. `SPIKE-002` and `SPIKE-003` - prove TCP and RTU behavior headlessly.
6. `CORE-001` through `CORE-009` - freeze the first domain and persistence contracts.
7. Remaining Phase 0 spikes - validate UI performance, Linux devices, packaging, and hardware coverage.

Do not begin the complete UI workbench until the connection, quality, address, and frontend event contracts have passed Phase 0 validation.

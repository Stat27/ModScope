# ModScope Roadmap

This roadmap is ordered by technical dependency and product risk. It intentionally uses exit criteria instead of target dates; delivery estimates should be added after Phase 0 establishes library fitness, hardware behavior, and packaging effort.

## Release Strategy

- Build a dependable client before adding simulation or automation.
- Validate protocol behavior headlessly before connecting it to the UI.
- Introduce persistent formats early and version them from day one.
- Release Linux development builds frequently once packaging is reproducible.
- Require tests and observed hardware behavior for each supported transport.
- Move a feature forward only when the current phase exit criteria are satisfied.

## Phase 0: Foundations and Risk Reduction

**Outcome:** The proposed stack is validated, core boundaries are defined, and the largest Linux and protocol risks have working proofs.

### Deliverables

- Repository structure, formatting, linting, and continuous integration.
- Rust workspace, Tauri shell, React frontend, and headless CLI skeleton.
- Architecture decision records for the Modbus library, UI grid, charting library, project format, and session storage.
- Headless Modbus TCP read against a known simulator or device.
- Headless Modbus RTU read against real or virtual serial endpoints.
- Linux serial enumeration with stable device identifiers when available.
- Connection-state and sample-quality models.
- Versioned schemas for projects, device profiles, and sessions.
- Initial test-device matrix and capture fixtures.

### Exit Criteria

- TCP and RTU reads complete reliably without involving the UI.
- Disconnect, timeout, malformed response, and permission errors are classified.
- The application shell builds on a supported Linux distribution.
- The UI renders a large mocked register table without visible input lag.
- Architectural choices and rejected alternatives are recorded.
- Phase 1 tasks are re-estimated using evidence from the spikes.

## Phase 1: Reliable Workbench MVP

**Outcome:** Users can create a project, communicate with real devices, inspect values and traffic, perform guarded writes, and reopen their work.

### Deliverables

- Project creation, opening, atomic saving, and recovery.
- TCP and RTU connection editor with clear lifecycle state.
- Read functions 01, 02, 03, and 04.
- Write functions 05, 06, 15, and 16.
- Poll scheduler with batching limits, timeouts, quality, and timing metrics.
- Devices, unit IDs, register groups, aliases, units, scaling, and offsets.
- Virtualized register table with decimal, hex, binary, ASCII, signed, unsigned, float, and double formats.
- Configurable byte and word order.
- Project read-only mode and guarded write confirmation.
- Request/response traffic inspector with raw and decoded views.
- Live trend view for selected values.
- CSV register-map import/export and recording export.
- Light and dark themes with keyboard navigation.
- Reproducible AppImage development build.

### Exit Criteria

- A new user can complete a first TCP or RTU read in under two minutes.
- The UI remains responsive through disconnects and sustained polling.
- Every sample carries a timestamp and explicit quality state.
- Failed rows retain their last-known value while visibly showing failure.
- Writes show target, address, encoded bytes, and audit information.
- Saved projects restore connections, register definitions, and layout.
- Automated tests cover decoding, addressing, state transitions, persistence migrations, and write guards.
- A release candidate completes the hardware test matrix without critical failures.

## Phase 2: Diagnostic Studio

**Outcome:** Field problems can be captured, analyzed, compared, and handed to another engineer as reproducible evidence.

### Deliverables

- Indexed session recording with configurable retention.
- Offline session replay and traffic filtering.
- Snapshot and time-range comparison.
- Latency, polling jitter, timeout, retry, and exception analytics.
- Register Interpretation Lab for simultaneous decoding previews.
- Address calculator for zero-based and reference-style notation.
- Connection discovery wizard with explicit scan limits.
- Device fingerprint and known-good baseline comparison.
- Portable, sanitized diagnostic bundles.
- Register-map editor with validation and reusable device profiles.
- Structured CSV and spreadsheet map importer.

### Exit Criteria

- A recorded session can be reopened without access to the original device.
- Another installation can open an exported diagnostic bundle and see the same evidence.
- Scan operations are bounded, cancellable, and warn about live-system impact.
- Baseline comparison distinguishes configuration, value, identity, and timing changes.
- Import previews detect address overlaps and incompatible register widths.
- Long recordings have defined storage limits and do not degrade the live UI.

## Phase 3: Simulation and Test Automation

**Outcome:** Developers and QA engineers can reproduce device behavior and run repeatable acceptance tests locally or in CI.

### Deliverables

- Modbus TCP and RTU server simulation.
- Multiple simulated unit IDs and reusable simulated device profiles.
- Generated values such as counters, ramps, waves, and controlled noise.
- Fault injection for delay, timeout, disconnect, malformed data, and protocol exceptions.
- Recorded-session replay as a simulated device.
- Visual sequences with read, write, wait, assert, loop, and note steps.
- Dry-run, read-only, and explicit write-enabled execution modes.
- Pass/fail reports linked to protocol evidence.
- Headless CLI for connection checks and saved sequence execution.

### Exit Criteria

- Simulator behavior is deterministic when given the same seed and profile.
- Fault scenarios are covered by automated client tests.
- A saved test produces equivalent results in the desktop application and CLI.
- CI execution returns stable exit codes and machine-readable results.
- Writes cannot run headlessly without an explicit authorization mechanism.

## Phase 4: Advanced Engineering and Extensibility

**Outcome:** Advanced use cases can be added without weakening the stable core or forcing all users into a complex interface.

### Candidate Deliverables

- Custom request builder and less common Modbus function codes.
- Multi-device register comparison matrix.
- Derived local values and bit-field definitions.
- Packet capture import/export where technically practical.
- Versioned plugin API for decoders, importers, exporters, and test steps.
- Modbus/TCP Security with certificate inspection.
- Additional desktop platforms.
- Optional team sharing based on portable project artifacts.

### Entry Requirements

- The project, profile, session, and automation schemas are stable.
- Plugin boundaries have at least two proven internal implementations.
- Security features have a test environment and certificate lifecycle design.
- New protocols or hosted services have demonstrated user demand and a separate product proposal.

## Explicit Non-Goals

These are not planned without a future product decision:

- Full SCADA runtime or HMI designer.
- PLC programming.
- Process historian intended for permanent plant operation.
- Automatic writes based on inferred device state.
- Internet-wide device discovery.
- Cloud account requirement for core features.

## Roadmap Governance

- Tasks are tracked in [TASKS.md](TASKS.md) until an issue tracker is adopted.
- New work must identify its phase, user outcome, dependencies, and completion criteria.
- Phase 0 and Phase 1 defects that affect protocol correctness, data quality, write safety, or project recovery take priority over later features.
- A roadmap item is complete only when its tests, documentation, error states, and packaging impact are handled.
- Scope changes that cross the explicit non-goals require an update to the product vision.

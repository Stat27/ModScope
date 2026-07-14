# Modscan Upgrade: Product Vision

**Working title:** ModScope  
**Product type:** Linux-first desktop application for Modbus commissioning, diagnostics, and automation  
**Status:** Initial product brief

## 1. Vision

Build the Modbus tool that controls and automation engineers reach for first on Linux.

The application should retain the fast register read/write workflow people expect from ModScan, but go further: help users discover devices, understand unknown register maps, diagnose communication failures, record evidence, compare behavior over time, and repeat common tests safely.

This is not a SCADA replacement. It is a focused engineering workbench.

## 2. Problem

Existing Modbus desktop tools often have one or more of these problems:

- Weak or inconsistent Linux support.
- Dense, dated interfaces with unclear connection state and errors.
- Register values without enough context, history, or decoding tools.
- Repetitive setup when working with many devices or register ranges.
- Poor support for saving, sharing, and replaying diagnostic sessions.
- Dangerous write controls that make accidental changes too easy.
- Logs that are either too shallow for debugging or too technical for routine work.

Engineers need to answer more than "does register 40001 return a value?" They need to know what changed, whether timing is stable, whether byte order is wrong, what request failed, and how to reproduce the result.

## 3. Target Users

### Primary

- Controls and automation engineers commissioning equipment.
- Embedded developers implementing or testing Modbus devices.
- Field technicians diagnosing serial and network installations.
- QA engineers running repeatable protocol tests.

### Secondary

- Educators and students learning industrial protocols.
- System integrators validating a register map before SCADA integration.
- Support teams collecting portable diagnostic sessions from customers.

## 4. Product Principles

1. **Fast first read.** A user should connect and read a register range with minimal setup.
2. **Show what happened.** Human-readable errors and raw protocol evidence should be available together.
3. **Safe by default.** Reads are easy; writes are deliberate, visible, and auditable.
4. **Preserve context.** Connections, register definitions, notes, captures, and layouts belong to a saved project.
5. **Progressive depth.** Common actions stay simple while decoding, traffic inspection, and automation remain close at hand.
6. **Linux is a first-class platform.** Serial devices, permissions, packaging, and desktop conventions must be tested rather than treated as ports of a Windows design.
7. **Local first.** Core operation must not require an account or internet connection.

## 5. Product Scope

### Core Workbench

- Modbus TCP client.
- Modbus RTU client over serial.
- Read coils, discrete inputs, input registers, and holding registers.
- Write single and multiple coils/registers.
- Multiple saved connections and unit IDs in one project.
- Configurable polling with clear stopped, polling, delayed, and faulted states.
- Register table with decimal, hexadecimal, binary, ASCII, signed, unsigned, float, and double views.
- Configurable byte and word order.
- Inline value editing with confirmation and validation.
- Search, filter, pinning, grouping, aliases, engineering units, scale, and offset.

### Diagnostics

- Request/response traffic inspector with timestamps and decoded frames.
- CRC validation for RTU and transaction tracking for TCP.
- Response-time statistics, timeout counts, exception counts, and polling jitter.
- Plain-language explanations for Modbus exception responses and connection errors.
- Serial-port discovery with useful device metadata when the operating system exposes it.
- Connection health timeline showing disconnects, retries, and slow responses.
- Exportable diagnostic bundle containing project metadata, logs, and captures with secrets removed.

### Data and Visualization

- Live trend chart for selected registers.
- Data recording to CSV and a compact local session format.
- Pause, inspect, zoom, and cursor readout without stopping acquisition.
- Compare two time ranges or two recorded sessions.
- Threshold markers and simple value-change annotations.
- Snapshot a register range and diff it against a later snapshot.

### Register Map Workspace

- Import and export register definitions in CSV and JSON.
- Reusable device profiles containing names, types, units, scaling, limits, and descriptions.
- A map editor that validates overlapping addresses and incompatible data widths.
- Optional profile templates for common public devices, kept separate from the core application.
- Generate a clean register report for handoff or test evidence.

### Automation and Testing

- A sequence runner with read, write, wait, assert, loop, and note steps.
- Dry-run and write-protection modes.
- Pass/fail reports with request evidence.
- Command-line execution of saved test sequences for CI and hardware-in-the-loop testing.
- Plugin or scripting API only after the core workflows and data model stabilize.

## 6. Key Differentiators

### Project-Based Workflow

A project stores connections, device profiles, register groups, dashboards, test sequences, and recordings. Opening a project restores the engineering context instead of presenting a blank connection dialog every time.

### Register Intelligence

The application should help interpret data rather than merely display it. A user can select two or four registers and immediately try common byte/word arrangements, numeric types, and scaling. The UI previews each interpretation without changing the source data.

### Explainable Traffic

Every displayed value can link back to the request that produced it. A user can move from a suspicious value to its decoded response frame and raw bytes without searching a separate log file.

### Reproducible Diagnostics

A session can be recorded, annotated, exported, and reopened. This turns an intermittent field report into evidence another engineer can inspect.

### Deliberate Writes

Write operations show the target device, unit ID, address, data type, current value, and proposed encoded bytes. Optional range limits, project-level read-only mode, and a write audit log reduce commissioning mistakes.

## 7. User Experience

### Application Structure

Use a quiet, work-focused desktop layout:

- **Left sidebar:** projects, connections, devices, and register groups.
- **Top toolbar:** connect/disconnect, polling state, current target, add read, and global search.
- **Main workspace:** tabbed register tables, trends, traffic, maps, and test sequences.
- **Right inspector:** details for the current register, request, error, or test step.
- **Bottom status bar:** transport state, unit ID, poll rate, latency, errors, and recording state.

The main screen should open directly into the last project. Do not use a marketing-style welcome page. An empty project can offer three direct actions: create a TCP connection, create an RTU connection, or open a project.

### Visual Direction

- Neutral light and dark themes with high contrast; avoid a blue-only or purple-heavy palette.
- Compact typography and dense tables designed for scanning.
- Color communicates state, not decoration: green for healthy, amber for degraded, red for fault/write risk, and a separate accent for selection.
- Square or lightly rounded controls with a maximum 8 px radius.
- Familiar icons with tooltips for connect, disconnect, record, pause, export, and settings.
- Monospaced numerals in address, value, timing, and raw-byte columns.
- Resizable panes, persistent column widths, keyboard navigation, and command search.
- No nested cards. Tables, editors, timelines, and charts should use the available workspace directly.

### Critical Interaction Details

- Connection state must be visible globally and on each connection.
- Polling must never be confused with being connected but idle.
- Stale values must look stale and show their last update time.
- A failed row must retain its last known value while clearly showing the failure.
- Value format changes must not issue another device request.
- Destructive or broadcast writes require stronger confirmation.
- Keyboard shortcuts should support repeated engineering work, but actions must remain discoverable through menus and tooltips.

## 8. Recommended Technical Direction

### Desktop Stack

**Recommended:** Tauri 2, Rust, React, and TypeScript.

- Rust is well suited to serial I/O, binary protocol handling, concurrency, and a future headless CLI.
- Tauri provides native desktop packaging without shipping a full browser runtime in every build.
- React and TypeScript provide a mature ecosystem for tables, charts, docking layouts, and accessible controls.
- Keep protocol and acquisition logic in Rust. The frontend should receive typed domain events rather than manipulate raw transport state.

Suggested supporting choices:

- Tokio for asynchronous I/O and task management.
- A proven Modbus crate, wrapped behind an internal transport interface.
- Serde for versioned project and profile formats.
- SQLite for recordings, events, audit history, and indexed session data.
- A virtualized data grid for large register sets.
- A canvas-based chart library capable of sustained live updates.

The exact libraries should be validated with small prototypes before committing the application architecture.

### Core Architecture

Separate the application into these boundaries:

1. **Transport:** TCP and serial connection lifecycle, timeouts, reconnect policy, and raw frames.
2. **Protocol:** Modbus requests, responses, validation, exception decoding, and address normalization.
3. **Acquisition:** poll scheduling, batching, rate limits, quality state, and subscriptions.
4. **Domain:** projects, devices, register definitions, encodings, scaling, snapshots, and tests.
5. **Persistence:** project files, SQLite sessions, imports, exports, and schema migrations.
6. **Presentation:** tables, charts, inspectors, editors, notifications, and window state.
7. **CLI:** headless connection checks, reads, capture export, and test sequence execution.

Do not bind UI components directly to a serial port or socket. A central acquisition engine should own connections and publish timestamped samples with quality metadata.

### Data Quality Model

Every sample should include:

- Raw register or coil data.
- Decoded value when a definition exists.
- Source connection and unit ID.
- Monotonic and wall-clock timestamps.
- Quality state: good, stale, timeout, protocol exception, transport error, or decoding error.
- Link to request/response evidence when capture is enabled.

This model prevents charts and tables from silently treating old or failed data as current data.

## 9. Linux Requirements

- Discover `/dev/tty*` devices and show stable identifiers from `/dev/serial/by-id` when available.
- Detect serial permission errors and provide distribution-neutral guidance without attempting privileged changes.
- Handle device removal and reconnection without freezing the UI.
- Support high-DPI scaling, keyboard navigation, and common Linux desktop environments.
- Ship AppImage and Flatpak first; consider `.deb` and RPM after update and dependency strategies are proven.
- Document Flatpak serial-device permissions and test them in release builds.
- Store configuration using standard XDG directories.
- Avoid requiring root access.

Windows and macOS can follow, but platform abstractions should be present from the start so Linux-specific device handling does not leak into the domain model.

## 10. MVP

The first release should prove reliability and daily usefulness.

### Include

- Modbus TCP and RTU connections.
- Functions 01, 02, 03, 04, 05, 06, 15, and 16.
- Saved projects and connections.
- Pollable register groups.
- Virtualized register table with common numeric formats and byte/word order.
- Safe single-value writes and project read-only mode.
- Traffic inspector and structured error messages.
- Live trend for selected values.
- CSV register-map import/export and CSV recording export.
- Light and dark themes.
- AppImage development releases with basic automated packaging.

### Exclude From MVP

- Modbus server/slave simulation.
- Cloud synchronization and user accounts.
- Plugin marketplace.
- Full scripting language.
- Complex dashboards and HMI widgets.
- Protocols other than Modbus.
- Remote gateway management.

These exclusions keep the MVP centered on a dependable client and diagnostic workflow.

## 11. Roadmap

### Phase 0: Technical Spikes

- Validate TCP and RTU libraries against real devices and simulators.
- Test serial reconnect behavior and permission failures on major Linux distributions.
- Benchmark table rendering and chart updates with at least 10,000 displayed points.
- Define versioned project, profile, and session schemas.

### Phase 1: Reliable Workbench

- Deliver the MVP scope.
- Add automated protocol, decoding, persistence, and migration tests.
- Run hardware tests with slow, faulty, and disconnected devices.

### Phase 2: Diagnostic Studio

- Session recording and replay.
- Snapshot comparison.
- Latency and error analytics.
- Portable diagnostic bundles.
- Improved register-map editor and reusable profiles.

### Phase 3: Test Automation

- Visual sequence editor.
- Assertions, loops, reports, and write safeguards.
- Headless CLI for repeatable tests.
- Optional Modbus server simulation for device and UI development.

### Phase 4: Extensibility

- Stable plugin API for decoders, importers, exporters, and test steps.
- Carefully selected additional industrial protocols only when they fit the same diagnostic model.
- Optional team sharing built around portable files before considering hosted services.

## 12. Reliability and Safety

- Cap polling frequency and outstanding requests per connection.
- Coalesce adjacent reads only when it does not change device behavior or cross configured boundaries.
- Make retry policy explicit and record every retry.
- Never retry writes automatically unless a user deliberately enables and understands the policy.
- Keep secrets out of logs and exported bundles.
- Use atomic project saves and recoverable session writes.
- Version all persistent formats and test migrations.
- Fuzz decoders and malformed frame handling.
- Test Modbus address-display modes explicitly because zero-based and reference-style addresses are a common source of errors.

## 13. Success Measures

- A new user can create a connection and complete a first read in under two minutes.
- A saved project can be reopened and resume its layout and definitions without reconfiguration.
- Communication failures explain the layer and likely cause: permissions, serial settings, network, timeout, protocol exception, or decoding.
- The UI remains responsive during disconnects, rapid polling, recording, and large table updates.
- No write can occur without a visible, attributable user or test-sequence action.
- A field issue can be exported as a self-contained diagnostic bundle and inspected on another machine.

## 14. First Implementation Milestones

1. Create a Rust workspace with protocol, acquisition, persistence, and CLI crates plus a Tauri application.
2. Implement a connection state machine and prove TCP reads without a UI.
3. Add RTU support and Linux serial discovery.
4. Define the sample quality model and polling scheduler.
5. Build the application shell and register table around mocked events.
6. Connect the UI to real acquisition through typed Tauri commands and events.
7. Add project persistence, decoding, guarded writes, and the traffic inspector.
8. Add trends, CSV exchange, automated tests, and AppImage packaging.

## 15. Product Positioning

**Short description:** A modern Linux-first Modbus workbench for reading, writing, trending, decoding, and diagnosing devices.

**One-sentence promise:** Go from a register value to the evidence behind it, then save the complete workflow for the next test.

The strongest product is not "ModScan with a modern skin." It is a dependable protocol workbench that makes Modbus behavior understandable and reproducible while remaining fast enough for a simple register read.

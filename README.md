# ModScope

ModScope is a planned Linux-first desktop workbench for Modbus commissioning, diagnostics, and test automation.

It keeps the quick register read/write workflow of traditional Modbus tools while adding project persistence, register decoding, traffic evidence, live trends, guarded writes, device profiles, and reproducible diagnostic sessions.

> The project is currently in the planning and technical-validation stage. No runnable application has been scaffolded yet.

## Goals

- Make Modbus TCP and RTU dependable and pleasant to use on Linux.
- Complete a first register read in less than two minutes.
- Make connection state, stale data, errors, and retries unambiguous.
- Link displayed values to the requests and raw bytes that produced them.
- Save connections, register maps, layouts, and captures as reusable projects.
- Make writes deliberate, attributable, and safe by default.
- Support offline, local-first field work without requiring an account.

ModScope is an engineering workbench, not a SCADA or HMI replacement.

## Planned MVP

- Modbus TCP and RTU clients.
- Read functions 01, 02, 03, and 04.
- Write functions 05, 06, 15, and 16.
- Saved projects, connections, devices, and register groups.
- Poll scheduling with quality, timing, and error state.
- Virtualized register table with common numeric formats.
- Byte and word-order interpretation tools.
- Guarded writes and project-level read-only mode.
- Decoded request/response traffic inspector.
- Live trends and CSV import/export.
- Light and dark desktop themes.
- Linux AppImage development builds.

## Longer-Term Direction

After the core client is reliable, planned additions include:

- Session recording, replay, snapshots, and comparison.
- Smart connection discovery and register interpretation tools.
- Register-map import and reusable device profiles.
- Modbus device simulation and fault injection.
- Visual test sequences and a headless test CLI.
- Portable diagnostic bundles.
- Advanced function codes and Modbus/TCP Security.

See [PRODUCT_VISION.md](PRODUCT_VISION.md) for the complete product and UX brief.

## Proposed Architecture

The current technical direction is:

- **Desktop shell:** Tauri 2.
- **Core and backend:** Rust with Tokio.
- **Frontend:** React and TypeScript.
- **Persistence:** versioned project files and SQLite session storage.
- **Packaging:** AppImage first, then Flatpak; other platforms later.

The application will keep transport, protocol, acquisition, domain, persistence, presentation, and CLI concerns separate. Protocol and connection ownership belongs in Rust; the frontend consumes typed commands and timestamped domain events.

These choices remain provisional until the Phase 0 technical spikes are complete.

## Project Documents

- [Product vision](PRODUCT_VISION.md): users, scope, UX, safety, and architecture.
- [Roadmap](docs/ROADMAP.md): release phases, deliverables, and exit criteria.
- [Task plan](docs/TASKS.md): prioritized implementation backlog and dependencies.

## Development Status

| Area | Status |
| --- | --- |
| Product definition | Drafted |
| Technical spikes | Not started |
| Application scaffold | Not started |
| Modbus TCP | Not started |
| Modbus RTU | Not started |
| Desktop UI | Not started |
| Packaging | Not started |

The immediate work is Phase 0 in the [task plan](docs/TASKS.md): establish repository conventions, validate the proposed libraries, define persistent schemas, and prove reliable TCP and RTU communication before building the full UI.

## Engineering Rules

- Never automatically retry a write unless an explicit future policy enables it.
- Preserve last-known values but mark failed or stale samples clearly.
- Use monotonic time for latency and scheduling, and wall time for user-facing records.
- Treat zero-based and reference-style addresses as separate display concepts.
- Version persistent formats from their first committed implementation.
- Keep exported diagnostics free of credentials and other secrets.
- Do not require root access for normal operation.
- Test against real, slow, malformed, and disconnected devices in addition to simulators.

## Contributing

Development conventions, build commands, and contribution checks will be added when the initial workspace is scaffolded. Until then, proposed changes should reference a task ID from [docs/TASKS.md](docs/TASKS.md) and preserve the MVP boundary described above.

## License

No license has been selected yet. Do not assume the project is open source until a license file is added.

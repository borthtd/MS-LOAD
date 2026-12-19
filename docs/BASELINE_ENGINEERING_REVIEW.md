# Baseline engineering review — DEV-04 through DEV-07

Date: 2026-12-18. Scope: static review of original fork commit 7a78c8921bce6fe5f2ad765939bb524bb53dde98. No application changes, execution, hardware connection or manufacturer firmware validation. Original MIT attribution retained.

## DEV-04 — Inventory
27 tracked files (excluding directories): eight root documentation/license/ignore files; index.html (137170 bytes, 3707 lines including trailing blank); five data/*.ET5410 sample configurations (CC, CR, BATT, CRCV, MPPT); seven datasheet files (two PDFs, SCPI text, four screenshots); four Python diagnostic scripts; two diagnostic logs. Tree: https://github.com/borthtd/MS-LOAD/tree/7a78c8921bce6fe5f2ad765939bb524bb53dde98
Reviewed main application sections, English technical documentation, developer notes, SCPI text, ignore rules and selected diagnostic script sections. Inventory includes but does not imply full review of PDFs, French manuals, samples or logs. No automated tests or dependency manifest in baseline tree.

## DEV-05 — Source map and operation
All line references below are to baseline index.html.
- Lines 7–316: embedded CSS and page shell; theme variables, responsive controls, graphs. Navigation 317–324: Connection, Control, MPPT, Measurements, Qualification, System, Terminal. HTML controls use IDs and data-cmd attributes; inline event handlers connect to JS. No separate CSS/JS runtime files.
- 1182–1298: ET5410 class opens user-selected Web Serial port, 8N1, LF-framed text; reader accumulates lines; send writes, query waits on a single resolver with default 2 s timeout. No external application server required.
- 1303–1336: singleton device and global polling/session/graph state. 1351–1368: channel prefix function returns empty string for all paths.
- 1389–1424: PC/local mode management; SYST:LOCA is a state-changing command, not a read. 1438–1472: idle heartbeat every 30 s, two failures disconnect; heartbeat skipped during active polling.
- 1477–1544: connect opens port, starts heartbeat, refreshes identity, mode, data-cmd fields, delay and switch state, battery counters. Refresh uses queries but pcSessionRun finally may send SYST:LOCA. Not strictly read-only. Disconnect stops software polling and returns local mode; does not establish hardware OFF.
- 1563–1819: mode-dependent controls, ranges, setpoints, switch, live graph, off-delay countdown. 1648–1656 switch setter queries command then queries status; unexpected response can display requested state rather than confirmed state.
- 1831–1975: configuration export/import as key=value .ET5410 text; import populates DOM fields, not a verified atomic device configuration transaction.
- 1980–2129: measurement polling (default 500 ms), MEAS:ALL? current/voltage/power/resistance, abnormal status, bounded graph history.
- 2134–2199: response-prefix stripping, generic SCPI set/read and time helpers.
- 2206–2509: battery CC/CR, cutoff value controls, start/pause/resume/stop, nominal 1 s polling, three averaged measurement queries, device Ah/Wh, OFF detection. Start uses current instrument configuration; no comprehensive verified preflight. Pause/resume toggles hardware load; device counter retention unknown.
- 2511–2899: battery graph, zoom, smoothing, TXT/CSV/SVG/PNG and printable PDF report. TXT/CSV at 2671–2689 contain elapsed seconds and voltage only. Graph data held in memory; no durable continuous historian. PDF report is browser-generated.
- 2905–3008: two-current DC resistance measurement; actively changes CC mode/current and turns load on; finally attempts OFF. Lead/contact resistance can bias result.
- 3013–3119: list sequences, qualification, system status, device file recall/store/delete.
- 3124–3597: MPPT linear and dichotomy search, active current changes, graphs, exports and configuration.
- 3601–3703: terminal, theme persistence, initialization, browser support check. 3683–3689 automatically sends setters on input/select changes when connected.

## DEV-06 — Architecture
Current: browser HTML/CSS UI -> JS global controller/state -> ET5410 serial class -> Web Serial -> USB virtual COM port -> instrument. Responses flow back through a single line resolver to UI and in-memory graphs; explicit export writes user-selected/downloaded files. Python scripts are separate development utilities requiring pyserial, not normal runtime dependencies. Chrome/Edge with Web Serial support and serial permissions required. Local file opening is upstream's intended workflow; verify browser policy and file picker support locally. No need for LabVIEW for this application. No remote dashboard or background service established.
Proposed incremental architecture (not implemented): explicit instrument profile and capabilities; serialized transport with timeout/resync; typed command adapter with explicit channel; independent per-channel state and test session; validation and safety interlocks; persistent local historian and export; UI separated from transport. Retain browser UI initially; evaluate local service only if durable logging/remote read-only monitoring requires it. Do not rewrite wholesale before baseline validation.

## DEV-07 — ET5420A+ compatibility
Upstream README advertises ET5410/5411/5420. Bundled SCPI text explicitly identifies ET5410A+ firmware as discovery platform, not ET5420A+ validation. Its syntax describes optional channel 1/2 suffix and LF framing, numeric R prefix and MEAS:ALL? order I,V,P,R. Candidate channel-2 forms such as CH2:SW? and MEAS2:ALL? are hypotheses until exact model documentation and safe read-only bench validation. Existing manufacturer software demonstrates USB serial at 9600 on target; this does not establish SCPI compatibility. Baseline class default 115200 differs from technical documentation's USB rates 7200/9600/14400; select verified target rate, do not change instrument baud. Model-specific voltage/current/power and combined limits, channel isolation, cutoff modes, counter behavior and firmware response format remain unknown.
Confirmed source defect: getChannelPrefix returns empty even when channel 2 selected; send/query concatenate this empty prefix. All unqualified commands remain unqualified. Explicit manually entered commands are not proof of safe routing. Global graph/session state also cannot independently represent two simultaneous tests. Do not use original UI to control either channel on connected batteries before commissioning.

## Findings and priority
P0 (block energized control):
- F01 channel routing no-op (1351–1368); require explicit validated channel addressing for every channel-scoped operation, including stop.
- F02 shared query resolver (1269–1296) cancels previous pending query; measurement setInterval (1980–1988), other pollers and UI actions can overlap. Late replies can be attributed to wrong request. Serialize complete transactions, distinguish setters and queries, recover after timeout; test with fake serial transport.
- F03 battery start (2352–2392) and resume enable load without full verified configuration; cutoff selector (2236–2269) writes value, not cutoff type. Upstream technical docs say cutoff type must be set on front panel. Require confirmed mode, cutoff, current, limits, channel and operator authorization.
- F04 disconnect/loss (1463–1472,1528–1537) stops polling without confirmed OFF; heartbeat skipped when active. Never imply disconnected means safe. Require physical cutoff, explicit unknown state and verified stop; test loss with safe source.
- F05 automatic setters (3683–3689) and local-return command (1407–1411) mean connection/UI not inherently read-only. Provide allowlisted monitor mode; disable terminal/setters and automatic local-mode writes during first contact.
P1 (before diagnostic use):
- F06 battery CSV/TXT only time/voltage; no persistent raw log, channel, current, power, Ah/Wh, timestamps or stop reason. Add durable per-channel records, quality flags, session IDs and recovery; retain raw samples and distinguish device counters from integrated estimates.
- F07 measurement parsing accepts length >=4 without finite checks (2001–2019,2461–2479); timeouts can leave stale values; OFF detection alone labels completed (2503–2508), not proven cutoff. Validate response type/range and freshness, record reason as unknown unless verified.
- F08 switch status fallback (1648–1656) can show requested state on unexpected response; OFF button changes UI even without verified OFF (1693–1698). Require confirmed state and failure indication.
- F09 DCR/MPPT actively energize load; DCR finally OFF is best effort, not proof. Validate bounds, actual current, lead drop, stop and isolation before enabling these modes.
- F10 ignore rules only __pycache__/ and .claude/. Add targeted local config/log/export exclusions after review; preserve tracked upstream examples and logs. No private lab data in public repo.
P2: modularize gradually; add automated mock tests, compatibility matrix, user manual and release gate. Review import schema and input bounds. Browser tab throttling/closure may interrupt polling; no guarantee of unattended logging.

## Commissioning plan and acceptance gates
1. Inspect exact ET5420A+ manufacturer protocol and ratings; confirm USB settings and isolation separately. Do not connect series battery bank to both channels without verified isolation.
2. Build read-only diagnostic path with explicit allowlist, one outstanding query, raw response trace kept local. Mock tests for fragmented lines, timeout/late response, invalid numeric data, disconnect and channel routing. No unknown-command scans.
3. Ryan Laptop: close vendor app, both inputs physically disconnected, both loads OFF; select correct COM port and 9600 only after confirming settings. Verify identity, status and measurements with read-only queries; no automatic SYST:LOCA or setters. Record model/firmware privately, sanitize public results.
4. Prove channel separation with safe current-limited isolated source and distinct measurements; then supervised low-power control with verified readback and physical disconnect. Verify independent cutoff, loss of comms, no unintended activation and stop. Do not use battery tests until gates pass.
5. Validate battery logging against device counters and independent meter, export completeness, interruption recovery and pause/resume semantics. Deploy validated release only after owner approval.

## Diagnostic utilities
scpi_scan.py, scan_batt_curr.py, scan_cutoff_mode.py and scan_cutoff_type.py use pyserial and 14400 baud in baseline. They explore undocumented commands; scan_cutoff_type.py explicitly includes setter probes. Do not run against connected batteries or use as commissioning utilities. Bundled logs are historical upstream evidence, not target validation.

## Review disposition
DEV-04 inventory complete; DEV-05 static core review complete within stated scope; DEV-06 baseline architecture documented; DEV-07 compatibility assessment complete, actual compatibility NOT established. Remaining: exact model protocol/manual review, full ancillary-file audit, automated tests and physical validation. No source code changed. No release or merge authorized by this review.

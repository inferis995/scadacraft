# Changelog

All notable changes to ScadaCraft. Versions of the MCP server are in brackets.

## Unreleased

### Changed
- Aligned with FUXA master of 2026-12-02 (16 commits): device reconnect back-off and isolation of
  unstable devices, OPC UA partial monitoring and dead-session cleanup, Modbus read-error
  propagation and scale-write checks, BACnet multi-state objects, WebAPI timeouts and array tags,
  recipe numeric types, QuestDB timezone, machine-state timelines in charts, Node-RED 4.1.18.
- CI builds the client (a dependency update that breaks the editor now fails the PR).

### Fixed
- Client build: xgplayer back to 3.0.13 (3.0.27, from a Dependabot update, has type definitions that
  do not compile); Dependabot leaves xgplayer on FUXA's version.

### Changed
- Aligned with FUXA 1.3.6 release (master of 2026-11-20, 71 commits): security fixes (DAQ query
  ranges, MQTT payload size, Node-RED WebSocket admin auth, TLS credentials kept out of settings,
  recipe and scheduler permissions, runSysFunction access), S7 optional pure-JS driver (nodes7) and
  write completion, BACnet / Modbus / MQTT / Redis / EtherNet/IP / GPIO / WebAPI fixes, concurrent
  shape animations, counter-clockwise rotation, widget internal references kept after id renaming,
  every variable bound to a shared tag updated, QuestDB tag names.
- MCP widget placement keeps internal references (gradients, clip paths, `<use>`) like the editor.

### Changed
- Aligned with FUXA master of 2026-11-01 (1.3.6-3007, 90 commits after 1.3.5): S7 reconnection and
  rack/slot checks, alarm acknowledgement authorization, DAQ/SQLite/InfluxDB fixes, session-scoped
  history responses, SNMP driver, generic EtherNet/IP, MELSEC 1E/3E frames, HTML button actions,
  dependency updates; runtime on Node.js 22.
- CI runs the server test suite (FUXA tests and ScadaCraft additions); a weekly workflow opens an
  issue when FUXA has new commits to align.

### Fixed
- The backup API answered 404 to every API request when backups were not initialised.

### Added
- OpenBridge icons (about 2000, `ob:<name>`) for menu items, header buttons, page buttons and map
  markers, in the editor icon pickers (search by name); tools/openbridge/make-icons.mjs.
- Side menu: sub-menus also with the icon and icon + text styles.
- Report charts drawn as SVG when the optional canvas plugins are missing (they were skipped).
- MCP: header items (buttons, labels with tag values, icons; colours by value; click events),
  `scadacraft_list_icons`, map locations and map pages; OpenBridge icon names validated;
  `scadacraft_install_driver "Chart"` installs every package of the type; button icons.
- AVEVA Custom Widgets (`.cwp`): import from the editor (Widgets panel, import button, also for
  `.svg` widgets) or the MCP (`scadacraft_import_widgets`). The page runs unchanged in the widget;
  each `.wjson` property becomes a widget variable (Boolean / number / text) bound to tags in the
  property panel, with its description; ScadaCraft serves the `cwidget` API (read, write, `on`).
- MCP library widgets report labels, descriptions and directions from the widget metadata.
- MCP: interaction on pages. `scadacraft_set_events` (click → page, popup, floating card, close,
  set / add / toggle a tag, script, link) on widgets, charts, buttons and shapes;
  `scadacraft_animate_shape` (colour by value, blink, hide/show, rotate, spin, move);
  native value display and button (`scadacraft_place_value`, `scadacraft_place_button`).
- MCP HTTP transport: bearer token (`SCADACRAFT_MCP_TOKEN`) required on the network, refusal to
  listen on a non-localhost address without it, DNS-rebinding protection on localhost.
- `tools/promo/record-video.mjs`: presentation video recorded from the real screens.
- Widget property panel: readable label, description and direction (read / command / read-write)
  next to every variable; OpenBridge widgets carry the metadata, custom widgets can use trailing
  comments (see docs/HowTo-Widgets.md).
- MCP `scadacraft_draw_shapes`: cards, titles, labels and separators as plain editor shapes, with
  colours that follow the OpenBridge palette; example `mcp/examples/stazione-pompaggio.mjs`
  (pumping-station page, simulated plant, alarms, trend page).
- OpenBridge status indicator: boolean tags with an "on" state (running, active, alarm);
  mode selector with 2 or 3 options.
- OpenBridge palettes: day / dusk / night / bright chosen in the layout (editor and MCP
  `openbridge_theme`), page backgrounds follow the palette through the MCP.
- Noto Sans font for OpenBridge components (they fell back to a serif font).
- Alarm colours from the OpenBridge alert palette; alarm status system tags (active,
  unacknowledged, per level) kept by the server, for the OpenBridge alert widgets.
- MCP server [0.5.0]: import native SVG widgets into the editor library, place imported widgets
  with bindings, trend charts on pages (realtime or history), one-step trend pages with menu entry.
- OpenBridge widget libraries: 49 widgets in five editor groups (automation P&ID, instruments,
  charts, controls, alerts); library titles and order from `group.json`.
- MCP server [0.4.0]: widget libraries, resizable widgets (size in cells), read/write controls.
- Scheduled backups of project, settings and history database, restore on restart; MCP [0.3.0]
  covers layout, menu, logo and colours, settings, users and roles, scripts, notifications,
  languages, charts, reports, API keys, logs and backups.
- MCP server [0.2.0]: devices and tags for every driver, alarms, live and historical data,
  project export and import (merge or replace).
- OpenBridge P&ID: 24 px grid with snapping, anchor model, stretching pipes, library previews.
- CI: MCP build and parity, end-to-end tests against a running ScadaCraft; Docker image on GHCR.

### Changed
- Rebranded from FUXA 1.3.5 to ScadaCraft (logo, UI strings, docs site, packages).

### Fixed
- The OpenBridge alert frame no longer takes clicks meant for the equipment under it.
- Widget uploads go to the folder the widget library is served from (also with `--userDir`).
- Reports no longer fail when the chart renderer is missing.
- OpenBridge clock and live charts stop their timers when the widget leaves the page.

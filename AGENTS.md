# AGENTS.md — tf3-auto-vehicle-color

**Rules only, no decisions:** directives for any work in this repo. Lasting
decisions, rationales, measurements and history belong in `docs/`/`features/`
or the project documentation; open items in `AGENTS.todo.md`; completed work
in Git history. Context (product, install, terms): `README.md`.

## Rule 0 — event-driven, no polling

- `update()` holds only (a) the `state:hasEventSubscriptions()` guard plus
  the `state:subscribeToEvent(...)` calls and (b) the one-time initial
  correction on the first call. Nothing else — no repeated sweeps, timers,
  counters, throttles, polling.
- Initial correction runs once per save: claim a marker in the shared script
  state (`state:get()`/`state:set()`), then recolor every vehicle of every
  line (`sync.syncAllLines`). Own lines first
  (`lineSystem.getLinesForPlayer(api.engine.util.getPlayer())`),
  `lineSystem.getLines()` as fallback.
- After startup, recoloring runs only in `handleEvent` for the GUI hook's
  `recolor` scripting event. Subscribed engine events
  (`TransportVehicleSystem` / `OnArriveAtStop`, with `vehicleEntity` +
  `lineEntity`, and `OnCargoLoaded` / `OnCargoUnloaded`) are logged only
  (capped; no `extractVehicleLine` call in that branch); never sync
  or send commands from them. There is no arrival fallback. Commands are
  sent only during the one-time startup correction in `update()` or for our
  GUI-originated `recolor` scripting event.
- Do not reintroduce: per-tick/per-N-tick sweeps, `os.clock` throttles,
  revision caches for sweeps, `guiUpdate` polling.

## GUI hook rules

- No engine assign/buy/color-change event exists, so assignment-time
  reaction lives in GUI state: `content/auto_vehicle_color/gui/hook.script.lua`
  wraps the `api.cmd` factories (`^make.+Cmd$`, records kind+args per
  command object) and `sendCommand`.
- Commands are never blocked or altered, only observed; follow-ups fire
  only from a success callback. Callback-less commands pass through
  unchanged, except the names in `gui/watch.lua` `CALLBACKLESS`, which get
  the hook's own success callback (currently only `makeVehicleReplaceCmd`).
- Loop safety by construction: follow-ups are sent without a callback and
  are not watched commands, so they pass through untouched and never
  re-enter. Install once (module-load/first-recipe guard); the recipe
  renders nothing. The hook performs zero engine reads and forwards targets
  to the engine script.
- Pure decision logic lives in `content/auto_vehicle_color/gui/watch.lua`
  (`extractTargets`) and must stay headless-testable like `sync.lua`.
  GUI → engine only through `api.cmd.makeScriptingSendEventCmd`; event id
  and name live in `content/auto_vehicle_color/events.lua`, imported by
  both sides — never hardcoded.

## API rules

- Game script wiring: a `content/*/*.gs.lua` descriptor with
  `updateScript`/`handleEventScript` → `<name>.script@<fn>`; signatures
  `update(userParams, state, dt)` and
  `handleEvent(userParams, state, src, id, name, param)`. `fileName`
  resolves relative to the descriptor's own directory. Scripting events:
  `api.cmd.makeScriptingSendEventCmd(src, id, name, param)` — the recipient
  receives it only if it called `state:subscribeToEvent(name)` (3rd
  argument, not `id`).
- `ComponentType` members are UPPER_SNAKE (`COLOR`, `TRANSPORT_VEHICLE`,
  `LINE`, `TOWN`, …). A camelCase key evaluates to nil, so
  `getComponent(entity, nil)` throws and every read silently becomes a
  no-op — guard reads with `sync.resolveComponentTypes()`.
- Recolor with `api.cmd.sendCommand(api.cmd.makeEntitySetColorCmd(entity,
  color))`. Paint first, then compare: a vehicle may have no `COLOR`
  component until painted once; never require a pre-existing vehicle color
  before painting (line entities always carry `COLOR`). Unpaintable models
  exist (`vehicle.tv.noCblendMask == false`); the command may be a no-op
  for them. `api.type.LayerConfig.ColorPassFn.LineVehicleColor` is a
  display-time pass, not persistent paint — do not use it for recoloring.
- Observed as-is (they carry a callback): `makeVehicleBuyCmd`,
  `makeVehicleSetLineCmd`, `makeLineCreateCmd`/`makeLineUpdateCmd`, the
  manager's multi-vehicle paint, and everything through
  `engine_react_util.useStepState`/`useStepStateMulti`. Only the
  callback-less `makeVehicleReplaceCmd` gets the hook's injected success
  callback. The single-vehicle paint bucket `makeEntitySetColorCmd` stays
  pass-through (no callback injection), as verified in `tests/run.lua`.
- Do not use TPF2 APIs in TF3: `game.interface.*`, `api.cmd.make.*`
  (TF3 uses `make*Cmd`), bare `handleEvent(src, id, name, param)`. These
  event names do not exist: `line.changed`, `api.cmd.LineModify`,
  `vehicle.changed`, `api.cmd.SetLine`.
- Engine reads: `api.engine.system.lineSystem.getLines()`,
  `api.engine.system.transportVehicleSystem.getLineVehicles(line)`,
  `api.engine.getComponent(entity, api.type.ComponentType.*)`.
  GameScript entities exist only for mods in the running session's mod
  set. Diagnostics:
  `api.engine.system.gameScriptSystem.getEntityForGameScript("<modId>::/<path>.gs")`;
  `print` and `debugPrint` from engine-side scripts reach
  `crash_dump/stdout.txt`.
- Real mod version is `mod.json` `revision`. The mod.io modfile version
  stays "1.0" (the in-game Mod Hub upload sends no version) — leave it.

## Behaviour rules

- Scope: recolor all vehicles of a line, depot vehicles included. Do not
  gate on active/on-road status (`sync.isInDepot` is diagnostics only).
  The line color always wins: manual vehicle colors are overwritten at the
  next event, but manual `setColor` commands are never fought
  synchronously. The line manager's "Replace vehicles" mode must recolor
  too. Trigger is assignment/purchase-time (GUI hook → scripting event),
  not arrival: correct color visible immediately after buy+assign.
- No silent no-ops: every path that does nothing returns a reason
  (`syncOne` → `0, "already-line-color" | "not-on-this-line" |
  "line-read-failed" …`, `1, "recolored-first-time"` for a first paint;
  `syncLine` → `0, "reason=count …", total`) and the engine script logs it.
- Do not reintroduce rejected approaches; the "Verworfen" list in
  `AGENTS.todo.md` is binding.

## Workflow / Gates

- Pure logic in `content/auto_vehicle_color/sync.lua`, headless-testable
  (no globals, context-injected `api`). `lua tests/run.lua` all-green and
  `luac -p` on all Lua files before every commit (plain lua, mocked `api`,
  zero dependencies). Unverified-in-game items stay listed and marked in
  `README.md` until measured in the live game.
- Regeln dieser Ebene. Was nur ein Verzeichnis betrifft, gehört in die
  `AGENTS.md` **dieses** Verzeichnisses — sie wird geladen, wenn eine Datei
  daraus gelesen wird. Ein Plan in `docs/plans/` beginnt mit `**Status:**
  Plan | In Arbeit | Done | Empfehlung, nicht implementiert`. Die
  kanonischen Agent-Regeln laufen über `ratchet` (Preset `agent-rules`):
  `ratchet check` vor jedem Commit und in der CI.

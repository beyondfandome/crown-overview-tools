# 1.2.44 — Stability pass
- Remove stale location fallbacks from recovery, movement route planning, character display, fleet transport and regular reinforcement validation. Valid embarked pieces use their fleet's live position. Explicit muster destinations remain unchanged.
- Location reconciliation writes only location fields; scene-qualified debounce keys avoid collisions. Linked actors are not overwritten by token location reconciliation.
- Fight Club: per-browser/world/GM local persistence; archived bouts and JSON export; separate new bout, clear visible history and restore controls; completed bouts cannot be reopened by restoring wounds. Optional CSV stat refresh preserves lost wounds and requires a new bout. Simple Win remains history-only.
- GM World Integrity Check on current scene: duplicate province/character IDs, stale location mirrors, broken fleet links and absent commanders. Optional location-only reconciliation; no destructive automatic repairs.
- Round clock: same-client reentry guard, designated active GM for advancement, stale clock check. Not a distributed transaction system.
- Earlier patches retained. Live Foundry testing required, particularly transport and multiplayer. Economy and recruitment-wide diagnostics and full cross-GM transaction locking are deferred.

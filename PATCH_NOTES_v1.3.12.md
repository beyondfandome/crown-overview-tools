# Crown Overview Tools 1.3.12 — Consistency and integrity audit

Cumulative maintenance release over 1.3.11. No new balance changes.

## Army and battle integrity
- Standing composition is reconciled to actual strength using whole-soldier proportional allocation. Battle import, sieges, army editing, embarkation, raid cavalry bonuses and military upkeep use that composition.
- The levy/event/mercenary cohorts reconcile per troop type rather than across the old total mix. Losses cannot restore a removed class; explicit GM additions are treated as ordinary levy. The army editor accepts individual soldiers and rejects stale edits or changes to troop counts with a confirmed recovery still pending.
- Zero-standing forces do not count as combatants or initiate sieges; actual standing strength is used instead of falling back from zero to historical strength.
- Recovery includes unrendered army documents and overdue confirmed entries, removes settled entries, validates cohort/formation counts and refuses inconsistent pending records. The Sept is evaluated at settlement using the actual final tile; overdue recovery uses the tile at settlement because earlier positions cannot be reconstructed.
- Victory/defeat thresholds, recovery fractions, regrouping, Sept stacking, no manpower refunds and delayed recovery are unchanged. Retreat/capture/dispersion/pursuit decisions remain GM-managed.

## Economy and calendar
- Building income, Sept/market effects and other active-building checks agree on activation. Legacy building aliases and activation dates are respected; orphan slot cache entries alone do not provide income or other passive effects.
- Granary costs use the same settlement development level as the economy. Stale requests (including requests from another round) cannot charge the current round. The player dialog must be refreshed after a scene/round change.
- Prevent duplicate local round dialogs and concurrent local advance/payment; lock players during advance and only unlock after successful completion. If an advance fails mid-process, inspect the partial round before retrying. Multiple simultaneous GM clients are not an atomic transaction.
- Existing natural growth, civilian deficit/starvation logic, manpower growth, trade deliveries and siege/diplomacy balance are retained.

## Validation
- JavaScript parser and full module evaluation with mocked Foundry globals; no duplicate top-level function declarations.
- Regression checks: all 106 trade goods across 10 market categories, nine principal harvest tiers (28/56/105 normal-year Food), building aliases and activation, saved development, 20 consecutive calendar extensions, rewind/thaw, army vs navy upkeep, deferred upkeep, siege modifiers, granary costs, cohort preservation, siege loss conservation, zero-strength forces, recovery thresholds and idempotence.
- Full multiplayer/Foundry UI testing still required in a test world. Back up the world before installing. Only Crown Overview Tools is changed; Battle Army Tools is not repackaged.

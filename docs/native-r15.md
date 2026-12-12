# Native 0.2.152.20 candidate · maintenance through R15

Base: `50c1b38` (EveJS 261130.2). This is the cumulative difference, not a second import of #74. Main already has the WAL mirror, scheduler partitioning, roadmap, fitting, docking and response fixes. The snapshot worker below serves planning requests; it does not replace the mirror. No roster, driver interval, economy rate or launcher setting changes.

## Package code · change → reason and effect

Paths start at `integration/server/server/src/`. For the playerbot rows, prepend `services/playerbots/playerBot` and append `.js`.

| File | Change and purpose |
|---|---|
| `gameStore/index.js` | Index transient markers by prefix to narrow removals; the original Set still decides membership. |
| `services/dungeon/dungeonRuntimeState.js` | Cache frozen summaries by instance identity so repeated site sweeps avoid rebuilding unchanged records. |
| `services/dungeon/dungeonUniverseSiteService.js` | Check pending hacking outcomes before copying the population graph; retain replay when recovery is needed. |
| `AutonomyRuntime` | Warm common modules at scheduler binding instead of first work; recheck queued tasks before indexed owner lookup. |
| `ColonyRuntime` | Reuse feasibility results within a recipe search; avoid rebuilding candidates while keeping coverage ranking separate. |
| `CombatRuntime` | Prune expired searches and cap both site caches so unique keys cannot retain snapshots indefinitely. |
| `CorpMarketRuntime` | Reuse candidate stations and aggregate shelf quantity for one station/type rather than materializing every offer. |
| `CorpShipStockRuntime` | Request stock candidates for shortages at relevant hubs; avoid synchronous broad market scans. |
| `DirectorRuntime` | Use planning balances and wait for completed station snapshots. Keep replenishment allowances and refit logic from main. |
| `EconomyRuntime` | Coordinate worker reads and expose planning prices, package candidates and station totals; distinguish pending results from empty supply. |
| `ExplorationRuntime` | Retry a pending sale after five seconds rather than completing it prematurely. |
| `MarketDatabase` | Recognize Node 26's aliased SQLite constructor so real readers expose the path workers need. |
| `MarketSnapshot.worker` | Run market snapshot queries away from the simulation thread. This is an added file, not a stock replacement. |
| `MiningEscortRuntime` | Prefer active operation records to avoid copying unrelated operations during escort selection. |
| `OperationRuntime` | Filter fitting items before copying; retain goods while quotes are pending; discard precomputed candidates if skill or local coverage changes the needs. Keep capital docking restrictions. |
| `ProfilerRuntime` | Normalize Windows separators for attribution without rewriting the source profile. |
| `TradeRunRuntime` | Cache hub plans and retry prewarming so successive traders can share market work. |

## R16 follow-up · allocation pressure

- `structure/structureState.js`: filter by system before copying. A local synthetic sweep made 105 copies instead of 14,000 with the same eight refreshes and results.
- `playerbots/playerBotFitCatalogRuntime.js` and `playerbots/playerBotEconomyRuntime.js`: check cached offers first, then stop SQL at the first eligible offer. This avoids allocating all station rows to answer a yes/no question. It does not change purchase validation.
- `tests/catalog-and-structures.test.cjs`: compare seed and player-order presence against the full list and verify refresh, destruction and copy isolation. Fixture results are not live stall measurements.

## Packaging and tests

- `windows-native/evejs-launcher.mod.json`, `windows-native/README.md`, `README.md`, `CHANGELOG.md`: identify the Native candidate; the shared add-on remains 0.2.152.
- `windows-native/history/overlay-0.2.152.19.json`: preserve the shipped ZIP's hashes for upgrade recognition. `integration/manifest.json`: refresh source and overlay hashes; do not substitute locally modified bytes for stock hashes.
- `tests/trade-haulers.test.cjs`: load the director's planning helpers into the isolated VM. `tests/perf-and-combat-logistics-enhancements.test.cjs`: close the mirror before deleting its temporary Windows database. Behaviour assertions are unchanged.

- `tests/fighters-fight.test.cjs`, `tests/idle-combat-pilots.test.cjs`: include station planning and fitting dependencies in VM tests. `tests/structure-defense-and-orders.test.cjs`: supply stock through the snapshot interface.
- `tools/playerbots/build-windows-native.py`: carry retired paths forward so upgrades from older versions can still disable cleanly. `dist/`: rebuild the Native ZIP and the outer add-on ZIP containing it.

## Server-side work tracked separately · not installed by this package

These changes were measured or inspected on a customized server. They require independent stock-file verification and integration review; do not treat this package as a server replacement.

| File(s) | Local change and reason |
|---|---|
| `space/runtime/dogmaEvents.js`, `sessionNotificationTime.js` | Reuse initialized runtime exports without caching incomplete circular imports. |
| `services/dogma/evaluator/graph.js` | Intern keys, flatten edges and reduce temporary stacking arrays. Differential fixture: 600 stacking cases and 1,056 reads matched. |
| `services/corporation/lpWalletState.js`, `services/account/walletAuthorityMirror.js` | Copy edited LP records selectively and avoid redundant copies of freshly deserialized messages. |
| `services/inventory/simulationInventoryProjection.js`, `services/agent/missionAuthority.js` | Clone and freeze projections in one pass; reuse sorted agent data for ranking. |
| `services/dungeon/dungeonRuntime.js`, `utils/serverCpuWatch.js` | Share frozen instance views on read paths; memoize profile frames and narrow sampling windows. |
| `mods/hotPathPerf/loader.js`, `tools/market-seed/src/main.rs` | Track subsystem disable changes for diagnostics; add a type-leading covering index for supply reads. The index increases storage and is not created by this PR. |
| `gameStore/shared-schema/walletChargeSql.js`, `gameStore/sqliteStore.js` | Cache parsed baselines, compare without spreads, advance after deltas, refresh on full writes and forget deletes. Keep these paired. Review rollback/savepoint invalidation before distribution. |

**Evidence boundary:** in the local 5.38 MB wallet replay, the second clean charge took 98.3 ms versus 224.2 ms previously. Without advancing after success, alternate charges fell back to a roughly 1.19 s full write. These are fixture timings, not server tick averages. The earlier R14 window averaged 167 ms with a 2,479 ms maximum. A comparable post-merge run and clean stock upgrade/rollback are still needed. Reconnect bursts and colony maintenance remain open investigations.

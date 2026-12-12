# Native 0.2.152.20 candidate · maintenance through R16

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
- `tests/dashboard-live.test.cjs`, `tests/scheduler-and-scene-tick.test.cjs`: provide the dashboard online-status stub and recognize Windows separators in scheduler logger mocks. Six previously failing tests now pass on Windows; production scheduler behavior is unchanged.
- `tests/living-universe.test.cjs`: make the recruitment assertion deterministic by controlling and restoring the random draw; gameplay randomness is unchanged.
- `tests/install-compose-file.test.cjs`, `tests/market-database-path.test.cjs`: use the host's Compose delimiter and path resolution in Windows fixtures; preserve the existing assertions.
- Latest full Windows run: 758 passed, 10 failed, 34 skipped (802 total). Remaining failures include installer test doubles that use POSIX executables on Windows and an unset server-root fixture. A `.cmd` wrapper experiment did not resolve the installer failures and was reverted. No assertions were removed.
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
| `gameStore/shared-schema/walletChargeSql.js`, `gameStore/sqliteStore.js` | Local-only rollback-aware baseline cache and store invalidation. R16 adds connection, external-commit and transactional token checks; for large wallets it compares owner-scoped typed rows before reusing a baseline after an unrelated database commit. These changes are **not in the package or PR code** and need stock compatibility review before distribution. Fixture: 7 transaction safety checks and 10 replay cases passed; an unrelated-commit revalidation took 43.9 ms versus a 263.4 ms cold reconstruction in separate runs, excluding snapshot creation. |

**Live evidence and limits:** Two local 30-minute customized-server windows, before and after the R16 follow-up, recorded mean loop delay 31.4 → 31.81 ms, delays above 250 ms 36 → 52, and peak tick 228.2 → 249.3 ms. These windows do not establish a live improvement or causality; the worst-delay goal remains unmet. Warning-only wallet timings are censored, not averages of all operations. The local 5.38 MB wallet replay and unrelated-commit numbers above are fixture results, not server tick averages. A clean stock install, upgrade and rollback remain unverified; reconnect bursts, scheduler round trips and colony maintenance remain open investigations.

## R16-P24 — boolean supply checks and light high-water scan (2026-12-12)

Live attribution (P23) ranked `querySellOffers` materialization and clone bursts highest. Two cold-cache universe-wide offer materializations answered only a boolean; both now use the existing scoped `hasSellOffer` (cached list first, otherwise `SELECT 1 … LIMIT 1` over the same region-scoped UNION, identical `stationID != 0 AND price > 0 AND quantity > 0` eligibility, R16-P10 precedent) with the old list path kept as fallback for alternate economy providers:

| File | Change → reason → effect |
|---|---|
| `playerBotOperationRuntime.js` (refit replacement search) | `candidates.find(... economy.listSellOffers(id).some(quantity > 0))` → `economy.hasSellOffer(id)` (fallback preserved); the guard in `resolveSeededT1Module` accepts either interface. Cold-cache cost per candidate drops from a ~5,200-row universe-wide materialization to one bounded LIMIT 1 index lookup. |
| `playerBotOperationRuntime.js` (sibling-substitute ranking loop) | `hasSellOffer` pre-check skips unstocked candidates before `listSellOffers`; stocked candidates keep the exact existing ranking over real offers. |
| `playerBotDirectorRuntime.js` (`courierPays`) | filter+sort+some → single early-exit scan with the identical predicate (Jita station, quantity > 0, price > 0, price <= order price); no allocation or sort. |
| `services/inventory/itemStore.js` (`getLocalItemIDHighWaterMark`) | full `normalizeInventoryItem`/`buildInventoryItem` per row (31k items when the ID reserve batch is empty) → light scan reading only coerced itemID/typeID, which is exactly the null rule and carried itemID of the normalize path. Note: a corrupt plastic-wrap row that previously threw inside build now simply contributes its ID — the scan is read-only ID allocation, no item is built or mutated. |

Differential test (`p24-diff.cjs`, scratch): 3,000 randomized courier fixtures and 3,000 randomized high-water fixtures (nulls, string/NaN/fractional IDs, shipID fallbacks, invalid types) — old vs new identical on every trial. Full suite after rebuild: 802 tests, 767 passed / 0 failed / 35 skipped (same counts as P22); both ZIPs rebuilt (349 payload files in the Native ZIP). Live-tree copies are patched identically (backup `_local/playerbots-fresh-r16-backups/20261212-151500-a9969f1f`). No live-server gain is claimed from this pass; a matched 30-minute window is the next measurement.

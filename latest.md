# GSoC watcher

Last run: 2026-12-30 06:00 UTC  
Watching **299** GSoC org GitHubs.

Scanned issues opened since 2026-12-30T04:45:28Z: **105** new, **10** passed the noise/interest filter, **2** genuinely free.

## Free to claim

- [OneBusAway/maglev#2651](https://github.com/OneBusAway/maglev/issues/2651) `vehicles-for-agency`: per-vehicle query amplification (~18–23 SQLite queries/vehicle) from missing read reuse, direct `.Queries.*` calls, and discarded `BuildTripStatus` work
- [OneBusAway/maglev#2650](https://github.com/OneBusAway/maglev/issues/2650) `stops-for-location`: uncapped `routeType` pipeline scans all in-bounds stops (HTTP 500 past 32,766 SQL variables) and `utils.FilterRoutes` full-scans `routes` on every request

# GSoC watcher

Last run: 2026-12-28 03:01 UTC  
Watching **299** GSoC org GitHubs.

Scanned issues opened since 2026-12-28T01:45:43Z: **150** new, **34** passed the noise/interest filter, **34** genuinely free.

## Free to claim

- [ML4SCI/DeepLense-AI-Scientist#1068](https://github.com/ML4SCI/DeepLense-AI-Scientist/issues/1068) **[beginner]** Nine agents: a `model=` given together with `config=` has no test. Switching it off keeps the whole suite green, and every agent then silently calls the config's model instead of the one you asked for
- [ML4SCI/DeepLense-AI-Scientist#1069](https://github.com/ML4SCI/DeepLense-AI-Scientist/issues/1069) **[beginner]** The mock and Docker simulators: 7 details have no test. Switching them off keeps the whole suite green, and then the images of a failed render are handed out, or `cdm` and `vortex` images look exactly like `no_sub`
- [ML4SCI/DeepLense-AI-Scientist#1070](https://github.com/ML4SCI/DeepLense-AI-Scientist/issues/1070) **[beginner]** A failed model call in `model_comparison_eval.py` and `run_planner_reliability.py` has almost no test: switching off 11 lines that handle it keeps the whole suite green, and one bad reply then ends a paid run and loses its results
- [OneBusAway/pocket#130](https://github.com/OneBusAway/pocket/issues/130) core: parse_gtfs_time accepts malformed fields like 8:5:3 and 8:+5:03
- [OneBusAway/pocket#131](https://github.com/OneBusAway/pocket/issues/131) core: alert text matching ignores underscore tags and matches conflicting regions
- [OneBusAway/pocket#132](https://github.com/OneBusAway/pocket/issues/132) core, db: stop coordinates are not validated before interpolation
- [OneBusAway/pocket#133](https://github.com/OneBusAway/pocket/issues/133) core: short_route truncates Route 10 and Route 20 to Rout
- [OneBusAway/pocket#134](https://github.com/OneBusAway/pocket/issues/134) core: a 4-character route with a canceled status shows no time on an 8-column LCD
- [OneBusAway/pocket#135](https://github.com/OneBusAway/pocket/issues/135) core: a long status on an LCD hides a later shorter time
- [OneBusAway/pocket#136](https://github.com/OneBusAway/pocket/issues/136) core: blank or invisible-only stop names produce blank LCD titles
- [OneBusAway/pocket#137](https://github.com/OneBusAway/pocket/issues/137) core: plain-text board says "1 minutes"
- [OneBusAway/pocket#138](https://github.com/OneBusAway/pocket/issues/138) core, db: non-binary calendar weekday flags are silently treated as false
- [OneBusAway/pocket#139](https://github.com/OneBusAway/pocket/issues/139) core, db: calendar rows with end_date before start_date are accepted
- [OneBusAway/pocket#140](https://github.com/OneBusAway/pocket/issues/140) core: stop-only alert selector ignores a contradictory agency_id
- [OneBusAway/pocket#141](https://github.com/OneBusAway/pocket/issues/141) core, db: route type and direction alerts on shared stops ignore route agency
- [OneBusAway/pocket#142](https://github.com/OneBusAway/pocket/issues/142) core, db: agency.txt with differing timezones is silently accepted
- [OneBusAway/pocket#143](https://github.com/OneBusAway/pocket/issues/143) core, db: duplicate stop IDs in stops.txt silently last-win
- [OneBusAway/pocket#144](https://github.com/OneBusAway/pocket/issues/144) core: redirects keep dot segments in the requested URL
- [OneBusAway/pocket#145](https://github.com/OneBusAway/pocket/issues/145) core: out-of-range timestamps map to 1970-01-01 in local_date
- [OneBusAway/pocket#146](https://github.com/OneBusAway/pocket/issues/146) core: cached snapshot empty-board note ignores elapsed time since the poll
- [OneBusAway/pocket#147](https://github.com/OneBusAway/pocket/issues/147) core: keep_per_route limit is per route only and crowds out a second headsign
- [OneBusAway/pocket#148](https://github.com/OneBusAway/pocket/issues/148) core: decomposed accented letters lose their accents on Latin-1 displays
- [OneBusAway/pocket#149](https://github.com/OneBusAway/pocket/issues/149) core: bidi control characters become '?' on displays
- [OneBusAway/pocket#150](https://github.com/OneBusAway/pocket/issues/150) core: a surviving digit defeats the fallback to the stop ID
- [OneBusAway/pocket#151](https://github.com/OneBusAway/pocket/issues/151) core: plain-text board misaligns CJK and combining characters
- [OneBusAway/pocket#152](https://github.com/OneBusAway/pocket/issues/152) cli: arrivals count down from before a slow real-time fetch
- [OneBusAway/pocket#153](https://github.com/OneBusAway/pocket/issues/153) cli: --watch interval drifts by the fetch and render time
- [OneBusAway/pocket#154](https://github.com/OneBusAway/pocket/issues/154) core: future-dated real-time updates are treated as fresh indefinitely
- [OneBusAway/pocket#155](https://github.com/OneBusAway/pocket/issues/155) core: skipped local dates get the wrong UTC anchor in service_day_start
- [OneBusAway/pocket#156](https://github.com/OneBusAway/pocket/issues/156) core: whitespace in alert language tags prevents matching
- [OneBusAway/pocket#157](https://github.com/OneBusAway/pocket/issues/157) core: duplicate CSV headers silently pick the first column
- [OneBusAway/pocket#158](https://github.com/OneBusAway/pocket/issues/158) core: read_stops scans every configured stop for every stops.txt row
- [OneBusAway/pocket#159](https://github.com/OneBusAway/pocket/issues/159) core, cli, esp32: Window config type is duplicated in CLI and ESP32
- [OneBusAway/pocket#160](https://github.com/OneBusAway/pocket/issues/160) core: Strings and Patterns duplicate byte-table accessors

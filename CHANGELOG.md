# CHANGELOG

All notable changes to TarponTrace will be documented here.

---

## [2.4.1] - 2026-04-30

- Hotfix for leaderboard sync dropping catch events during high-concurrency weigh-in windows — was a race condition that only showed up when 40+ boats checked in within the same 8-minute span (#1337)
- Fixed GPS tag timestamp drift causing chain-of-custody gaps on older Garmin units; added a 90-second tolerance window that should cover most hardware clock skew
- Minor fixes

---

## [2.4.0] - 2026-03-14

- Rolled out the new outlier flagging engine — weight distribution analysis now uses a per-tournament baseline instead of the global historical average, which was generating too many false positives on specialty bass circuits with unusual size profiles (#892)
- Video hash verification now checks frame-level integrity at the hook event and weigh-in endpoints instead of just the full file hash; closes a loophole where re-encoded clips were passing clean (#441)
- Entry fee processing upgraded to handle multi-angler team splits at checkout; previously you had to collect and submit as a lump sum which nobody did correctly
- Performance improvements

---

## [2.3.2] - 2026-01-08

- Patched satellite uplink retry logic that was silently swallowing failed custody handoffs in low-signal coverage areas (Gulf Coast tourneys were hit hardest by this)
- Tightened the lead-shot weight anomaly threshold after a tournament director reported the old tolerance was still passable with smaller payloads — new floor is based on species-adjusted density curves (#789)

---

## [2.2.0] - 2025-07-22

- Initial release of the live leaderboard with real-time catch ingestion; standings update on GPS tag confirmation rather than manual entry, which is the whole point
- Added statistical outlier dashboard for tournament directors — surfaces catch weight Z-scores per angler across the day with configurable alert thresholds
- Minor fixes
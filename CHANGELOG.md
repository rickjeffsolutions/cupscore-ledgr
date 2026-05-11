# CHANGELOG

All notable changes to CupScore Ledger will be noted here. I try to keep this up to date but no promises.

---

## [1.4.2] - 2026-04-30

- Fixed a gnarly edge case where lot diffing would silently drop the final roast curve data point if the profile ended on a crash cool — was causing misleading divergence scores for Nordic-style profiles (#1337)
- Importer lot number field now accepts alphanumeric prefixes from the major importers (you know who you are) instead of choking on them
- Minor fixes

---

## [1.4.0] - 2026-03-14

- Sensory history search now supports filtering by processing method AND harvest year simultaneously — this was way overdue and honestly embarrassing that it took this long (#892)
- Reworked the baseline divergence flagging logic so that washed vs. natural lots from the same origin don't trigger false positives against each other; they're different coffees, treat them that way
- Added a visual curve diff view that should feel familiar if you've used any modern code review tool — color-coded delta bands over the roast timeline, charge temp through first crack
- Performance improvements

---

## [1.3.1] - 2026-01-22

- Patched cooperative name deduplication which was creating ghost provenance records when the same co-op was entered with and without accent marks (#441)
- Cupping score entry form now saves a draft locally so you don't lose a full table evaluation if your browser does something stupid

---

## [1.2.0] - 2025-08-05

- First pass at roast profile versioning — you can now checkpoint a profile against a specific lot and come back to it when the next harvest lands from the same farm; the whole point of this thing
- Farm and cooperative metadata is now its own record type instead of a freetext field, which breaks some older imports but is the right call long-term (migration script is in `/tools`)
- Bumped minimum Node version, cleaned up some dependencies that were getting stale
- Minor fixes
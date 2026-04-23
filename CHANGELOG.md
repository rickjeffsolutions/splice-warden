# CHANGELOG

All notable changes to SpliceWarden are documented here.

---

## [2.4.1] - 2026-03-08

- Fixed a regression where OTDR trace files over 12MB would silently fail to attach to splice records instead of throwing a proper validation error (#1337)
- GPS coordinate snapping now respects vault/handhole boundary polygons when a technician is logging a splice within ~3m of a defined structure — was causing some records to land in the street
- Minor fixes

---

## [2.4.0] - 2026-01-14

- Technician certification records can now be bulk-imported via CSV with a column mapping UI instead of having to enter them one at a time like an animal (#892)
- Added route segment filtering to the splice history query view, so you can actually isolate a specific fiber span without scrolling through every event on the ring
- The 3am outage report email now includes the last confirmed OTDR baseline reading alongside the alert, which should save about fifteen minutes of "where is the last clean test" archaeology per incident
- Performance improvements

---

## [2.3.2] - 2025-10-31

- Patched an issue where concurrent splice record submissions from two techs on the same route segment would occasionally produce a duplicate entry with a null cert reference (#441) — this was rare but ugly when it happened
- Shared drive import connector now handles the deeply nested folder structures that some of the older contractor orgs apparently love, instead of just giving up at depth 4

---

## [2.3.0] - 2025-09-03

- Initial release of the queryable splice map view — you can now filter your entire outside plant by tech, date range, fiber type, and loss reading in one place instead of cross-referencing three spreadsheets
- OTDR result parsing expanded to cover Viavi and EXFO export formats in addition to the original JDSU/AFL support; field crews have been asking for this for a while
- Added a certification expiry warning banner to the technician profile page (warns at 60 and 30 days out)
- Minor fixes and some small UI cleanup on the splice detail modal
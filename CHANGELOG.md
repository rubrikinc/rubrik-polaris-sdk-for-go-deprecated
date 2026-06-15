# Changelog

## v1.0.17 (2026-06-15)

- Change the `clusterId` variable in the `AllPolarisEventPerTimePeriod` query from `String` to `UUID!` to match the schema and fix server-side validation.

## v1.0.16 (2025-06-10)

- Add limits to activity and series connection wherever missing.
- Remove radar events query which is not used anywhere
- Add sleep between consecutive activitySeriesConnection calls
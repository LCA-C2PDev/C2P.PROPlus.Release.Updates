# Stable 2026.12.10.1

- Added Scheduler **Repeat Throughout Day** for enabled fixed-local-time events with finite recurrence bounds.
- Preview intraday starts at a chosen interval and inclusive cutoff; review conflicts and select dates before atomic save.
- Generate independent series preserving recurrence anchors. Existing matching occurrences are retained; reruns fill missing starts.
- Generated events have no campaign linkage and use category/default styling.

Validation: 12 focused SchedulerRepeatDay tests passed in Debug before the version bump; operator reports manual UI verification. Release publishing and the freshly published independent updater's package validator passed. Formatting verification remains blocked by the SDK build-host environment. This package has not been tested with a previously distributed updater binary.

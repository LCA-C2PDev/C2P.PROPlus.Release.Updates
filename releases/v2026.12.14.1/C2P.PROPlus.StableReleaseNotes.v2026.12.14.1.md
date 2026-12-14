## Stable v2026.12.14.1

PROPlus now groups related incidents in the daily JSON audit log. Support engineers can follow an operation across records and distinguish an orderly exit, an observed fatal exception and an unexpected end with an unknown cause.

- Repeated network probe and audio endpoint warnings retain the first diagnostic, summarize repeats and record observed recovery.
- Scheduler navigation records available HTTP status and authentication challenges. Diagnostic fields are bounded and sensitive details are filtered.
- Daily rollover retains the run identifier and links both files. Update download progress callbacks are throttled.

This update leaves prayer priority, relay sequencing and Scheduler playback rules unchanged. The full installer and Preview channel are distributed separately.

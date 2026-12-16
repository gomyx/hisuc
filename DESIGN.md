# hisuc design notes

These design notes explain why hisuc keeps its unix wrap report sorted, small and free of runtime dependencies.

Covers unix wrap for dates and durations. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- The IANA time zone database changes several times a year, so this case is handled explicitly.

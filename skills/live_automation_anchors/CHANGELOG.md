# Changelog

## v1.0.0, 2027-01-01

- First tagged version. Confirm anchor values, timing assumptions, and real reported gate values before enabling a live automation.
- Jan 1 gate added: prove arrival lead time, not just radius. Work out lead time from poll cadence and approach speed, verify backup path health at arm time and before arrival, judge the first real arrival by its audit record against gate arrival, and fix a late fire by shortening the near destination poll interval or adding a faster signal, not by widening radius alone. Trap: garage opener fired at 35.3 m on Dec 31, poll lag ate the lead time, backup health was false.

## unreleased
- Imported into master skills repo 2026-12-29, no prior VCS history.

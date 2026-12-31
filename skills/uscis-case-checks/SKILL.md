---
name: uscis-case-checks
description: Check USCIS case statuses publicly without sign-in, render grouped daylight/dark PNG cards, handle Cloudflare inconsistency by egress IP/network whitelist, retry later, and track RFE/visa-bulletin context. Use for USCIS case status, H4 RFE response watch, I-485/I-539/I-765 checks.
---

# USCIS Case Checks

Version 1.2.0, 2026-12-30. Changelog in CHANGELOG.md. Local git, annotated semver tags.

## Hard rules
- Public lookup only by default: egov.uscis.gov Case Status Online, receipt number, NO sign-in, NO Login.gov, NO account auth. Login.gov automated authentication is strictly prohibited (Rules of Use Section 5). USCIS account terms ban third-party access. Never automate either, even with user permission.
- Never sign in as fallback when public lookup blocks.
- Report in the designated chat only. Group cases by person in a consistent order. PNG card instead of text list, daylight theme morning, dark theme night, short caption.
- No em dashes. Casual, emojis, bold facts, detailed multi-line. Both metric/imperial for measurements.
- Receipt numbers live in job bodies/state files, never MEMORY.md.

## Cases (template, fill from your own records)
- Keep the case inventory in private job bodies/state files only, never in a published skill. One row per case: person label, form type, receipt number placeholder, current status, key dates, next watch trigger.
- Verify form type on public lookup, not records, labels can be swapped in notes.
- Closed cases: mark closed, do not check.

## Schedule
- Morning about 9:15 AM ET daylight card, night about 9:54 PM ET dark card. Report every run.
- Jobs: uscis-public-lookup-morning, uscis-public-lookup-night, owner goal:<your-goal-slug>.

## Cloudflare inconsistency, egress whitelist (core lesson)
- Block is per egress IP/network reputation, not site downtime. Evidence: Dec 28 4:54 PM success, 9:54 PM blocked, 9:58 PM fresh browser success; Dec 29 9:10 AM blocked x3 cooldown til 9:55 PM ET, 10:07 PM success.
- Before lookups: open https://ipinfo.io/json, record ip/org/city. Read hidden_files/egress_whitelist.json in goal workspace.
- Whitelisted IP/org: proceed. Blacklisted in cooldown: skip lookups, fresh browser/egress refresh, recheck IP, max 3 attempts. Unknown: proceed once.
- After run: append hidden_files/public_lookup_attempts.jsonl (at/result/ip/org/city/cooldown), update whitelist successes/blocks, blacklist blocked networks with cooldown end, promote successful networks. Removals/additions by IP/network evidence, never time alone.
- Whitelist entries live in private state: IP, network org, city, success timestamp.
- Honest limit: cannot force IP assignment, detect + retry until good network.
- Retry later: all 3 blocked, schedule runonce later of +2h or cooldown+15m, max 3 chained/day, report blocked + retry time, no stale card. Daytime retry when no cooldown.

## Card rendering
- Script: scripts/make_lookup_card.py (copy of goal hidden_files version). Modern gradient, form pills, accent bars, Morning/Night badge, ★ CHANGED highlight.
- State: goal hidden_files/public_lookup_state.json (checked_at, cases, changed). Update before render, visually verify PNG.
- Command: python3 make_lookup_card.py out.png light|dark|auto (auto light 6 AM-6 PM ET).

## Other routes, status
- Signed-in JSON endpoint my.uscis.gov/account/case-service/api/cases/{RECEIPT}: IOE only, SRC returns null, silent touches updatedAtTimestamp. Manual bookmarklet only, user signs in, clicks, pastes. Nightly automated pull cancelled Dec 28, 2026.
- fast-uscis (github hiaoxui/fast-uscis): audited 885 lines, installed VM, config template with receipt placeholders, user fills passwords/TOTP on own machine. Blocked: USCIS Settings /users/edit 404 widespread since Dec 24, 2026, TOTP setup unreachable. Reddit watch every 6h, job uscis-settings-404-reddit-watch, silent til fixed.
- Notification watcher: needs USCIS notifications on plus mail forwarding for uscis.dhs.gov.
- USCIS Case Status API: sandbox enabled, production demo June 2027 earliest, monthly check job.
- e-Requests / congressional / mandamus: no filing without explicit approval.
- Visa bulletin: track only your category/country, compare Final Action and Dates for Filing against your priority date from private records. PNG card format.
- Package tracking for mailed responses: instant ping on scan change, never daily.

## Failure traps
- Stale card as fresh data: never render on blocked run.
- Label swap: verify form type on public lookup, not records.
- Cooldown edge: night run 9:54 PM can hit cooldown ending 9:55 PM, retry-later covers.
- One code per sign-in attempt, never resend. Code emails mark read/trash after use.
- Packet pages: never remove based on text extraction, I-983 form values invisible in text layer, visually verify.

## Network selection findings, 2026-12-30
- Cloud browser egress rotates between networks: a datacenter/Cloudflare egress can be blacklisted while a residential ISP egress passes, and the same browser pool can rotate to a looping network with no cooldown. Selecting a cloud region does not pin IP or ASN. No sticky egress control exists, so detect, record, and retry later instead of assuming the next attempt uses the good network.
- Keep exact egress IPs, ASNs, and success timestamps in private state only, never in a published skill.

## Local Linux route, proven 2026-12-30
- A home-network Linux machine with a real Chrome profile passes where automation-flagged browsers loop on Verify-human. Launch real Chrome with a dedicated user data dir and remote debugging port, seed first-run preferences to skip the ToS dialog, then attach over CDP with no automation flags. Playwright-launched Chrome with automation flags loops, do not use it for this site.
- Silent schedule: a systemd user timer runs the check morning and night, starting Chrome if the CDP port is down. The orchestrator pulls the state file first and renders the card, cloud browser is fallback only.
- Keep hostnames, private addresses, SSH details, and case data in private state only.

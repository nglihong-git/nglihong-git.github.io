# Service Watchdog

## Enroll every armed service by discovery

- Store a copy of each background service unit under `~/workspace/<project>/systemd/` beside the project it belongs to, because the system copy does not survive a virtual machine replacement.

- Discover the fleet on every check by scanning `~/workspace/*/systemd/*.service` instead of keeping a hand written list, so a service you arm is watched from its first check without any extra step.

- Skip snapshot export paths when you scan, because a copy under a github export snapshot is not a live service.

- Treat the workspace copy as the source of truth for reinstalling a unit, and never edit the system copy without updating the workspace copy first.

## Repair a missing, stopped or disabled service

- Run the watchdog as pure code every 60 seconds and spend no agent token when nothing needs repair.

- Reinstall a unit from its workspace copy when the system copy is missing, then reload the service manager and enable and start the service.

- Re-enable and restart a unit that is installed but stopped or disabled, because a stopped or disabled unit is a failure to repair, not a sign that the service was retired.

- Log each repair with the time, the unit name and the action taken, and append the same repair to an events file that a hook can watch.

## Remove a service only through exclusions

- Remove a service from the watch list only by adding it to the exclusions file in the watchdog directory, with the reason, the date and the basis recorded beside it.

- Add an exclusion only when the user explicitly pauses, suspends or removes the service, or when a log records that the service reached its end of life.

- Leave a retired one time service and a superseded legacy service in the exclusions file, so discovery never resurrects a service that is meant to stay gone.

- Never treat a missing, stopped or disabled unit as a retirement on your own judgment.

## Report only failed repairs and stay silent otherwise

- Log every repair to the watchdog log, but append to the events file only when a unit is still missing, disabled or inactive after a full repair pass, because the user wants to hear only about failed repairs (directive 2026-11-11, replacing the earlier report every repair rule).

- Wake an agent only when the events file grows, and give the woken agent the failure payload so it can verify the unit is still down and report the failure once.

- Dedupe failures with a failing units state file, so a unit that stays down alerts once when it enters the failing state instead of re-alerting on every check.

- Verify the repair by checking that the unit is installed, enabled and active after the watchdog pass, and treat any unit that fails that check as the failed repair to report.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep the per listener heartbeat revival in event_driven_listeners for listeners that wake an agent on a real event, and use this watchdog for the systemd health of the whole fleet underneath them.

- Keep a daily safety net run that checks fleet health and sweeps once for missed work, so a watchdog failure still surfaces within a day.
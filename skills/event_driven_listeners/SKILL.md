# Event Driven Listeners

## Replace agent polling with code

- Replace an agent cron that polls a source on a schedule with a small code program that polls the source every 45 or 60 seconds.

- Read the source through an already connected connector CLI so the poller needs no new credential and no agent token.

- Seed the seen set on the first live run so old items never wake an agent as if they were new.

- Append only genuinely new items to an events file and write a heartbeat file on every cycle so a later check can tell whether polling is alive.

- Store a watermark for each thread or mailbox so a later cycle checks only items that advanced past that watermark.

- Skip system rows and items already marked handled or reported so the same item cannot event twice.

- Back off on errors by doubling the wait up to 600 seconds and keep looping so one failed read never kills polling.

## Keep the listener alive in code

- Store the canonical service unit in the workspace and install a copy into the system service directory because the system copy does not survive a virtual machine replacement.

- Let a lightweight hook check the heartbeat every 60 seconds and treat a heartbeat older than 300 seconds as stale.

- Revive a stale listener in code under a lock by reinstalling the unit when it is missing, reloading the service manager, enabling the service, and starting or restarting it.

- Wait up to 15 seconds after revival for a fresh heartbeat and log the revival so the run stays silent on success.

- Parse heartbeat timestamps with GNU date and never with the jq date parser that returns zero for timestamps with a plus zero offset because that bug silently disabled the old stale check.

- Test revival through a scheduled hook poll and never through a manual dry run alone because manual runs can return fast silent results that do not reflect production behavior.

## Verify a fix before calling it fixed

- Wait until the heartbeat stays fresh across at least 15 minutes of consecutive poll cycles before you report a listener as fixed, because one good check does not prove the failure is gone.

- Report a single good check as still verifying, and name how many good cycles you have seen so far, so the user never mistakes an early check for a fix.

- Verify the fix from inside the service itself by starting the actual service and reading its own log, because a connector call that runs in about 2 seconds from an agent shell can still time out when the service runs it.

- Never treat an agent shell run of the poller as proof the service is healthy, because the shell and the service run under different approval and timeout conditions.

- Do not restore a paused listener on the strength of an agent shell test alone, and report one line when the in-service test fails instead of starting a restore.

## Wake an agent only on a real event

- Let the hook watch the events file by byte offset and wake an agent only when the file grows past the stored offset.

- Keep the stored offset unchanged on dry runs so a test never consumes a real event.

- Wake an agent for a stale heartbeat only when code revival failed and the heartbeat age passed 900 seconds.

- Give the woken agent the new events as payload and let the agent verify each event against the live source before acting so the action stays idempotent.

- Disable the old agent polling cron before starting the listener so the two routes cannot race and handle the same item twice.

- Never report a cancellation or deletion from absence in one filtered list alone.

- Check the full or unfiltered list for the same day before you report a disappearance, because a filtered list can drop an item that only started or changed state.

- Treat an item that left a filtered list but still appears in the full list as started or in progress, not as cancelled.

- Count an item as cancelled only when it is missing from both lists or carries an explicit cancelled status.

- Wait instead of reporting when the confirming check fails, and name the failed check in the next run so the next cycle can decide with fresh data.

## Keep a daily safety net

- Convert the old agent polling cron into one daily safety net run instead of deleting the check entirely.

- Let the safety net check listener health, revive the listener when needed, and sweep once for missed events.

- End the safety net silently when the listener is healthy and nothing was missed.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a true push or webhook route when the source offers one and the account setup cost is acceptable, and keep the code poller as the fallback when push needs a new credential or a public endpoint.

- Match the poll interval to how fast the source changes and how costly a miss is, and shorten it only when a real miss proves the current interval is too slow.
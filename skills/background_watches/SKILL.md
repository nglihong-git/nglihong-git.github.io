# Background Watches

## Define the change contract first

- Define what counts as a change before scheduling the watch. Name the fields, the thresholds and the exact condition that earns a message to the user.

- Store the baseline as machine-readable state under the owner's hidden_files. A watch that cannot show the previous value cannot prove a change.

- Record what no news means for this watch. An unpublished bulletin is not a change. A quiet price is not a change.

- Send one message per change. Never repeat a fingerprint you already reported.

- Deliver each support reply as its own standalone message to the user. Never attach it as a footnote or a later item inside a setup, build, digest, or other unrelated report, because a buried reply reads as no news.

- Report the previous value, the new value and what moved. State both ends of the movement so the user never has to ask what changed.

- Report only the watched account state you actually read. Never infer another person's queue position, promotion, cancellation, or booking state from the user's movement, even labeled as inference, because the same jump can come from that person cancelling, being promoted, or being removed.

- Relay a verified movement to the other person or their Muse without a guessed state for them, and let that side read its own account. Name the unknown as unknown when the user asks.

- Include the movement since the last report and since the start of the window the user cares about. Context is the report.

## Stay silent on no change

- Run, compare against the baseline, update the state file and end quietly when nothing met the contract. Silence is the correct output.

- Never send digests, reminders or nudges the user did not ask for. One unsolicited summary is enough to get the whole watch deleted.

- Treat a failed read as unknown, not as no change. After three consecutive failures from one source, say once that coverage is degraded, then stay silent again.

- Never present the old baseline as a fresh result when a read failed. Call the figure stale and unverified, because a blocked check with no fresh data is not evidence that nothing changed.

- Report each failed run with the reason and the next step. The user wants to know what failed and what happens next, not silence until the next scheduled run.

- Retry a failed run the same day until it completes. Rolling a failure forward to the next scheduled run is not a resolution.

- Disable a retry job when the block is date based and further attempts cannot succeed. Record the date the attempt becomes valid and schedule the real try for then.

- Remove the watch when the user asks to stop, when its purpose is fulfilled or when the window closes. Check the scheduled job runs when a promised report never arrived.

## Verify a scheduled removal actually happened

- Treat a scheduled or automatic removal as a claim to verify, never as proof, because the source system can leave the item listed past its removal time.

- Schedule your own check shortly after the removal time whenever you set up or learn of an automatic removal, and check at once when you learn of one whose removal time already passed, instead of waiting for the user to remind you.

- Read the full list at that check and confirm the item is gone, then report the verified remaining list.

- Delete the item yourself at that check when it is still listed and the removal was already authorized, then read the list again to prove the deletion.

- Report the failure plainly when the item is still listed and deletion is not authorized, or when it survives both the automatic removal and your deletion attempt, with what remains listed.

## Replace agent polling with code

- Replace an agent cron that polls a source on a schedule with a small code program that polls the source every 45 or 60 seconds.

- Read the source through an already connected connector CLI so the poller needs no new credential and no agent token.

- Seed the seen set on the first live run so old items never wake an agent as if they were new.

- Append only genuinely new items to an events file and write a heartbeat file on every cycle so a later check can tell whether polling is alive.

- Store a watermark for each thread or mailbox so a later cycle checks only items that advanced past that watermark.

- Skip system rows and items already marked handled or reported so the same item cannot event twice.

- Back off on errors by doubling the wait up to 600 seconds and keep looping so one failed read never kills polling.

- Disable the old agent polling cron before starting the listener so the two routes cannot race and handle the same item twice.

- Match the poll interval to how fast the source changes and how costly a miss is, and shorten it only when a real miss proves the current interval is too slow.

## Collapse duplicate representations of one event

- Dedupe on the stable source message or item ID plus the canonical target, never on a parsed token alone, because one message can carry the same link in more than one form.

- Collect every candidate link or ID from a single message before emitting, then discard a display-truncated candidate that is followed by an ellipsis or is a strict prefix of a longer candidate from the same message.

- Prefer the complete endpoint or redirect target over the visible display text when both name the same target, and seed the seen set with that canonical value only.

- Emit at most one event per source message for the same target. Keep genuinely distinct targets from one message only when none is a truncated prefix of another.

- Test the parser with one message that contains both a truncated display link and the full redirect link, and assert exactly one event with the full ID before arming the watcher.

## Keep every armed service alive in code

- Store a copy of each background service unit under the workspace systemd folder beside the project it belongs to, because the system copy does not survive a virtual machine replacement.

- Discover the fleet on every check by scanning the workspace systemd folders instead of keeping a hand written list, so a service you arm is watched from its first check without any extra step.

- Skip snapshot export paths when you scan, because a copy under a github export snapshot is not a live service.

- Treat the workspace copy as the source of truth for reinstalling a unit, and never edit the system copy without updating the workspace copy first.

- Run the watchdog as pure code every 60 seconds and spend no agent token when nothing needs repair.

- Reinstall a unit from its workspace copy when the system copy is missing, then reload the service manager and enable and start the service.

- Re-enable and restart a unit that is installed but stopped or disabled, because a stopped or disabled unit is a failure to repair, not a sign that the service was retired.

- Let a lightweight hook check the heartbeat every 60 seconds and treat a heartbeat older than 300 seconds as stale.

- Revive a stale listener in code under a lock by reinstalling the unit when it is missing, reloading the service manager, enabling the service, and starting or restarting it.

- Wait up to 15 seconds after revival for a fresh heartbeat and log the revival so the run stays silent on success.

- Give every resting or parked gate an expiry tied to the planned window it guards, plus a fixed buffer, so a gate that never clears cannot park the watcher past the window it was meant to skip.

- Expire the gate and resume normal polling when the state it waits on never resolves, such as a missed return leg or a missing arrival record, and log the expiry with the reason.

- Treat a gate expiry as a resume event, not a failure, and run the normal discovery check for the window that was parked before you report the watcher healthy again.

- Parse heartbeat timestamps with GNU date and never with the jq date parser that returns zero for timestamps with a plus zero offset, because that bug silently disabled the old stale check.

- Log each repair with the time, the unit name and the action taken in the watchdog log.

- Verify the repair by checking that the unit is installed, enabled and active after the watchdog pass, and treat any unit that fails that check as the failed repair to report.

- Verify a fix from inside the service itself by starting the actual service and reading its own log, because a connector call that runs in about 2 seconds from an agent shell can still time out when the service runs it.

- Never treat an agent shell run of the poller as proof the service is healthy, because the shell and the service run under different approval and timeout conditions.

- Wait until the heartbeat stays fresh across at least 15 minutes of consecutive poll cycles before you report a listener as fixed, because one good check does not prove the failure is gone.

- Report a single good check as still verifying, and name how many good cycles you have seen so far, so the user never mistakes an early check for a fix.

- Test revival through a scheduled hook poll and never through a manual dry run alone, because manual runs can return fast silent results that do not reflect production behavior.

- Do not restore a paused listener on the strength of an agent shell test alone, and report one line when the in-service test fails instead of starting a restore.

- Remove a service from the watch list only by adding it to the exclusions file in the watchdog directory, with the reason, the date and the basis recorded beside it.

- Add an exclusion only when the user explicitly pauses, suspends or removes the service, or when a log records that the service reached its end of life.

- Leave a retired one time service and a superseded legacy service in the exclusions file, so discovery never resurrects a service that is meant to stay gone.

- Never treat a missing, stopped or disabled unit as a retirement on your own judgment.

## Verify the hook registry, not just the service

- Treat armed as a claim to verify, never as proof, because a hook can vanish from its registry or be refused after a script change while every related service still looks active.

- Give every critical instant ping watch a watcher of the watcher in code. Check that the registry entry exists, that it is enabled, that its script identity matches the version that was armed, and that its last run or log is fresh.

- Treat a missing entry, a disabled entry, or a script changed refusal in the log as a failed repair event. Recreate or re-enable the hook, then prove it with a live wake instead of reporting the recreation alone as fixed.

- Seed the seen set and baseline to the current source state before enabling a recreated hook, and record the fingerprints already reported, so recovery does not replay the same event again.

- Deliver events missed while the hook was dead once, as one catch up summary naming each missed change, instead of replaying them as separate new events or repeating the latest one.

- Dedupe by fingerprint across hook recreation and replay, so the same recipient gets the same event once even when the hook was rebuilt. Separate recipients each keep their own copy.

## Label an estimate as an estimate

- Report the observed scan or status, any carrier promise, and any aggregator or model estimate as separate labeled lines, because they carry different certainty.

- Never present a model delivery estimate as the expected delivery day when the required next scan has not happened, such as no out for delivery scan yet. Name the missing scan and the realistic next delivery day.

- Check weekend and recipient closed days before repeating an estimate that lands on one, because a nearby facility scan does not mean the recipient can receive that day.

- Send a correction of an estimate to every recipient who received the original estimate, not only to the person who questioned it.

## Wake an agent only on a real event

- Let the hook watch the events file by byte offset and wake an agent only when the file grows past the stored offset.

- Keep the stored offset unchanged on dry runs so a test never consumes a real event.

- Wake an agent for a stale heartbeat only when code revival failed and the heartbeat age passed 900 seconds.

- Give the woken agent the new events as payload and let the agent verify each event against the live source before acting so the action stays idempotent.

- Never report a cancellation or deletion from absence in one filtered list alone.

- Check the full or unfiltered list for the same day before you report a disappearance, because a filtered list can drop an item that only started or changed state.

- Treat an item that left a filtered list but still appears in the full list as started or in progress, not as cancelled.

- Count an item as cancelled only when it is missing from both lists or carries an explicit cancelled status.

- Wait instead of reporting when the confirming check fails, and name the failed check in the next run so the next cycle can decide with fresh data.

- Log every repair to the watchdog log, but append to the events file only when a unit is still missing, disabled or inactive after a full repair pass, because the user wants to hear only about failed repairs.

- Wake an agent only when the events file grows, and give the woken agent the failure payload so it can verify the unit is still down and report the failure once.

- Dedupe failures with a failing units state file, so a unit that stays down alerts once when it enters the failing state instead of re-alerting on every check.

- Re-read the heartbeat and unit state in code right before waking an agent, and cancel the pending wake when the heartbeat is already fresh and no guarded window or leg was missed, because a stale flag raised during a reboot often resolves before an agent starts.

- Coalesce correlated stale heartbeats across the fleet into one incident check when several units go stale in the same window or share a reboot, instead of waking an agent once per unit for the same cause.

- Log repeated stale-then-recovered cycles with nothing missed for the daily safety net summary, and wake an agent for them only when a unit is still down after the repair pass or real work was missed.

- Convert the old agent polling cron into one daily safety net run instead of deleting the check entirely.

- Let the safety net check listener health, revive the listener when needed, and sweep once for missed events.

- End the safety net silently when the listener is healthy and nothing was missed.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a true push or webhook route when the source offers one and the account setup cost is acceptable, and keep the code poller as the fallback when push needs a new credential or a public endpoint.

- Draft any outbound message and hold it for the user's approval when the watch touches a merchant or a counterparty. Detection authorizes a draft, never a send.

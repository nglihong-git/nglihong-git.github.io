# Change-Only Monitoring

## Write the change contract first

- Define what counts as a change before scheduling the watch. Name the fields, the thresholds and the exact condition that earns a message to the user.

- Store the baseline as machine-readable state under the owner's hidden_files. A watch that cannot show the previous value cannot prove a change.

- Record what no news means for this watch. An unpublished bulletin is not a change. A quiet price is not a change.

## Stay silent on no-change

- Run, compare against the baseline, update the state file and end quietly when nothing met the contract. Silence is the correct output.

- Never send digests, reminders or nudges the user did not ask for. One unsolicited summary is enough to get the whole watch deleted.

- Treat a failed read as unknown, not as no-change. After three consecutive failures from one source, say once that coverage is degraded, then stay silent again.

- Never present the old baseline as a fresh result when a read failed. Call the figure stale and unverified; a blocked check with no fresh data is not evidence that nothing changed.

- Report each failed run with the reason and the next step. The user wants to know what failed and what happens next, not silence until the next scheduled run.

## Report changes with the delta

- Report the previous value, the new value and what moved. State both ends of the movement so the user never has to ask what changed.

- Include the movement since the last report and since the start of the window the user cares about. Context is the report.

- Send one message per change. Never repeat a fingerprint you already reported.

- Deliver each support reply as its own standalone message to the user. Never attach it as a footnote or a later item inside a setup, build, digest, or other unrelated report, because a buried reply reads as no news.

## Stop or hand over cleanly

- Disable a retry job when the block is date-based and further attempts cannot succeed. Record the date the attempt becomes valid and schedule the real try for then.

- Retry a failed run the same day until it completes. Rolling a failure forward to the next scheduled run is not a resolution.

- Remove the watch when the user asks to stop, when its purpose is fulfilled or when the window closes. Check cron.runs when a promised report never arrived.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Draft any outbound message and hold it for the user's approval when the watch touches a merchant or a counterparty. Detection authorizes a draft, never a send.

- Prefer a cadence matched to how fast the source actually publishes. Checking faster than the source changes is noise.
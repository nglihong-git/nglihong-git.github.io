# Live Automation Anchors and Timing

## List and confirm every anchor before you build

- Write down each value a live automation depends on before you enable it, such as a departure time, an arrival time, a location, a price, or a date.

- Mark each value as confirmed or unconfirmed, and record where it came from, such as a user statement, an example, a document, or a guess.

- Treat an example figure as unconfirmed until the user confirms it as the real value, even when you already flagged it as unconfirmed in chat or in a log.

- Ask the user to confirm each unconfirmed anchor before the first live run, and name the exact value you need confirmed.

- Keep the automation disabled until the anchor is confirmed, unless the user explicitly accepts a safe fixed value instead.

- Use the user-confirmed fixed value as the anchor when the user gives one, and record that choice with its date.

- Never let a flagged assumption ride on a live run, because flagging it in text does not stop the automation from using it.

## Keep anchors visible and verify the first live run

- Store each anchor in the automation config with its confirmed or unconfirmed status beside the value.

- Show the status in every plan, log entry, and report that uses the anchor, so a later run cannot mistake an example for a confirmed fact.

- Update the status to confirmed only when the user confirms the value, and record the confirmation in the log.

- Re-check an anchor when the user corrects it, and change the config, the plan, and the live schedule together.

- Watch the first live run and compare what actually happened with the anchor, such as the real departure time against the planned departure time.

- Report a mismatch to the user with both values, and fix the anchor before the next live run.

- Stop the automation when the first live run proves the anchor wrong, and ask for the correct value instead of tuning around it.

## Probe while resting for late created events

- Treat event creation time as an anchor to confirm, and ask whether the user can create the event at any time, including late or after it starts.

- Never assume a resting or idle watcher can skip source reads entirely when late created events are possible, because zero reads between windows makes a late event invisible until the next window.

- Probe the source once per rest wake at a bounded cadence, such as each roughly 10 minute wake, so a late or in progress event is caught soon after creation without returning to constant polling.

- Arm every later leg that is still in the future when a late event is found, even when the first leg window has already passed, and say plainly which leg was missed.

- Keep an independent backstop for the most costly leg when one exists, such as an on-device schedule, so a stalled host process does not take every layer down with it.

- State the honest limit when the whole host is down, and name the backstop that remains instead of claiming the watcher still covers the event.

- Verify the rest probe from the running service log after a real late event or a controlled late entry, and never from a manual shell run alone.

## Gate on real state, not a proxy hold

- Read the actual gate of each layer from its config before you propose a hold or claim a tradeoff, and state the gate per layer, such as coordinates on an on-device schedule and a distance check before a direct command.

- Never suppress an independent backstop with a weekday, time slot, or assumed location proxy when a real state gate already prevents it firing in the wrong place, because the proxy removes the redundancy exactly when the main host is down.

- Name the failure a hold prevents that the real gate does not, and remove the hold when there is none.

- Arm the backstop for every future leg of a late-found event even when a proxy hold would have suppressed it, so one outage cannot take both layers.

## Verify gate values against a real payload

- Sample the real reported payload in the state the gate guards before arming, and write the gate against the values that payload actually carries. A parked state can report a null gear or mode field instead of the letter or word the interface shows.

- Treat null, missing, and empty as distinct reported values with their own meaning to confirm, never as a failed read by default and never as the assumed enum value.

- Prove the downstream check runs, not only that a local timer ticks. After arming, read the state file or log and confirm the last source check timestamp advances at the stated cadence and the gate result names a real reported value.

- Report a gate that never passes as a failed watch, not as a quiet wait, when the guarded state is already true in the live payload. Name the field, the reported value, and the value the gate expected.

- Test the gate with the sampled payload for each state it must tell apart, such as parked and moving or ready and downloading, before you call the watcher armed.

## Prove arrival lead time, not just radius

- Treat an armed radius as a claim to prove, not as success. Work out the lead time from the poll cadence and the approach speed, because a wide radius still fires late when location reads lag and the first read inside the radius lands near the destination.

- Verify the backup path health at arm time and again before the expected arrival. Report the automation as armed only when the main path and the named backup are both healthy, and name a false backup health check instead of repeating an older healthy result.

- Judge the first real arrival by the audit record, including the distance and time of the trigger attempt against when the user reached the gate or door. An unlocked or success response after arrival is a late fire, not a working arrival opener.

- Fix a late fire by shortening the near destination poll interval or adding a faster location signal, then prove the next arrivals trigger with time to spare. Widening the radius alone does not fix poll lag.

## Make safeguards survive a missed window

- Never bound a safety or turn-off check to a narrow clock window alone, because a reboot, outage, or stalled host can eat the whole window and leave the controlled thing running for hours.

- Treat a passed safeguard window as overdue work, not as expiry. On startup, restart, and every later wake, recheck the real live state and still act when the planned end has passed and the expected departure or use never happened.

- Size the safeguard window far beyond the worst expected restart gap, in hours rather than minutes when the cost of leaving the thing on is high, and cap repeated failed reads so the wider window does not add unbounded calls.

- Pause or propose pausing the automation before it fires when context already says the planned event will not happen, such as a sick or home day, instead of starting it and relying on the safeguard to clean up.

- Test the safeguard by simulating a restart inside its window, then verify from the service log and the live state that the overdue check still fired.

## Confirm slow async controls honestly

- Measure or bound the worst case duration of an async control path, including every wake, retry, and wait cycle, before you set the client deadline that reports its result.

- Set the client wait longer than that worst case, because a deadline shorter than the real path reports timeout for work that later succeeds.

- Show queued and running as separate states while work continues, and never present a client timeout as a failure while the underlying job is still running.

- Warn the user not to tap again while a toggle is running, and say that a second tap sends the opposite command and can undo the first.

- Read the live state before you flip a toggle, and free the control with a clear retry only after the job truly ends without a confirmed state.

- Test the control through the same queue the user button uses, including the slow wake path, and record the observed duration beside the deadline you set.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask for the real required time or value in the same message as the first plan, so confirmation arrives before any live schedule is set.

- Use a safe fixed anchor the user confirms, such as a fixed departure time, when a live arrival target stays unconfirmed.

- Run the automation in a dry run or log only mode until its anchors are confirmed, so it cannot act on an example figure.

# Bulk Imports and Scans

## Bound the first pass

- Start a new scan or import from the newest items first, and cap the first pass to a small recent window such as the last 7 days or 30 items.

- Expand the window only after the first pass saves cleanly, and record the watermark where the pass stopped so the next pass resumes there.

- Treat a scan that reads the whole history before saving anything as unfinished work, and never present its results as complete.

## Save as you go

- Save each small batch as soon as you read it, about every 5 items, instead of holding all rows until the end of the scan.

- Keep the saved file open and updated after each batch, so an interruption leaves the rows read so far instead of an empty board.

- Check the saved count after each batch, and stop and report plainly when the count stops growing while items remain unread.

## Verify imported rows against the primary source

- Check each imported value against its primary source before you present it, and mark any value you could not check as unverified.

- Read structured fields for the check, such as a state list or a benefit table, instead of relying on a keyword search that can miss a bare list.

- Treat an imported snapshot as a claim to test, not as a fact, when the snapshot came from another tool or an earlier run.

- Never replace a value you could not parse with a plausible number such as 0.

- Use an explicit unknown value such as not stated for an unparsed numeric field, and keep it visible as unknown wherever the row is shown.

- Exclude unknown numeric values from cutoff filters and sorted rankings until you verify them, because a 0 default passes a filter it should not pass and hides the gap.

- Count unknown values before you present the import, and name how many rows carry an unknown in each filtered field, so the user sees the gap instead of a clean total.

- Treat a default already present in a snapshot, such as 0 for an unparsed field, as unverified, and recheck it against the primary source before you present it.

## Reconcile counts before you report

- Compare the number of source items, the number of rows saved, and the number of rows shown, and explain any gap before you report the result.

- Keep a reimport from overwriting a corrected row with the old wrong value, and keep the correction with its source.

- Report the scan as partial when it stopped early, and name how many items were read, how many were saved, and where it stopped.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Run a large scan as a small code program that writes each batch and keeps a watermark, and wake an agent only when the scan finishes or stalls.

- Ask the user to confirm a field when two primary sources disagree, instead of picking one silently.

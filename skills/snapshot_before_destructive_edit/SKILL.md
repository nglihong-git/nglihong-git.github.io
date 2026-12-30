# Snapshot Before a Destructive Edit

## Capture the current state first

- Treat an edit as destructive when saving overwrites the current text and the system offers no version history or undo.

- Read the full current text before you change anything, and save that exact text to a file the user can reopen.

- Capture every field the edit touches, including headlines, summaries, role descriptions, skills, and any text hidden behind an edit form.

- Verify the saved snapshot by reopening it and comparing it with the live text, and do not start the edit until the snapshot matches.

- Take the official export first when the system offers one, and keep the snapshot beside it.

## Check for changes since the snapshot

- Read the live text again right before you save the edit, and compare it with the snapshot you took.

- Stop and take a fresh snapshot when the live text changed since your snapshot, because another session or the user may have edited it in between.

- Name the change you found and ask the user how to proceed when the fresh text conflicts with the planned edit.

## Edit, then verify the rendered result

- Make only the edit you planned, and save it once.

- Read the saved result back from the live page or profile, not from the edit form, and compare it with what you intended to save.

- Check symbols and emoji in the rendered result, because a character that looks right in the form can render as a broken mark on the page.

- Re-enter a broken character and verify the rendered page again, and do not report the edit as done until the rendered result is correct.

## File the snapshot where it belongs

- Save the snapshot to the durable place the user uses for backups, and keep the file name dated so the version it holds is clear.

- Keep a second snapshot when you edit the same profile or resume again later, and never overwrite the earlier snapshot with the newer one.

- Tell the user where the snapshot lives, and what it covers, before you report the edit as finished.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to export the current version themselves when you cannot reach the live text to snapshot it.

- Split a large rewrite into smaller saved edits when the system lets you, so each step stays reversible from its own snapshot.

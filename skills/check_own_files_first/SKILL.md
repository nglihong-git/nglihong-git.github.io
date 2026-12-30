# Check the User's Own Files First

## Search the user's own records first

- Search the user's workspace, memory files, and Drive guides before you answer a question about the user's own plan, benefit, account, policy, or history.

- Treat a question about coverage, leave, pay, or an employer guide as a search of the user's own records first, even when the user names no document.

- Search by the topic and by likely words, then try variants and other locations when the first search misses.

- Say where you looked when the search finds nothing, and name the search as incomplete instead of calling the fact unconfirmed.

- Do not reach for an external login, a provider site, or a fresh web search until the user's own records have been searched and found empty.

## Use what the search finds

- Read the matching guide, table, or list in full before you answer, instead of relying on a keyword hit that can miss a bare list.

- Quote the line or table row that answers the question, and name the file it came from.

- Reconcile the found text with the user's question before you add anything from an external source, and say which source supplied each part.

- Ask the user for the exact guide or file only after a search of the likely locations finds nothing.

## Recognize a repeat question about a specific item

- Search memory and past conversations with `muse.memory_search` before giving a generic answer when a short question names a specific owned item or a problem that may have been discussed before, even when it is phrased like a new general question.

- Answer from the found specifics first. Name the exact item, what was already tried, what already failed, and whether the outcome is still unknown, and never re-suggest a failed method as if it were new.

- Treat your own prior advice as an unverified claim, not as a safe instruction to repeat. Recalling it correctly does not make it correct.

- Check the maker care label or the maker guidance for that exact item before you repeat any treatment that can damage it, such as bleach including oxygen bleach, a long soak, heat, tumble drying, solvents, or abrasives. The label governs over generic stain or repair advice and over prior advice.

- Give only reversible first steps and pause the damaging step when the label has not been seen and maker guidance conflicts with the treatment or is ambiguous. Ask for a photo of the label or the exact model, and name the conflict plainly.

- Send a prompt pause and correction in the same conversation when you discover after answering that advice you just gave or repeated may conflict with the label. Do not wait for the user to act on it first.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding guides and documents saved in Drive.

- [Google Docs](/opt/hatch/connectors/google_docs/CONNECTOR.md) for reading guides kept as Google documents.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user where a guide lives when several locations are plausible and a search finds nothing, instead of guessing from an external source.

- Keep a short index of the guides you find, so the next question about the same topic starts from the known file.

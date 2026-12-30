# Parse Helper Output Defensively

## Separate the streams before you parse

- Capture standard output and standard error into separate channels when you run a helper, and never merge them into one stream for parsing.

- Treat standard error as diagnostics only, and never feed it to a JSON parser.

- Log the warning text for later review instead of discarding it, so a soft alert stays visible while the parse stays clean.

## Extract JSON from mixed output

- Find the first JSON value in the output and parse only that value, and skip any leading or trailing warning lines around it.

- Use a decoder that can read one JSON value from a longer string and report where that value ends, instead of a strict whole string parse that fails on extra text.

- Treat a parse failure as an unknown result, and retry the read or report the failure plainly instead of acting on a partial value.

## Match status phrases exactly

- Match a stop or alert condition on the exact phrase the helper defines for that state, and never on a shorter word or substring that also appears inside a warning.

- Test the match against both the warning text and the real stop text before you ship it, and confirm the warning does not trip it while the real stop does.

- Keep the exact phrase in one shared place that every helper copy reads, so a fix in one copy cannot drift from the others.

## Check the request shape when a field is missing

- Treat a missing field as a suspect request first, and check the field list, endpoint, and parameters you sent before you conclude the source has no data.

- Compare your query with a working query that returns the field, such as the automation's own read, and copy its requested fields exactly.

- Never report a source as unreliable or a value as absent from a response that never asked for that field, and say plainly that the field was not requested.

- Fix the manual helper to request the same fields as the working path, and verify it live against a known value.

## Test the parser against both cases

- Run the parser once with a warning present and once with the real stop present, and record both results before you call the fix done.

- Apply the same fix to every copy of the parser in the same change, and name each copy you patched so a later reader can check none was missed.

- Re-check the parser when the helper adds a new warning, because a new warning line can break a parse that passed before.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer a helper that writes JSON to standard output and warnings to standard error, and ask for that split when you own the helper.

- Prefer a structured status field in the JSON itself over matching phrases in free text, when the helper can provide one.

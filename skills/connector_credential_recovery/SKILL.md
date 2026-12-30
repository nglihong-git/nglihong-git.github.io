# Recover or Securely Take In a Connector Credential

## Diagnose before reconnecting

- Reproduce the rejection with a harmless connector read and record the exact error, the host and the time.

- Check the provider portal for the key status, expiry, quota and recent error counts before changing anything.

- Separate a dead provider key from a stale stored copy. A valid portal key with a rejected stored copy points to replacement, not to a new key.

- Confirm the request carried the credential and that the host, scheme and placement still match the connector doc.

## Replace a locked credential

- Call `credentials.request_api_access` with the saved details and `"reconnect": true` when the connector doc allows a reconnect.

- Treat a card that only says Added and offers no edit field as view only. Do not send the user back to that same card again.

- Give the user the remove then re-add path early. Ask them to disconnect or remove the connector in Settings, then open the fresh add link.

- Keep the fallback plan running while the credential is replaced, so the dependent job still produces a result.

## Verify the fix live

- Run the same harmless read again after the re-add and check the returned fields, not only a success message.

- Report the before and after values from the live read, such as drive time, route length or record count.

- Log the connector name, the failure time, the portal check result and the verification result in the project build log.

- Stop after one failed re-add and report the blocker plainly instead of looping the same card.

## Take in a new credential securely

- Check the secure intake routes before asking for any password or key. Cover a vault card for browser sign-in, the registered API access flow for a script or connector, a provider token or OAuth grant, and a dedicated secondary account invited from the main account with a generated password.

- State up front when a script cannot read a vault saved login back. A vault card that only serves the browser does not finish a script login, and presenting it as if it does forces a second ask.

- Never make a raw password in chat the first or locked route. Offer the secure routes first, name what each one can and cannot reach, and let the user choose before any credential moves.

- Prefer a dedicated secondary account when the service supports invites or shared homes and the main account credential would otherwise have to be handed to a script. Generate its password through the secure flow, verify the invite landed, and test control from that account.

- Test credential placement and account variants before blaming the user copy of a password. A web sign-in that works with the saved login while an API login rejects the same password points at the API route, account type, or placement, not at a mistyped password.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Switch the dependent job to a second provider only after the user approves the cost and setup, and keep the original fallback until the new route verifies live.

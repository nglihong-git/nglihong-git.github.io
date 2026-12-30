# Site Login Workarounds

## Sign in in the standard order

- Reuse a live session first when one holds, then use saved-login autofill, then use an auto-retrieved email or SMS code when a code step appears.

- Never use manual sign-in as a step in that order and never ask the user to sign in on their own.

- Use the mobile phone login route with the saved password when an email and password sign-in fails with a generic error and the site offers a phone login.

- Treat a persisted session as the goal, because a site that recognizes it can skip the code challenge entirely and the run then needs zero approvals.

## Fetch the code without asking

- Check the user standing approvals in memory before asking for a login code.

- Search connected Gmail for the sender's newest message when a site sends an email code. Read only the code, enter it in the waiting field and continue.

- Never ask the user for a code their standing approvals already cover.

- Mark every code email generated during a sign-in attempt you ran as read and move it to Trash once that run resolves.

## Use one email code per sign-in attempt

- Use only one email verification code per sign-in attempt on any site.

- Stop the sign-in attempt when that code expires, is rejected, or is reported already used.

- Do not use the site resend control in that attempt, and do not fetch or enter a second code in the same attempt.

## Get past bot walls cheaply

- Switch to or refresh the residential egress route first on any bot wall, silent block, or blank page, before other retries.

- Start a fresh browser session when a challenge loops on the same page.

- Stop hammering a sign-in that rejects even manual entry. Wait out the cooldown or the block window, then retry once with a fresh session instead of burning more attempts.

- Read a challenge widget stuck on Verifying as a failed risk score, not a missed click.

- Never offer a browser takeover sign-in as the fallback for a blocked login.

## Look for the site's own fallback sign-in route

- Look for the site's own alternative sign-in route on the page itself when the primary sign-in or verification step stays blocked.

- Check for links such as Sign in with email, Email me a sign-in link, Sign in with a code, magic link, or a phone login option, and open the one the site offers.

- Grab the link or code from the inbox yourself and use it, instead of waiting for the user to suggest the route.

- Try that route before hammering the same blocked step again, before a fresh browser environment, and before reporting the block as final.

- Report the block plainly when the fallback route cannot be used, such as a protected link you cannot pass or a portal with no code box, and stop instead of looping the wall.

## Confirm the identifier before committing it

- Use the identifier the user has already chosen for similar accounts, and do not substitute a more convenient inbox just because its codes are easier to retrieve unattended. An established preference beats unattended convenience.

- Confirm the choice before submitting when two identifiers are plausible and no established preference covers this service. Name the tradeoff in that confirmation, covering whether the identifier can be changed later and how its codes will be retrieved, instead of explaining the choice after a code is already sent.

- Treat a conditional instruction about an account identifier as check first, not act first. When the user asks whether an email, phone, or username can be changed later and names a fallback if it cannot, verify changeability from the service terms, help pages, or settings before submitting either identifier.

- Hold the signup or sign-in submission while that check runs, because sending a code to the fallback address can start an account on an inbox the user did not choose and may not be able to move.

- Prefer an identifier whose inbox or device you can already read when changeability is unconfirmed and the user has not already chosen another identifier for similar accounts, and name that reason, because a code sent to an unreadable inbox forces the user to paste it and breaks unattended sign-in.

- Pause and read the live browser or task state when a correction lands seconds after an earlier instruction, before you claim the correction is applied. A sent update is not proof the running task received it before acting.

- Report exactly what already happened when the earlier instruction won the race, such as a code already sent to the fallback address, and say whether anything is locked in yet. A code sent is not an account created when the trial or account starts only on code entry.

- Offer the clean restart on the chosen identifier when nothing is locked in, instead of asking the user to paste a code from an inbox they did not choose to use. Ask for that code only when they pick that route.

## Check the trial terms before signup

- Read the trial and free tier terms before recommending or installing the service. Check the usage cap per period, what counts against it, when it resets, which features stay excluded, and when the trial ends.

- Report a cap that normal use can hit before the user hits it, and say plainly when the cap is unpublished or unknown instead of implying a trial means unlimited use.

- Verify the entitlement in the account after signup, such as the plan name, remaining quota, and expiry shown there. A completed signup does not prove the trial activated or that its quota is available.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for reading the site emailed login codes.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer the password or passkey route when a site keeps rejecting codes. A different credential path often bypasses the friction entirely.

- Retry with a fresh browser, a refreshed residential route, or a later run when every automated route fails, and report the block plainly.

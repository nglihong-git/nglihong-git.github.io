# Confirm Payment Target

## Separate what the source shows from what context suggests

- List the fields the photo, message, or page actually shows before you name a target, such as a zone, amount, address, or session time.

- Treat a vehicle, plate, account, device, or person that only comes from surrounding context as unconfirmed, even when that context is recent and detailed.

- Check whether more than one candidate target is live in the same window, such as an owned vehicle and a rental, two accounts, or two devices at one address.

- Stop before building payment choices when the source does not identify which candidate the payment belongs to.

## Ask without embedding the guess

- Ask which candidate the payment is for, and name the candidates neutrally when the user needs them to answer.

- Keep an unconfirmed candidate out of choice labels that commit money, because a tap on a duration or amount then reads as confirming the guessed target too.

- Combine the target question with duration or amount only after the user names the target, or make the target itself the choice.

- Restate the confirmed target with the place, amount, and start time that apply before paying, so a mismatch is visible before money moves.

## Recheck a stale choice before paying

- Compare the current time with the session end whenever a payment or extension choice is tapped later than it was offered.

- Recheck location, session state, and whether the target is still in place when the original session has expired or the user appears to have moved.

- Ask again before paying when the recheck contradicts the tapped choice, and say plainly that nothing has been paid yet.

- Start a new session only on a fresh confirmation, never as a silent extension of an expired one.

## Verify the paid session field by field

- Read the account page after payment and match target, start, end, and amount against what was requested.

- Name any requested field the account page does not show as unverified, instead of reporting the whole payment as verified.

- Report that you did not pay again when the user paid through another route and you only checked the session.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Read the saved vehicles, accounts, or devices on the payment account itself before asking, when signing in is already possible, because the account list narrows the candidates without guessing.

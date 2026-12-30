# Outbound Phone Calls

## Check the route before you dial

- Verify the posted opening hours in the business timezone before you dial.

- Confirm the number and the branch or menu phrase for the question you need answered.

- Check the recorded outcome of earlier calls to that business today before you dial again.

- Do not treat a count of earlier calls as proof that another call is allowed, because a per business cap threshold is not published in advance.

- Do not promise a call time that a background run would have to deliver.

## Use the phone route, never a background run

- Never start a call from a cron job or a background scheduled job.

- Start every new immediate business call with `phone.begin_call`.

- For a scheduled call, start with `phone.begin_call` using `for_scheduled=true` and check the confirmed slot with `phone.schedule_call` before offering callers.

- For an immediate call that will run after the user leaves, pre-approve it first through `permissions.preapprove` for connector `phone` and method `call.place` with a binding for `to` and `counterparty`.

- Share only the details the call needs and keep personal details out of a general question.

## Work a busy line or a cap without repeating it

- Stop after the automated system says all agents are busy and do not redial at once.

- Record the date, the time, the business and the outcome in the run record.

- Treat a daily per business cap refusal as the end of calling for that day.

- Do not repeat a menu phrase that already routed to the wrong kind of answer.

- Try a different route first on the next attempt when the first route gave the wrong kind of answer.

## Report the outcome once

- Report what the system said and what question stayed unanswered.

- State the next eligible time plainly, including the opening time and any cap window.

- Keep the retry request in the same thread so the next live turn starts from the recorded outcome.

## If the business refuses to talk to the caller (user standing rule, 2026-11-05)

- The user wants to be connected into the call immediately when a business refuses the representative caller or insists on the account holder (the insurer refusal pattern). They are briefed on what happened, introduced, and handed the conversation.

- A live connection cannot be added once a call is underway, so arm every call at setup: set the connection condition (refusal or account holder demand) together with their contact number <your-phone> on `phone.place_call`, every time, without asking again.

- If a call ever goes out unarmed and gets refused, do not stall: end the call, report the refusal to them at once, and offer a fresh call with the connection armed from the start.

## How the caller introduces itself (user standing rule, 2026-11-05)

- Never say "on behalf of" anywhere in the call. Never volunteer or introduce a caller name; open by stating what help is needed.

- When the business asks for the account holder name, or asks the caller its name, the brief directs the caller to give the user's name, <account-holder-name>.

- Exception (user, 2026-11-06): when the account or bill belongs to their spouse, the name given is the spouse name printed on the statement, never a nickname with businesses.

- If the business directly asks whether it is speaking with the account holder himself, treat that as a refusal trigger: the connection rule above fires and the user joins the call.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Check the official FAQ or status page first when the question may already have a published answer.

- Prepare the exact question and the fallback phrase before the live turn so one call can cover the question.

- Use email or a web form when the call route is closed and the question does not need a live answer.

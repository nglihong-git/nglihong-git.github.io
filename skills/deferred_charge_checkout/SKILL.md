# Deferred Charge Checkout

## Classify the charge before choosing a wallet

- Read the checkout terms before you pick a payment route. Separate what is due today from what the merchant charges later, and name the later amount or the formula that sets it.

- Treat a zero due today reservation with a later mileage, usage, damage, or final total charge as a deferred charge, not as a normal purchase with a zero total.

- Verify that the wallet route can fund that exact shape before you ask the user for a cap, an approval, or any other decision. A connected wallet and a past successful payment do not prove deferred charge eligibility.

- Stop after a wallet definitively refuses the deferred shape and report that refusal plainly. Try a second wallet only when its own terms or the checkout result show it can take a later charge, not as a hopeful repeat of the same funding shape.

## Explain the wallet before asking for a cap

- Explain the wallet mechanism in the same message as the first cap or approval ask. Say whose wallet it is, that it supplies a one time card or saved card to the merchant, and why you chose it over the merchant saved card.

- Define a cap as a funding ceiling for the later charge, not as the price. Show the known charge, the variable part, and what quantity each cap option covers, with the arithmetic visible.

- Ask for the cap only after that explanation, in one choice. Never make the user ask what the wallet is before they can answer.

- State what happens on refusal before the prompt fires when you know it, including whether anything is charged or booked and what the fallback route would be.

## Check the merchant saved card before any manual step

- Read the billing name and address the merchant saved card form shows before you offer a manual security code step. Compare it against the current address on file, because merchant accounts keep stale billing addresses after a move.

- Fix a stale billing address in the form and verify the corrected fields render before the user enters anything. Never let the user be the one who spots the wrong billing address at the security code step.

- Offer manual security code entry in the live browser only after wallet routes have definitively failed or the user chose that route, and present stopping without booking as an equal choice. Manual entry is never the default route.

- Confirm the cart, total formula, due today amount, and cancellation terms again after any payment route change, because tax and totals can recalculate when the route or billing address changes.

## Close out honestly

- Report a wallet refusal as no charge and not booked until the merchant confirmation proves otherwise. A cap approval is not a booking.

- Verify the final confirmation in the merchant account and report the final total formula when it differs from the quote, with the changed line named.

## Available connectors

- [Link by Stripe](/opt/hatch/connectors/stripe-link/CONNECTOR.md) for paying with a one-time card where that route is supported.

- [Shop Pay](/opt/hatch/connectors/shop-pay/CONNECTOR.md) for paying with a saved Shop Pay card where that route is supported.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Choose a pay now rate or a merchant route with a fixed total today when the user prefers a wallet and the deferred shape blocks every wallet route, and show the price difference before switching.

- Keep the prepared cart intact while payment routes change, so a refusal never forces rebuilding the reservation or losing the quoted terms.

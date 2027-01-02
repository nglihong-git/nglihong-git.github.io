# Money Math Verification

## Rebuild from the source prices first

- Start from the prices the user supplied or the provider quoted, and treat those figures as the ground truth for every derived figure.

- Discard every earlier derived total when the user corrects an input, and recompute from the corrected inputs before answering again.

- Check a live price in the app or on the provider site when the user gives a price from memory, and name the source and the date of the check.

- Keep the undiscounted price, the bundle or discounted price, and any promotional or win-back price on separate lines, and never merge them into one figure.

- Show each subtraction in plain arithmetic, such as the bundle price minus the win-back price, so the saving can be checked line by line.

## Never layer a discount onto a discounted price

- Treat a price already described as discounted, bundled, or promotional as a final price, and do not apply a percentage discount to it.

- Apply a percentage discount only to a clearly undiscounted list price, and name that list price beside the result.

- Divide a term price by its months to get the per month equivalent, and show both the term total and the per month figure.

- Compare offers on the same term length and the same included features, and say plainly when two offers cover different terms.

- Label a figure as unpublished when the provider does not publish it, and do not infer it from marketing words.

## Never call an app free from its store label

- Treat a store download label as a download price only, and check the in-app subscription price before calling an app free or zero cost.

- Read the subscription terms inside the app or on the provider site for the monthly price, the term price, and any introductory or win-back price.

- Present the monthly price, the term price, and the win-back price as three separate lines, with the first term and the renewal term named.

- Say which price applies after the first term ends, and do not carry a first term price forward as the ongoing price.

## State excluded charges before any verdict

- Treat a headline price as incomplete until its exclusions are named. Before any verdict, ranking, or saving claim, state whether the price excludes fees, taxes, and one time activation or setup charges, and give an estimated all-in total beside the headline.

- Apply this to every price comparison, not only to reward math. A plan quoted as a round monthly figure plus tax can still exclude line fees and a first invoice activation charge, and repeating the headline in later verdicts does not make it the price paid.

- Label the all-in figure as an estimate when the exact fees land only on the first invoice, and say what would confirm it. Never present the headline as exact because a competing offer prices its fees in.

## Price the full cost to collect a reward

- Use the reward amount for the exact category, plan, or tier the user would buy, never the headline up to amount, and name the category beside the figure.

- Build the all-in monthly cost before any net figure, using the exclusions named above plus price conditions such as autopay or paperless billing and mandated surcharges for the user's location.

- Price the full holding period needed to collect, including the stated posting window and one extra billing cycle when posting can drag past it, because cancelling before the reward posts can void it.

- Name the reward form beside the net, such as eGift credit, points, or cash, with its expiry or spending limits, and never present restricted credit as cash.

- Show a range and label the unverified inputs when a fee, tax, or activation charge is not confirmed at checkout, instead of a single precise net.

- Present the gross reward and say the net is not yet priced when the all-in cost or holding period is unknown. Do not give a rosy net range from the base price alone.

## Verify eligibility and count the requested quantity

- Check the eligibility conditions that can zero or reduce a headline amount in the provider terms before you include it in a total or ranking, such as the port source, a remaining device balance to pay off, new customer status, trade-in tier and condition, and any storage cap on a free device credit.

- Keep an unchecked headline amount out of the total and out of any claim that a route wins, and label it unconfirmed until the terms show the user qualifies for that exact amount.

- Count the exact quantity the user asked for in every row, such as lines, devices, protection per device, and connection charges per device, and name those counts in the row so a two line total with one device cannot pass as a two device total.

- Price the dependency and exit terms the user named, such as a surcharge when a bundled service is dropped, credits stopping and the remaining balance coming due on early exit, and any chargeback window, and show that scenario as its own total.

- Quote the exact trade-in tier for the actual device condition, or show a range, and never count the full up to amount for a damaged or unverified device.

## Inventory expected charges before calling a total complete

- List every charge the activity should produce before you total what has posted, by actor, leg, and charge type. Two vehicles making the same round trip should produce two sets of tolls, and a zone entry charge is its own expected line beside the road tolls.

- Present posted, pending expected, and possible fallback charges as separate labeled lines, with a best case and worst case total when a pending charge can land at two different rates or through a slower billing route.

- Never call a set complete or an attribution solved from timing, rate class, or a plausible story while an expected leg is still missing. Name the missing leg and the posting lag that explains it.

- Attribute a charge to a vehicle, account, or person only from a field that names it, such as a plate, tag, or account line. When the record shows no such field and more than one actor made the same trip, say the split is unresolved and give the range each attribution implies.

- Ask which actors made which trips and which carried a tag, card, or account link before splitting a shared charge set, because one missing actor fact flips the whole attribution.

- Retract the earlier total explicitly when a later posting or a corrected actor fact changes the set, and restate posted plus pending instead of adding a quiet correction under the old figure.

## Check the arithmetic before presenting it

- Add the parts and compare the sum with the total, and fix a mismatch before presenting either figure.

- Recompute a saving as the higher price minus the lower price, and check that the saving plus the lower price equals the higher price.

- Round only at the end, and keep the unrounded inputs visible when a rounded figure could change the comparison.

- State the inputs you used beside the result, so the user can spot a wrong input in one pass.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for the exact prices they saw, including the term and any win-back offer, when the provider lists more than one price for the same plan.

- Offer the three price lines side by side in the reply when the user is choosing between plans, so the comparison stays visible in one place.

- Rebuild the comparison from the user's own numbers first when the user corrects a figure, and show the corrected lines before any recommendation.

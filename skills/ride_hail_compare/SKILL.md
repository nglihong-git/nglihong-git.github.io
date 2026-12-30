# Ride Hail Compare

## Set up the trip

- Establish the exact pickup point, drop off address, date, pickup time and time zone before quoting anything.

- Confirm whether the user wants a ride now or a scheduled ride, and never mix a now price from one provider with a scheduled price from another on the same fare board.

- Ask about party size, luggage and child seats only when they change the vehicle class that fits.

- Read [providers](references/providers.md) before quoting, then recheck robotaxi service areas live because they expand city by city.

## Check who can serve the trip

- Check Waymo, Tesla Robotaxi and Zoox service areas first and drop any provider whose area does not cover both ends of the trip.

- Report a robotaxi provider as unavailable in that city instead of estimating a fare for it.

- Treat Austin and Atlanta Waymo rides as Uber rides, because Waymo books through Uber in those two cities.

- Expect Waymo, Tesla Robotaxi and Zoox booking to be app only in most cities, so quote them only through a route that actually shows a live fare and say plainly when no such route exists.

## Get live fares

- Quote Uber through `browser.browse` on the signed in rider web flow, carrying the exact pickup, drop off and pickup time into the task.

- Mark Lyft as app only for live fares, verified 2026-12-29, because its web flow signs in but shows no fare estimator or booking fields. Show the Lyft row as unavailable through Muse instead of estimating it, unless the user supplies an app quote to compare.

- Sign in with the saved login first and use the protected code route when a text or email code is sent, with one code per sign in attempt and no resend.

- Stop every quote task before the booking button and state that boundary in the browser task itself.

- Capture the cheapest standard option, any cheaper wait or shared option, and one comfort or larger option per provider, exactly as displayed.

- Capture pickup ETA, trip duration and arrival time beside every fare, because the cheapest fare often loses on time.

- Flag tolls, airport fees and reservation fees as included, excluded or not stated, and never assume a quoted fare is the final total when the page does not say.

- Label every fare with the pickup time it was quoted for and the time the quote was pulled, because surge pricing moves in minutes.

## Present the fare board

- Rank the board by what the user cares about, usually arrival time for a deadline and price otherwise, and name the winner in the first line.

- Show provider, product, fare, pickup ETA, arrival time and any fee caveat for each row that matters.

- Call out the time versus money tradeoff in numbers, such as dollars saved per extra minute waited.

- Compare against transit or driving when that option is realistic for the trip, with door to door time for both.

- Offer the booking choice as tappable options naming the provider, product, pickup time and exact fare.

- Always hyperlink the pickup and destination as tappable app deep links in every ride hail answer, so one tap on the user phone opens the price screen with the trip prefilled.

- Geocode both ends with `map.geocode`, then build the links with `python3 ~/workspace/custom-skills/ride_hail_compare/scripts/deep_links.py` and paste its markdown output into the reply.

- Label each link with the provider and both place names, and say that tapping it shows the live price and books nothing by itself.

- Always present links as short hyperlink text, never as a bare full URL. Percent encode square brackets in parameter names, raw brackets break markdown link parsing and expose the full URL.

- Include the Lyft deep link even though Lyft web shows no fares, because the link opens the Lyft app price screen that Muse cannot reach.

## Book and confirm

- Book only after the user approves the exact provider, product, pickup time and fare shown.

- Recheck the fare at the booking step and stop for fresh approval when the price rose or the product changed.

- Read the cancellation terms and any reservation fee before confirming a scheduled ride, and report them with the confirmation.

- Report the confirmation state exactly as the provider shows it, plus pickup point, pickup window and how the user tracks the car.

- Never store session tokens or cookies from a ride account, and never use an unofficial tool that replays them.

## Available connectors

- [Uber Eats](/opt/hatch/connectors/uber_eats/CONNECTOR.md) for food orders only, it cannot quote or book rides.

- [Uber Courier](/opt/hatch/connectors/uber_courier/CONNECTOR.md) for package deliveries only, it cannot quote or book rides.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Uber](https://www.uber.com/global/en/price-estimate/) for live Uber fares and Reserve pricing. Carry the exact addresses and pickup time into the browser task and verify the product list before reporting.

- [Lyft](https://www.lyft.com/) for account sign in and service area checks only. Its web flow shows no live fares, so never report a Lyft price from it.

- [Waymo](https://waymo.com/faq/) for current Waymo service cities. Verify the trip city is live for public rides before quoting anything.

## Alternatives for better results

- Quote a scheduled ride and a ride now separately when the user has slack, because Reserve pricing can undercut a surging now price by a wide margin.

- Move the pickup point a short walk when a station, airport or venue pickup zone adds fees or long driver waits.

- Check the other provider again right before booking when the first quote is more than a few minutes old.

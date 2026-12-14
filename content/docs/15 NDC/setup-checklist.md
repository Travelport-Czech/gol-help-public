---
title: Setup checklist
order: 2
---
# NDC setup checklist

<!-- tags: NDC, Travelport, JSON API, setup, checklist, onboarding -->

1. **Tell us you are interested.** Use the **Support** button and include your agency name. We confirm the next steps with you.
2. **Check availability on your PCC.** Review your NDC arrangements in MyTravelport, or ask your local Travelport partner. This shows which airlines you can get.
3. **Request the JSON API runtime user from Travelport.** Do this through your Travelport account manager (or, in an operator market, through your operator). See [Travelport JSON API credentials](/portal/ndc/json-api). A charge for the JSON connection may apply under your Travelport contract.
4. **Send us the credentials** through the secure channel agreed with support. Never send credentials in an ordinary e-mail.
5. **We configure NDC for you.** See below.
6. **Check the results.** Search routes of the airlines you expect — NDC offers appear next to your standard fares.

## What we configure for you

You do not set these up yourself:

- the connector **Air Ticket TP JSON API** and your credentials on the agency,
- the agency **contact phone and e-mail** (required — some airlines fail without them),
- **Merge with uAPI results**, if NDC and standard GDS results should be shown together,
- the JSON API connector for each dealer that should sell NDC,
- the **Travelfusion carrier list**, to avoid duplicate offers ([details](/portal/ndc/travelfusion-carriers)).

## Verification

Search a route flown by an NDC airline enabled for your PCC — its NDC offers appear in the results.

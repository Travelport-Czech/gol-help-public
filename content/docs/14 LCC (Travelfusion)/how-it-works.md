---
title: How LCC works
order: 1
---
# How LCC works in GOL IBE

<!-- tags: LCC, Travelfusion, connector, overview, low cost -->

| Topic | What to know |
|-------|--------------|
| **Connector** | LCC content is the connector **Travelfusion tickets**. It is separate from the GDS connectors (Air Ticket Galileo, Galileo uAPI) and from Travelport NDC (Air Ticket TP JSON API). |
| **Standalone solution** | Travelfusion content is a standalone integration, not part of Travelport's Airline Content Hub. Its setup, commercial terms and airline approvals are handled separately. |
| **Licence** | You can use **our Travelfusion licence** (we provide it) or **your own Travelfusion licence** — see [Licence options](/portal/lcc/licence). |
| **Funding** | Bookings are paid from a **prepaid deposit (wallet)** under our Travelfusion licence, or under your own Travelfusion agreement. |
| **Ticketing** | An LCC booking is **ticketed immediately** — there is no "hold now, ticket later". |
| **After booking** | The airline manages the reservation directly and sends its own e-mails to the passenger. |
| **Pricing** | Fares are usually a few dollars higher than on the airline's own website — you pay for booking inside your own flow. |

## What the customer sees

LCC fares appear in the search results on your front-end next to GDS and NDC fares, in the same flow, with your service fee added.

## Try before you commit

The setup can run first in an **informational mode**: LCC search results are shown, but nothing can be booked or ticketed. Use it to see which airlines and routes are available before full activation.

Next: [Setup checklist](/portal/lcc/setup-checklist).

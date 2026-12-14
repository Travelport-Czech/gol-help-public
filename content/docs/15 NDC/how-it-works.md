---
title: How NDC works
order: 1
---
# How NDC works in GOL IBE

<!-- tags: NDC, Travelport, connector, overview, JSON API -->

| Topic | What to know |
|-------|--------------|
| **Connector** | Travelport NDC content is the connector **Air Ticket TP JSON API**. It is separate from the GDS connectors (Air Ticket Galileo, Galileo uAPI) and from Travelfusion. |
| **Connection** | GOL IBE connects to Travelport through a **JSON API runtime user** tied to your ticketing PCC. You request it from Travelport; we configure it in GOL IBE. |
| **Where the offers appear** | NDC offers appear in the same search results as your standard GDS content. Customers use the same search and booking flow. |
| **Airlines** | Which airlines you get depends on your **market**, your **PCC** and which airlines have enabled NDC through Travelport. Typical examples are Lufthansa Group, Singapore Airlines, Emirates and Qantas; the list differs from country to country. |
| **Combination of sources** | GOL IBE can combine several NDC connection types, so you can keep selling NDC content for airlines that are not available through Travelport (for example NDC via Travelfusion). |
| **Account codes** | Fares that use Travelport account codes can be handled; the codes are configured per airline. Each carrier should be tested. |

## Availability is checked first

NDC through Travelport is not automatic for every agency. Before anything is activated, availability on your PCC is checked — in MyTravelport, or with your local Travelport partner. If you are interested, contact support through the **Support** button with your agency name; we confirm the next steps with you.

## What changes for your customers

Nothing in the flow. Once NDC is activated, offers from the enabled airlines simply appear in the search results. No change is needed for your dealers' websites beyond what we configure.

Next: [Setup checklist](/portal/ndc/setup-checklist).

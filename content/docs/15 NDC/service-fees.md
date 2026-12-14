---
title: Service fees for NDC
order: 5
---
# Service fees for NDC

<!-- tags: NDC, service fee, booking fee, transaction fee, charge, markup -->

Service fees are charges added on top of the ticket price. You configure them under **Prices → Service fees – agency** (or **Service fees – dealers** for dealer-specific fees). NDC offers are covered by the same service fee rules as your other air content.

## How to add a service fee

1. Log into the GOL IBE admin console.
2. Go to **Prices → Service fees – agency**.
3. A default fee is already present — you can modify it or click **Add service fee** to create a new rule.
4. Specify the criteria for your rule:
   - **Carrier** — leave blank for all carriers, or select a specific one
   - **Connector** — **Air Ticket Galileo** covers both GDS content and NDC via GDS (NDC)
   - **Origin / Destination** — without restrictions, or specify by IATA code, destination type, or country
   - **Type** — OW (one way), RT (return), or both
   - **Cabin class**
5. Set the fee amount:
   - **Fixed fee** — a fixed amount in your currency
   - **Fixed fee + % fee** — combination of fixed amount and percentage
6. Click **Save**.

## Default service fee

A default service fee is set up automatically in each GOL IBE account. It applies to all clients without restriction. Modify it by clicking **Edit** and setting the fee type and amount.

See also [Service fees](/portal/prices/service-fees).

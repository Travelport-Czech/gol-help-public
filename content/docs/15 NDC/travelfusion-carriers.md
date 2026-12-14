---
title: NDC and Travelfusion — avoiding duplicates
order: 4
---
# NDC and Travelfusion — avoiding duplicates

<!-- tags: NDC, Travelfusion, carriers, duplicates, Travelport, airlines -->

Some airlines' NDC content can be reached in two ways: through **Travelport NDC** and through **Travelfusion**. If both are on for the same airline, customers get **duplicate offers**.

## The rule

- If an airline's NDC content comes to you through **Travelport**, that airline is **deactivated in the Travelfusion connector**.
- Airlines that are **not** available through Travelport stay **active in Travelfusion**, so you do not lose offers that Travelport does not provide.

## Why

- Selling through Travelport is preferred.
- You avoid duplicate results.
- Searches are lighter and faster.

## How it is done

We do this for you when NDC is activated:

1. We check which NDC airlines are enabled for your PCC at Travelport.
2. We **deactivate** (not delete) these airlines in Travelfusion for your agency.
3. We leave the airlines that Travelport does not offer.

Deactivated carriers can be switched on again at any time.

## When to contact us

Ask support to review the carrier list if:

- Travelport enables a new NDC airline for your PCC,
- you see the same flight twice,
- an airline you expect is missing in the results.

See also [LCC (Travelfusion)](/portal/lcc).

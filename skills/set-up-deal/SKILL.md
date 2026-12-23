---
name: set-up-deal
description: >-
  Scope and create a deal in Equativ Maestro: resolve targeting, estimate
  available inventory and price, then create the deal after approval. Use when
  the user wants to create, plan or size a deal.
---

# Set up a deal

## 1. Gather the brief

Required to create a deal:

- company
- name
- pricing model: variable floor, fixed price or custom floor
- price and currency
- at least one buyer or DSP
- whether it starts active or paused

Also ask about dates, countries, device and inventory types, formats, audience and budget when they matter to the brief. Programmatic guaranteed deals cannot be created with these tools.

## 2. Resolve names to IDs

- Company: `get-user-companies`
- Buyer: `search-buyers`, or `search-dsps` to target a DSP. Use one or the other. Some DSPs accept only one buyer seat per deal: check `isMultiBuyerDealForbidden` in `search-dsps`.
- Geography: `search-countries`, `search-regions`, `search-states`, `search-cities`, `search-dmas`
- Inventory: `search-platforms`, `search-inventory-types`, `search-impression-types`, `search-publishers`
- CTV: `search-ctv-channels`, `search-ctv-networks`, `search-ctv-distributors`, `search-ctv-categories`
- Audience and context: `search-audience-segments`, `search-semantic-segments`

If a name has several matches, let the user choose.

## 3. Estimate before creating

Run `get-deal-inventoryinsights` with the same targeting. It returns open-auction volume over the last 7 days and the median CPM for that company. If volume is very low, or the price is far below the median CPM, say so and suggest what to relax.

## 4. Confirm, then create

Show a summary with the company, buyer, price, dates, targeting (names, not only IDs), estimated volume and starting status. Recommend starting paused if the user has not chosen. Call `create-deal` only after the user approves.

If the user wants a cap, confirm the amounts and pacing (`Even` or `Asap`), then call `create-deal-budget`. Budget amounts are in **cents**.

## 5. Check the result

Read the deal back with `get-deal` and give the user its ID and status. Point out any value that differs from the approved summary.

# DailySpecial — Technical notes

No source in this folder.

## Shape

A single-page web application. The board, the dish, the ticket, and the pass are views over one menu. A showroom switch swaps the restaurant name and the board.

## State

| State | Prototype | Production |
| --- | --- | --- |
| Menu | Sample dishes in the client | A menu record the owner edits |
| Special | A flag on one dish | The same flag, set from the pass |
| Filters | A predicate on the list | The same, over the live menu |
| Ticket | A draft order with a status | An order the pass receives |
| Role | A showroom switch | A signed-in owner or floor account |

## The board as a view

The plate and the list read the same menu. Filters do not copy the menu. Sold out removes a dish from the guest list and leaves it visible on the pass. That split is the whole product: one record, two readings.

## Allergens

In production the allergen and ingredient fields are the source of truth. A chat answer and a phone agent should read the same fields the dish page reads. The demo shows the fields. The integration is the production step.

## Responsive

Plate height is a fraction of the viewport on a phone and a column height on a desktop. The poster word is clamped and then reduced again under a phone width, and it no longer overlaps the restaurant name. The sheet shadow is smaller on a phone so it does not create horizontal overflow. These were specific defects.

## Integrations

- Payments on the ticket
- A kitchen or pass display
- QR on the table and on the listing
- Optional: generated special copy, and pairing suggestions from what is ordered together
- A chat or phone agent that answers from the same allergen fields

## What we would not do

- Put the menu in a PDF “as well” and let the two drift
- Hide allergens behind a tap that looks optional
- Make the owner wait on a developer to change a price

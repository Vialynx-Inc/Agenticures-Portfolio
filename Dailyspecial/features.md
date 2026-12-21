# DailySpecial — Features

## In the prototype

| Feature | What it does |
| --- | --- |
| Board | A featured plate and a sectioned list. |
| Special | A dish marked for today. It leads the board. |
| Filters | One-tap chips. The list updates immediately. |
| Dish | Ingredients, allergens, pairing, add-ons, a way back. |
| Order | Pickup or table. A short ticket. |
| Ticket status | Received, on the pass, ready. |
| Pass | The owner or kitchen view: tickets and the special. |
| Showroom | A second restaurant name and board. |
| Responsive layout | Plate height scales down on a phone so the list is on the same screen. |

## Production additions

| Addition | Why |
| --- | --- |
| Real menu | Dishes, photos, prices, and modifiers from the kitchen. |
| Owner desk | Change a price, mark sold out, push a special, without a deploy. |
| Orders | Real tickets to the pass, with table or pickup and a payment step. |
| Allergen accuracy | A source of truth the chat and the phone agent can both read. |
| QR | A code on the table that opens this board, not a third-party page. |
| Copy help | Optional: generate today’s special description, or suggest a pairing from what is popular. |

## Business reading

DailySpecial is the demo that makes “I can update this myself” concrete. The guest side is the beautiful menu. The pass is the proof that the owner is not waiting on a developer to change a price. The allergen path is the bridge to a chat or a phone agent later: the same facts, answered out loud.

## Developer reading

The board is a view over a menu. Filters are a predicate. The special is a flag. The ticket is a draft order. Production replaces the sample menu with a content record the owner edits, and replaces the draft with an order service the pass reads. The plate stays a view.

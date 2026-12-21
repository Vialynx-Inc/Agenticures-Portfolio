# LocalLoop — Technical notes

No source in this folder.

## Shape

A single-page web application. Home, trade, profile, booking, and job are routes over one set of sample people. A showroom switch swaps the neighborhood label and the visible set.

## State

| State | Prototype | Production |
| --- | --- | --- |
| People and trades | Sample records in the client | Provider accounts and a directory |
| Search | Client match with a staged delay | A query, with the same “reasons” returned to the card |
| Booking | A local record | A booking service, with a calendar hold |
| Neighborhood | A skin: name, city, wordmark | A tenant or a brand config |

## The film and the stage

Both are layout, not data. The film is a horizontal scroller with snap. The stage is a grid that becomes a stack. The earlier defect — absolute-positioned photos sitting on the title — was a layout bug, fixed by giving each region a cell.

## Map

The prototype can show a list with distance as text. A production version adds a real map beside the list once provider locations are real. The list remains the primary surface on a phone. The map is the primary surface on a wide screen if the client wants it that way.

## Integrations

- Calendar invites on confirm
- Optional SMS reminders
- Payments or deposits per trade
- A provider desk for availability and price
- Optional: a matcher that turns “clogged sink, this week” into a structured job before the query

## What we would not do

- Hide the price until after an account is created
- Make the booking more than three steps
- Ship a layout that only holds at one viewport width

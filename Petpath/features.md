# PetPath — Features

## In the prototype

| Feature | What it does |
| --- | --- |
| Street | A stage with a name in the sky, doors at depth, and a ground. |
| Doors | Trade, name, time, price. Near doors are large. A door that does not fit the pet is quiet. |
| Room | The provider: photos, word, services, price, booking. |
| Pet tag | Flips between pets. Opens a passport. |
| Passport | Notes, allergies, vet. Written once, carried on every booking. |
| Slip | The visit in the hand. Confirm, or clear. |
| Night | The same street after dark. |
| Showroom | A second street and a second set of doors. |
| Responsive layout | Name sized to the sky. Decorations step aside on a phone. Prices stay on the plate. |

## Production additions

| Addition | Why |
| --- | --- |
| Real providers | Accounts, a public room they edit, and a QR for the door. |
| Real pets | A passport stored once, shared with permission on each booking. |
| Availability | A real calendar behind “next.” |
| Reminders | A text the morning of the walk. |
| After the visit | A photo and a note, attached to the pet, visible to the next provider if the owner allows. |
| Matching | “A walker who has sat with anxious rescue dogs,” as a filter on the street. |

## Business reading

PetPath is the demo that gets an emotional reaction and then shows a finished booking. The passport is the retention mechanic: once the pet is in the system, every future booking is shorter. The room is the provider’s storefront.

## Developer reading

The street is a view over a list of providers, with depth derived from the current position. The passport is a record keyed to the pet. The slip is a draft booking. Production replaces the sample doors with accounts and replaces the draft with a booking service. The street metaphor stays.

# PetPath — Technical notes

No source in this folder.

## Shape

A single-page web application. The street is one view. The room is a second view over the same providers. The hand is persistent. A showroom switch swaps the street name and the doors.

## State

| State | Prototype | Production |
| --- | --- | --- |
| Providers | Sample doors in the client | Provider accounts, with a public room |
| Position on the street | An index, sprung | The same, over real results |
| Pet and passport | Local, two sample pets | An account-scoped pet record |
| Slip | A draft visit | A booking, with a calendar hold |
| Night | A class on the stage | Optional, or driven by local time |

## The street as a view

Door position, size, and opacity are derived from depth. The data is a list. The picture is a projection. That split is what lets a production directory keep the street without the street owning the records.

## The passport

Written once. Attached to the pet, not to the booking. A booking references the pet. Production adds consent: which providers can see allergies and vet info, and for how long.

## Responsive

Street-name size is clamped, not set in raw viewport units. Decorative layers are removed under a phone width because they collide with doors. Door meta is single-line with ellipsis. These were specific defects, fixed so the street holds.

## Integrations

- Calendar invites
- Reminder texts
- A provider desk for availability, prices, and photos
- Optional: matching on pet temperament, once owners have said it

## What we would not do

- Ask for the pet’s details on every booking
- Flatten the street into a card list on mobile and call it the same product
- Hide the price on the door

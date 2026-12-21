# PetPath — Design

## Intent

A small street in the afternoon, drawn with flat color and a display face, closer to a picture book than to a map application. Doors are the architecture. The hand at the bottom is the owner. The street name is weather, not a headline.

## Visual language

| Element | Treatment |
| --- | --- |
| Sky | A two-tone gradient. Lilac into pink, then a hard horizon into a pale green. |
| Sun | A flat disc with a hard shadow. Hidden on a phone so it does not cover a door. |
| Street name | A display face, cropped by the sky so it reads as a sign, not a title block. |
| Doors | Colored plates. Photo on top, name and meta below. Near doors large, far doors small. |
| Hand | A fixed slip at the bottom. The tag, the visit, the confirm. |
| Night | The same geometry. The sky and the ground go dark. The name picks up a signal color. |

## Layout

The street is a stage, not a document. Doors are positioned by depth. The hand is fixed. The room, when open, is a panel over the street with a way back.

On a phone the street name is clamped so it stays in the sky. Decorative shapes and the sun step out, because on a narrow screen they land on doors. Door meta is ellipsized so a price does not run out of the plate.

## Motion

Walking is a spring. Doors scale and settle. The tag flip is a read, not just an image swap. Reduced motion keeps the doors tappable and skips the travel.

## Responsive rules

| Width | Behavior |
| --- | --- |
| Phone | Smaller doors, name clamped, decorations hidden, hand inset from the edges. |
| Tablet | Mid-size doors. Name a little larger. |
| Desktop | Full depth. Sun and shapes return to the sky. |

## What we refused

- A list of providers as the home
- Cute illustration that makes the product feel like a children’s app
- A street name set in raw viewport units that covers the first door
- A booking form that asks for the pet’s name every time

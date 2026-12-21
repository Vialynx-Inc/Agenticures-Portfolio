# Tastepan — Design

## Intent

A paper counter, not a storefront template. The reference is tableware and a shop you stand at, not a marketplace grid. Photography is circular and object-like. Type is a serif for names and a plain sans for the working text.

## Visual language

| Element | Treatment |
| --- | --- |
| Ground | A warm paper canvas. Not pure white. |
| Jars | Circular crops, like plates or jar lids seen from above. |
| Type | Serif for product and section names. Sans for labels and the dock. |
| Accent | A single signal color for the current state, used sparingly. |
| Dock | A pill that holds the way around the shop. It does not compete with the jars. |

## Layout

The shop is a stage with three bands: a slim header, the counter, and the dock. The counter is the only place that changes. Opening a jar replaces the ring, it does not push it down a long page.

On a wide screen the ring has room to breathe. On a phone the ring radius pulls in and the jars get smaller, so the gesture still works and nothing is cut off the side of the screen.

## Motion

Turning the ring is the motion that matters. It should feel like a physical object with a little weight, not a carousel that snaps for its own sake. Opening a jar is a short transition. Reduced-motion preferences are respected: the ring can still be used, it just does not animate.

## Responsive rules

| Width | Behavior |
| --- | --- |
| Phone | Smaller jars, tighter ring, dock buttons share the width. Header hides secondary labels. |
| Tablet | Full jars, dock centered. |
| Desktop | Full stage. Secondary labels return. |

## What we refused

- A product grid as the home
- A mega-menu of categories
- Stock photography of people holding jars
- A hero with a headline and three feature cards

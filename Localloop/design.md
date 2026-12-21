# LocalLoop — Design

## Intent

An editorial stage, not a directory. The neighborhood name is set in a display face at a size that fills its column and no more. Photography is staggered, not in a uniform grid. Trades are a film, like a strip of large prints you drag.

## Visual language

| Element | Treatment |
| --- | --- |
| Ground | A paper field with a thin signal-colored spine on the left edge. |
| Display type | A heavy geometric sans, tight tracking, for the neighborhood and the section titles. |
| Working type | A plain sans for search, reasons, and meta. |
| Signal | One yellow used for the spine, the search underline, and small labels. |
| Photos | Full-bleed in their frame. Names sit on a scrim so they stay readable. |

## Layout

On a wide screen the home is a grid. The name, the sentence, and the search occupy the left. Three free people occupy a column on the right. They do not overlap the type.

On a phone the right column becomes a sideways row that scrolls. The name starts below the showroom bar. The film cards keep a fixed shape instead of stretching to the viewport.

## The film

Each trade card is a fixed proportion: shorter on a phone, taller on a desktop, never a stretched banner. The name is sized to fit inside the card. A number sits in the corner. Drag is the gesture. Snap keeps a card from stopping halfway.

## Responsive rules

| Width | Behavior |
| --- | --- |
| Phone | Single column. Photos scroll sideways. Film cards at a phone proportion. Name below the showroom bar. |
| Tablet | Name and search full width. Photos in a row. Film a little wider. |
| Desktop | Two columns. Photos stacked on the right. Film at full card height. |

## What we refused

- A hero with a stock photo and a centered headline
- Category chips as the only way in
- Cards that stretch to fill a wide column and crop faces
- Type set in viewport units that runs off the screen

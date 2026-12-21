# DailySpecial — Design

## Intent

A printed board, updated. Big type for “today,” a plate that is the subject, and a list that behaves like a menu card. Color is food-adjacent without being a stock “restaurant red.” The special is emphasized, not bannered.

## Visual language

| Element | Treatment |
| --- | --- |
| Ground | A warm bone field. |
| Poster word | A large serif “Today,” held back so it is a watermark, not a headline that collides with the name. |
| Restaurant name | A serif at a readable size, under the poster word, not overlapping it. |
| Plate | Full-bleed photo. Name and price on a gradient at the bottom. |
| Chips | Bordered, with a hard offset shadow, like a stamp. On when selected. |
| Sheet | The list sits on a sheet with a border and a small hard shadow. |
| Pass | The same type, denser, for tickets. |

## Layout

On a wide screen the board is two columns: the plate on the left, the list on the right. On a phone it stacks. The plate is intentionally shorter on a phone so the first dishes of the list are visible without a long scroll. This was a specific fix: a plate at most of the viewport pushed the menu off the screen.

The filter row sticks. Chips scroll sideways if they do not fit, and they keep their shadow inside the row.

## Motion

The special can carry a soft emphasis when it is pushed. Opening a dish is a short transition that keeps the plate recognizable. Reduced motion skips the emphasis and keeps the navigation.

## Responsive rules

| Width | Behavior |
| --- | --- |
| Phone | Stacked. Shorter plate. Smaller poster word. Sheet shadow pulled in so it does not spill off the screen. |
| Tablet | Plate and list can sit side by side if the width allows. |
| Desktop | Two columns. Plate fills the column height. Poster word at full size, still behind the name. |

## What we refused

- A thumbnail grid of every dish as the home
- A filter that requires an “apply” button
- A plate so tall on a phone that the menu is a second screen away
- A hero that says “Today” in type large enough to cover the restaurant name

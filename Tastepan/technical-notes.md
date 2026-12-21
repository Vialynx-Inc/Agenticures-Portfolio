# Tastepan — Technical notes

No source in this folder. These are the decisions a production build would inherit.

## Shape

A single-page web application. The counter, the open jar, and the recommendation are views over one catalog. Navigation is a small dock, not a site map.

## State

| State | Prototype | Production |
| --- | --- | --- |
| Catalog | Sample jars in the client | A catalog service, with photography in object storage |
| Current jar | An index on the ring | The same, driven by the catalog |
| Recommendation answers | Held for the session | Saved to an account if the person wants the plan later |
| Sound | A local preference | The same |

## Motion and accessibility

The ring is a gesture. It must remain usable with reduced motion, and the jar in front must be reachable without dragging if dragging is hard. Labels are real text, not text baked into images.

## Responsive

Jar size and ring radius are functions of the viewport. The dock is a flex row that shares width on a phone rather than a fixed pill that overflows. This was a specific fix: a dock sized for a desktop was the main phone defect.

## Integrations a production version would add

- Catalog and inventory
- Accounts
- Checkout and payment
- Optional: a recommendation model behind the same three questions, once rules are not enough

## What we would not do

- Render the ring as a video
- Put the catalog in the page as a hidden table “for SEO” and hide the real interface
- Make the recommendation a chatbot with no structure

The three questions are the product. A chat box is a different product.

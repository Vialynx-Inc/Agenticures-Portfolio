# Tastepan — Features

## In the prototype

| Feature | What it does |
| --- | --- |
| Jar ring | A turnable ring of products. The front jar is the subject. |
| Bays | Categories as places on the counter, not a dropdown. |
| Search | Narrows the ring to matches. |
| Product open | A jar opens into a full view: name, notes, and a way back. |
| Recommendation | A short question flow that ends in a plan. |
| Dock | Persistent navigation that fits a phone. |
| Sound | An optional tick. Off by default for a quiet meeting. |
| Responsive layout | The ring pulls in on a phone. The dock does not overflow. |

## Production additions

| Addition | Why |
| --- | --- |
| Real catalog | Jars come from the client’s products, with photography and stock. |
| Accounts | Saved plans, order history, and a way back to a previous recommendation. |
| Checkout | A real cart and a payment step, kept as short as the recommendation. |
| Inventory | A jar that is out is marked, not silently orderable. |
| Content tools | Staff can add a jar, change a note, or retire a product without a deploy. |
| Analytics | Which bays are turned, which questions are answered, which plans convert. |

## Business reading

Tastepan is a pattern for any brand that sells a considered set of goods and wants the website to feel like the shop. The recommendation is the differentiator: it is advice, and it ends in a plan a person can act on.

## Developer reading

The prototype holds catalog, bay, and recommendation state in the client. A production version replaces that with a catalog service, a recommendation service (rules first, a model later if it earns its place), and an order service. The ring is a view. It does not own the data.

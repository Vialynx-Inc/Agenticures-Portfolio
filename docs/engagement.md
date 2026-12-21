# From prototype to production

What happens after a demo lands well in a meeting.

---

## The prototype’s job

A prototype answers three questions.

1. Does the main job feel right when a person does it?
2. Does the design belong to this product, or could it be any product?
3. Can a non-engineer follow the journey without a guide?

If those are yes, the conversation moves to production. If any is no, the prototype is the cheapest place to change it.

## What we write down before build

| Topic | Why |
| --- | --- |
| Ownership of product, source, brand, and assets | So there is no ambiguity later. |
| Roles | Customer, staff, owner, and any partner. |
| Data | What is stored, who can see it, how long it is kept. |
| Integrations | Payments, calendar, SMS, CRM, phone agent. |
| Brand | Name, type, color, photography, and what must not change. |
| Environments | Demo, staging, production, and who can deploy. |

## A typical production shape

```
Public web app
    │
    ├── Customer journey (the demo, made real)
    ├── Owner or staff admin
    └── Optional surfaces
            ├── AI chat
            ├── Phone agent
            └── CRM sync
```

The customer journey is the part the demo already proves. Production adds the records, the permissions, and the confirmations.

## Re-skinning

Each demo is built so a name and a brand can change without rebuilding the journey.

| Demo | What changes for a real client |
| --- | --- |
| Tastepan | Shop name, jar set, photography, and the recommendation copy. |
| LocalLoop | Neighborhood name, trades, and provider photography. |
| PetPath | Street name, services, and provider doors. |
| DailySpecial | Restaurant name, menu, and plate photography. |

## Timeline shape

A prototype meeting is one sitting. A production engagement is phased: data and roles first, the customer journey next, admin and integrations after, and a launch checklist at the end. The exact phases depend on the product. The order does not: the job a person finishes comes before the extras.

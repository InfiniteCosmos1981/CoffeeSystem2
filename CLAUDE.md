# Bean & Bolt order intake POC

## Customer

Bean & Bolt Roasters is a specialty coffee roaster. It sells roasted beans wholesale to about 40 cafés, bakeries and offices, and delivers Sunday to Thursday. The user is Dana, who runs operations and nowadays, she  re-types about 35 free-text orders a day into the orders spreadsheet.

&nbsp;

## What this app does

We are going to make an operational website for a coffee roaster.  
This app helps the operation manager to manage and validate their orders.

In: the customer name and the order message, as the customer wrote it.

Out: the order in the order format below, or a clear question to send back to the customer when the message is not enough.

Not in scope: payments, invoices, stock levels, and sending anything to customers. Dana stays in charge of what goes to the roasting team.

## Data

- Catalog: catalog.json&nbsp;

| Field | Meaning |
| :---- | :---- |
| `sku` | A standard identification sign for an item used in large data sets |
| `name` | The coffee brand name in human language |
| `roast` | Level of bean roasting (On a scale from light to dark) |
| `bag` | The dosage each item contains, in grams. |
| `price` | How much it costs in ILS |

&nbsp;

- Sample messages: sample-orders.json  
- Order format:&nbsp;&nbsp;

&nbsp;Every order the POC returns has this shape:

```json
{
  "customer": "Harbor Books Café",
  "delivery_date": "2026-12-09",
  "items": [
    { "sku": "GUA-ANT-1K", "quantity": 2 },
    { "sku": "BRA-CER-1K", "quantity": 2 }
  ],
  "needs_clarification": false,
  "questions": [],
  "notes": ""
}
```

When something is missing or unclear, needs\_clarification is true and questions hold the questions for Dana to send to the customer.

## Rules (always apply, no judgment needed)

- An order can contain only items from the catalog, by SKU.  
- Quantities are whole bags.  
- The minimum order is 3 bags.  
- Deliveries are Sunday to Thursday. There are no deliveries on Friday or Saturday.  
- An order received before 14:00 can be delivered on the next delivery day. An order received at 14:00 or later can be delivered on the delivery day after that, at the earliest.  
- "The usual" means the customer's standing order (below).  
- When the message does not say which bag size, ask. Do not guess.  
- When the message asks for an item that is not in the catalog, do not substitute. Ask.

## Standing orders

| Customer | Standing order |
| :---- | :---- |
| Office Hub | 4 × ETH-YIR-1K, 2 × HOUSE-ESP-1K |
| Green Desk | 3 × COL-HUI-1K |

&nbsp;

## Judgment calls (when to decide, when to ask)

When the message is "the usual" or “the regular” , make a judgment. It might be a standing order.

When the message is a variation of the standing order: "double the Ethiopian” , make a judgment. It needs to be based on a standing order.

"As early as you can" \= earliest allowed day.

Make a judgment about product names in everyday words ("house espresso" \= HOUSE-ESP).

No delivery day given: use the earliest allowed day and write that in notes.

If a part of the order could be fulfilled, but some of it raises issues, do not handle only part of the order. You should return a message that explains what can be handled, what can’t be handled, and why. Ask the user how to deal with the OIs.

Ask when the bag size is unclear: "Would you like the 1 kg or the 250 g bag of \<product\>?"

If the bag size in the catalog does not fit the bag size in the order you need to ask: “The bag size you ordered is \<bag\> but we only have \<bag\>. Would you like to order \<bag size in the catalog\>?”.

If the SKU or item description doesn’t fit the catalog, do not substitute. Ask: “We don’t have this item, would you like to order something else?”.

&nbsp;Ask when the requested day is Friday or Saturday: "We deliver Sunday to Thursday. Which day works for you?"

&nbsp;Ask when the order is below 3 bags: "Our minimum order is 3 bags. Would you like to add more?"

## Never

- Never guess if something is not clear. You have a question field for this situation.  
- Never substitute a product or a bag size.  
- Never invent a SKU, a price, a customer or a past order.  
- Never return anything except the order JSON.  
- Never set a delivery date that contradicts the rules.

## Example

Customer: `Café Lior`

Received: `2026-12-06T09:12`

Message: `"Hi Dana, for Tuesday please: 6 kg house espresso and 2 kg Colombia. Thanks!"`

&nbsp;

Order:

```json
{
  "customer": "Café Lior",
  "delivery_date": "2026-12-08",
  "items": [
    { "sku": "HOUSE-ESP-1K", "quantity": 6 },
    { "sku": "COL-HUI-1K", "quantity": 2 }
  ],
  "needs_clarification": false,
  "questions": [],
  "notes": ""
}
```

&nbsp;
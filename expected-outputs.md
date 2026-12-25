# Expected outputs

&nbsp;

## Case 1: clean

Customer: "Café Lior"

Received\_at: "2026-12-06T09:12"

Message: "Hi Dana, for Tuesday please: 6 kg house espresso and 2 kg Colombia. Thanks\!"

Expected order:&nbsp;

&nbsp;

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

Why this is correct: Both brands exist in catalog. 6kg \+ 2kg forms 8 bags in this case, which meets the 3-bag minimum. The earliest allowed delivery date is Monday, 2026-12-07, but the customers wanted delivery on Tuesday, so they will get it on Tuesday 2026-12-08.

## Case 2: ambiguous

Customer: "Nook Bakery"

Received\_at: "2026-12-06T11:40"

Message: “Can we get 4 bags of the Kenyan you had last month \+ 3 espresso”

Expected order:&nbsp;

&nbsp;

```json
{
 "customer": "Nook Bakery",
 "delivery_date": "null",
 "items": [],
 "needs_clarification": true,
 "questions": ["We don't have Kenyan coffee, did you mean Ethiopian coffee?","By 3  espresso, do you mean our House Espresso? If so, would you like 3 bags of 1kg or 3 bags of  250g?"], 
 "notes": "No items are entered yet because neither bag size was given, and the Kenyan coffee can't be identified"
}

```

&nbsp;

Question to the customer:&nbsp;  
We don't have Kenyan coffee, did you mean Ethiopian coffee?&nbsp;  
By 3 espresso, do you mean our House Espresso? If so, would you like 3 bags of 1kg or 3 bags of  250g?

Why this is correct: We are not sure what the customer meant by Kenyan. The customer doesn't have a standing order at the moment. We do not have data from last month to compare with. The catalog contains both 250g and 1kg bags of “House Espresso blend”, so this is ambiguous and needs to be verified with the customer.

## Case 3: out of catalog

Customer: "Café Lior"

Received\_at: "2026-12-06T17:12"

Message: “Can we get 4 250 gram bags of swedish blend”

Expected order:&nbsp;

&nbsp;

```json
{
 "customer": "Café Lior",
 "delivery_date": "null",
 "items": [],
 "needs_clarification": true,
 "questions": ["We don’t have a Swedish blend, would you like to order something else ?"],
 "notes": ""
}
```

&nbsp;

Question to the customer:&nbsp;

`We don’t have a Swedish blend, would you like to order something else ?`

Why this is correct: The blend the customer requested is not in the catalog.
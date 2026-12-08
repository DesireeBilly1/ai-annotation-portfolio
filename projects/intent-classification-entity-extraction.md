# Text Annotation: Intent Classification and Entity Extraction

**Project type:** Self-directed practice demonstration  
**Data:** Original, fictional text examples written for this portfolio.  
**Purpose:** Demonstrate structured annotation decisions using a simple, documented schema.

## Task

For each short user message:

1. Assign one primary intent from the defined label set.
2. Extract relevant named entities or values.
3. Record uncertainty rather than inventing information.
4. Provide a short rationale that can be checked by another reviewer.

## Annotation schema

### Intent labels

| Label | Definition | Example |
|---|---|---|
| BILLING | A question or issue about charges, invoices, refunds, or payments | “Why was I charged twice?” |
| ACCOUNT_ACCESS | A problem signing in or accessing an account | “I cannot log in to my account.” |
| DELIVERY_STATUS | A request for an order or parcel update | “Where is my package?” |
| PRODUCT_INFO | A question about a product's features or availability | “Does this phone support dual SIM?” |
| OTHER | The message does not fit the defined labels | “What time does your office open?” |

### Entity types

- **DATE:** Calendar date or time expression.
- **AMOUNT:** Monetary value with its currency when stated.
- **PRODUCT:** Named product or product type.
- **ORDER_ID:** Explicit order reference.
- **LOCATION:** Explicitly named place.

Only extract information stated in the message. Do not infer an order number, currency, or location.

## Annotated examples

| ID | Message | Primary intent | Extracted entities | Decision note |
|---|---|---|---|---|
| TX-001 | “I was charged ₦8,500 twice yesterday.” | BILLING | AMOUNT: ₦8,500; DATE: yesterday | Duplicate charge is a billing issue. |
| TX-002 | “I cannot sign in after resetting my password.” | ACCOUNT_ACCESS | — | The central problem is account access. |
| TX-003 | “Please check order NG-2048; it has not arrived.” | DELIVERY_STATUS | ORDER_ID: NG-2048 | The user requests a delivery update. |
| TX-004 | “Is the Nova X phone available in black?” | PRODUCT_INFO | PRODUCT: Nova X; PRODUCT TYPE: phone; COLOR: black | Product availability is the main request. COLOR is captured as an attribute, not forced into the entity types above. |
| TX-005 | “I need help with this.” | OTHER | — | The message lacks enough detail to assign a more specific intent. |

## Ambiguity and quality rules

- **Choose the main intent:** If a message mentions several topics, label the user's primary request. Add secondary labels only if the task schema permits them.
- **Do not over-infer:** “It is expensive” does not identify a currency or exact amount.
- **Preserve the source wording:** Do not silently correct or rewrite extracted values.
- **Use the fallback label carefully:** Apply OTHER only when no defined intent fits.
- **Escalate unclear cases:** If the message cannot be interpreted reliably, flag it for review rather than guessing.

## Quality-control checklist

- Is the intent supported by the message?
- Are extracted values explicitly present?
- Are entity boundaries complete and accurate?
- Has any information been invented?
- Is the same rule applied consistently across similar examples?

## Project status

Completed as an independent practice exercise using fictional examples. It is not paid client work and does not use customer data or proprietary annotation guidelines.

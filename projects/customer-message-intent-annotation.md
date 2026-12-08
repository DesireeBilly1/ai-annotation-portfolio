# Project 1: Customer Message Intent Annotation

## Project overview

**Task:** Assign one primary intent label to each customer-support message and provide a brief rationale.

**Dataset:** 20 customer messages  
**Output:** One intent label and one rationale per message  
**Format:** Spreadsheet-based text annotation  
**Purpose:** Demonstrate instruction following, intent classification, consistent label use, and concise evidence-based reasoning.

This project is based on a completed annotation exercise. The examples are published with the owner's approval. No customer names, account details, or other direct identifiers appear in the workbook.

## Objective

Assign one primary intent label to each customer message based on what the customer wants help with. Choose the best-fit label rather than trying to label every topic mentioned.

## Label set and definitions

| Label | Definition |
|---|---|
| Billing | Questions or problems about charges, invoices, fees, payments, or being charged |
| Account | Login/access problems, password resets, account details, or account settings |
| Delivery | Shipping, tracking, late/missing parcels, delivery address, or delivery status |
| Product | Questions or problems about an item's features, condition, quality, size, or use |
| Refund | A request to return money for a purchase or transaction |
| Cancellation | A request to cancel an order, subscription, or service |
| Technical Support | App, website, device, or system errors that prevent a function from working |
| Other | A clear request that does not fit any of the labels above |
| Unclear | The message is readable, but the customer's intent cannot be determined confidently |
| Skip | Use only if the message is unintelligible or contains no usable language for annotation |

## Annotation rules applied

1. Choose the customer's main reason for contacting support, not every topic mentioned.
2. Do not infer details that are not stated. Use **Unclear** when the intent cannot reasonably be determined.
3. Use **Skip** only for unintelligible text, not merely short or unusual messages.
4. Write a brief rationale explaining the evidence in the message.
5. Check that every row has one label and a rationale, and keep labels consistent across similar messages.

## Annotated examples

The customer messages below are reproduced as submitted in the exercise. Rationales have been lightly edited for spelling, grammar, and clarity without changing the intended reasoning or labels.

| ID | Customer message | Intent label | Rationale |
|---|---|---|---|
| C001 | I was charged twice for the same order. Please check my invoice. | Billing | The customer reports a duplicate charge and requests an invoice check. |
| C002 | The tracking page says delivered, but nothing has arrived at my address. | Delivery | The customer is asking about a package marked as delivered but not received. |
| C003 | I can't sign in after resetting my password. It keeps saying invalid credentials. | Account | This relates to sign-in and password access problems. |
| C004 | The headphones arrived, but the left side has no sound. | Product | The customer reports a problem with the condition or functionality of a purchased product. |
| C005 | Please cancel my subscription before it renews next week. | Cancellation | The customer explicitly requests cancellation of a subscription. |
| C006 | How much is the monthly service fee, and where can I see it on my bill? | Billing | The customer asks about a service charge and where it appears on the bill. |
| C007 | The app closes every time I tap the checkout button. | Technical Support | An app error prevents the customer from using the checkout function. |
| C008 | I returned the shoes last week. When will the money be sent back to my card? | Refund | The customer asks when the money for a returned purchase will be refunded. |
| C009 | Can you tell me whether my parcel has left the warehouse? | Delivery | The customer asks for the shipping status of a package. |
| C010 | I need to change the email address linked to my account. | Account | This concerns account details and settings. |
| C011 | The blender works, but the jug has a crack near the handle. | Product | The customer reports damage to a part of the product. |
| C012 | I ordered the wrong colour. I want to stop the order before it ships. | Cancellation | The customer requests cancellation of an order before shipment. |
| C013 | Your website keeps showing a blank page when I open my order history. | Technical Support | A website error prevents the customer from accessing order history. |
| C014 | Why is there an extra amount on my statement that I don't recognise? | Billing | The customer asks for clarification about an unrecognised amount on a statement. |
| C015 | Can I get my money back? The service was not what I expected. | Refund | The customer explicitly asks to have their money returned. |
| C016 | Please explain how to use the timer setting on this microwave. | Product | The customer asks how to use a product feature. |
| C017 | I moved house. Can the courier deliver my package to my new address instead? | Delivery | The customer requests a change to the delivery address for a package. |
| C018 | Hello, I need some help with something. | Unclear | The customer asks for help but does not provide enough information to determine the intent. |
| C019 | %%%% 88 !! ??? | Skip | The message contains no usable language for annotation. |
| C020 | Do you have this jacket in a larger size? | Product | The customer asks about the size availability of a product. |

## Label distribution

| Label | Number of messages |
|---|---:|
| Billing | 3 |
| Account | 2 |
| Delivery | 3 |
| Product | 4 |
| Refund | 2 |
| Cancellation | 2 |
| Technical Support | 2 |
| Other | 0 |
| Unclear | 1 |
| Skip | 1 |
| **Total** | **20** |

## Quality checks

- **20 of 20** messages have an intent label.
- **20 of 20** messages have a written rationale.
- The two edge-case labels in the guideline, **Unclear** and **Skip**, are both represented.
- The label **Other** is part of the permitted label set but is not used in this particular sample.
- The original customer-message wording is retained.

These checks describe completion and coverage of the submitted sheet; they are not an independently measured accuracy score.

## Skills demonstrated

- Reading customer messages for their primary intent
- Applying a defined label set
- Distinguishing unclear intent from unintelligible text
- Following annotation rules without adding unstated assumptions
- Writing concise, evidence-based rationales
- Checking annotation completeness and label consistency

## Reflection

This exercise highlights the importance of distinguishing closely related support intents. For example, a question about a charge is labelled **Billing**, while a request to return money is labelled **Refund**. It also demonstrates why **Unclear** and **Skip** should not be treated as interchangeable: one is readable but underspecified, while the other has no usable language.

## Project status and transparency

This is a portfolio demonstration based on a completed practice annotation workbook. The published examples and rationales reflect the submitted work, with minor language edits to the rationales for readability. No claim of client employment, production deployment, or independently verified model performance is made.

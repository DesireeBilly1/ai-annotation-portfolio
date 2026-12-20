# Label Studio Practice Project: Customer Intent Classification

## Status

**Prepared for hands-on completion.** This project pack contains a synthetic dataset and a Label Studio labelling configuration. It is not yet presented as a completed annotation project. After importing the tasks, applying labels, reviewing edge cases, and saving evidence, update this page with the actual results.

## Objective

Classify each fictional customer-support message by its primary intent. Choose one label per message and do not infer information that is not stated.

## Files

- `tasks.csv` — 12 synthetic customer-support messages to import as tasks.
- `label-config.xml` — single-choice labelling interface for Label Studio.

## Label definitions

- **Billing:** Charges, invoices, fees, payments, or unexplained amounts.
- **Account:** Login, password, access, profile, or account settings.
- **Delivery:** Shipping, tracking, missing parcels, or delivery address/status.
- **Product:** Product features, quality, condition, size, or usage.
- **Refund:** A request to return money.
- **Cancellation:** A request to stop an order, subscription, or service.
- **Technical Support:** App, website, device, or system malfunction.
- **Other:** A clear request that does not fit another label.
- **Unclear:** Readable message, but intent cannot be determined confidently.
- **Skip:** Unintelligible text with no usable language.

## Suggested workflow

1. Create a new project in Label Studio.
2. Import `tasks.csv`.
3. Open the project settings and use the contents of `label-config.xml` as the labelling interface.
4. Annotate each task with exactly one primary intent.
5. Add a short rationale in a separate notes field or maintain rationales in a companion spreadsheet.
6. Review all labels for consistency, especially Billing vs Refund, Unclear vs Skip, and Product vs Technical Support.
7. Export the completed annotations as CSV or JSON.
8. Add screenshots of the interface and a short results summary after completing the exercise.

## Quality review checklist

- Every task has exactly one label.
- The label reflects the customer's main request.
- No unstated facts have been inferred.
- Unclear and Skip are used for different reasons.
- Similar messages receive consistent labels.
- Ambiguous decisions have a concise rationale.

## Portfolio evidence to add after completion

- Screenshot of the Label Studio project and labelling interface.
- Exported annotation file with the synthetic examples.
- A short summary of label counts and any corrections made during review.
- A reflection describing two difficult decisions and how the guidelines resolved them.

## Transparency

All messages in this exercise are fictional and created for portfolio practice. This project pack is a prepared exercise, not evidence of client work or a completed annotation run.

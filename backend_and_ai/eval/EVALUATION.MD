# SnapAI: Receipt Extraction and Categorization Evaluation

## Overview

This report evaluates SnapAI's extraction pipeline (LangGraph: image extraction, then RAG-based categorization) against manually verified ground truth.

## Test setup

- **9 real receipt images** in 4 currencies (USD, ETB, RWF, EUR):
  - 6 transfer receipts (MTN Mobile Money, Commercial Bank of Ethiopia, Dukascopy Bank)
  - 3 merchant bills (Netflix, Google Workspace, OpenAI)
- Merchant, amount, currency, date and category were verified by inspecting each image.
- Each receipt was run through the live pipeline (`run_receipt_graph`) and scored per field.
- Scoring script: `eval/run_evaluation.py`. Full results: `eval/results.json`.

## Results

| Field    | Correct | Accuracy | Transfers (6) | Merchant bills (3) |
|----------|--------:|---------:|--------------:|-------------------:|
| Amount   | 9/9     | 100%     | 6/6           | 3/3                |
| Currency | 9/9     | 100%     | 6/6           | 3/3                |
| Date     | 8/9     | 89%      | 5/6           | 3/3                |
| Category | 7/9     | 78%      | 6/6           | 1/3                |
| Merchant | 2/9     | 22%      | 0/6           | 2/3                |

## Findings

### Amount and currency were correct on all 9 receipts

This covers all 4 currencies. An earlier fix normalizes currency symbols and words (such as `"$"` and `"Euro"`) to ISO codes at write time.

### Dates were correct when visible, with one hallucination when absent

- **Date visible (6 receipts):** 6/6 correct.
- **No date visible (3 receipts):** 2 correctly returned an empty value. 1 returned an invented date (`2026-08-11`).

The first evaluation run scored dates at 0%. The model was returning correct dates in formats such as `"Aug 05, 2026 12:11 PM"`, while the scorer expected an exact `YYYY-MM-DD` match. Normalizing dates before comparison fixed this scoring error. The invented date is a genuine model error.

### Both category errors were on subscription bills

All 6 transfers were categorized correctly. Of the 3 subscription bills, 1 was correct:

- **Google Workspace** was labelled "Business/Work" instead of "Subscriptions". This is arguably defensible, because it is both a subscription and a work expense.
- **OpenAI** was labelled "Groceries" instead of "Subscriptions". This is a clear error whose cause has not yet been identified.

### Most merchant errors come from an ambiguous field definition

There were 7 merchant errors:

- **6 transfer receipts:** the pipeline returned the financial institution, while the ground truth expected the recipient. The behaviour is consistent, but the schema does not define what "merchant" means for a transfer. For the 2 MTN receipts, the ground truth is only the placeholder "account number", so those labels also need revising.
- **1 merchant bill:** a spelling error in the account name on the Google Workspace bill.

## Limitations

- Nine receipts can reveal failure patterns but cannot give reliable accuracy estimates.
- The set is weighted towards transfers (6 of 9), and all 3 merchant bills are subscriptions. No shop purchases were tested.
- One person verified the ground truth.
- The `confidence` field is currently unpopulated and was not evaluated.
- The "Ask Your Expenses" feature was not evaluated.

## Next steps

1. Return `null` for missing fields and never infer a date.
2. Constrain dates to ISO format in the extraction schema.
3. Add a `recipient_name` field, separate from `merchant`, for transfers.
4. Investigate the subscription errors, starting with OpenAI labelled as "Groceries".
5. Expand the test set, especially with shop purchases, and rerun old and new versions on the same receipts.

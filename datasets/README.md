# Energy QA Reconciliation Demonstration

A six-record synthetic dataset demonstrating balance reconciliation.
No real customer or employer data is included.

- [View the CSV](energy-qa-reconciliation.csv)
- [Download the formula-based Excel workbook](energy-qa-reconciliation.xlsx?raw=true)

The workbook includes difference calculations, status classification,
absolute differences and summary counts. Baseline results were checked
in Google Sheets and the downloaded Excel copy.

Change DEMO-002's billing balance in C3 from 580 to 780:
the expected summary becomes 3 matched, 2 review, 1 missing reference,
and 150 total absolute difference. Restore C3 to 580 afterwards.

## Baseline Screenshot

![Reconciliation baseline showing six synthetic accounts, two matches, three discrepancies, one missing reference and total absolute difference of 350](energy-qa-reconciliation-baseline.png)

Baseline results from the downloaded Excel workbook.

## How to reproduce

1. Download the CSV and import it into Excel or Google Sheets.
2. Treat both balance columns as numbers.
3. Preserve the blank billing balance as missing, not zero.
4. Calculate operational balance minus billing balance.
5. Classify comparable records as Matched or Review.
6. Classify records without a billing balance as Missing reference.

## Expected Results

| Account | Difference | Classification |
|---|---:|---|
| DEMO-001 | 0.00 | Matched |
| DEMO-002 | 200.00 | Review |
| DEMO-003 | 125.00 | Review |
| DEMO-004 | 0.00 | Matched |
| DEMO-005 | -25.00 | Review |
| DEMO-006 | Not calculated | Missing reference |

## Control Totals

- Total records: 6
- Comparable records: 5
- Matched records: 2
- Balance discrepancies: 3
- Missing reference balances: 1
- Match rate among comparable records: 2 / 5 = 40%
- Sum of absolute differences: 200 + 125 + 25 = 350.00

The missing reference record is excluded from difference calculations
and the comparable-record match rate.

A zero billing balance is valid data. A blank balance is unavailable data.

## Interpretation

A difference identifies a record requiring investigation.
It does not establish the cause, confirm a payment, or prove revenue loss.

This is a static demonstration with expected results, not an automated
reconciliation tool.

[Read the QA case study](../case-studies/energy-operations-quality-assurance.md)

# FinCore Personal — Business Rules

**Document version:** 0.1  
**Status:** Draft — Initial Rules

This document defines the financial and operational rules that the application must follow. Rules should be implemented independently of the user interface so they can be tested and reused.

## 1. Transaction Types

The MVP supports three transaction types:

| Type | Meaning | Account balance effect | Included in income/expense reports |
|---|---|---:|---|
| Income | Money received | Increase | Income |
| Expense | Money paid out | Decrease | Expense |
| Transfer | Money moved between owned accounts | Decrease source; increase destination | Neither |

## 2. Amount and Currency

- Transaction amount must be greater than zero.
- The MVP currency is IDR.
- Currency calculations must not rely on binary floating-point arithmetic.
- A consistent integer minor-unit or decimal representation must be selected during implementation and documented.
- Display formatting must not change the stored numeric value.

## 3. Income Rules

- An income transaction must have a date, amount, receiving account, and valid income category.
- Income increases the balance of its account.
- Income is included in the selected period's total income.

## 4. Expense Rules

- An expense transaction must have a date, amount, paying account, and valid expense category.
- Expense decreases the balance of its account.
- Expense is included in the selected period's total expenses.
- Expense contributes to the relevant category's budget utilization when it falls within that budget period.

## 5. Transfer Rules

- A transfer must have a source account, destination account, date, and positive amount.
- Source and destination accounts must be different.
- A transfer decreases the source account and increases the destination account by the same amount.
- A transfer must not increase total income or total expenses.
- Transfer records should be atomic: both account effects must succeed or neither should be applied.

## 6. Account Balance

For an account:

**Current balance = opening balance + income - expenses + incoming transfers - outgoing transfers**

The balance should be derived from the opening balance and valid transaction records, rather than maintained through unrelated, potentially inconsistent calculations.

If an implementation stores a cached balance for performance, it must have a reliable reconciliation mechanism.

## 7. Cash Flow

For a selected reporting period:

**Net cash flow = total income - total expenses**

Transfers between the user's own accounts are excluded from this calculation because they do not represent money entering or leaving the user's overall financial position.

## 8. Budget Rules

- A budget is associated with an expense category and a calendar month.
- Budget amount must be greater than zero.
- Actual spending is the sum of valid expenses in that category and budget period.
- Budget utilization percentage = actual spending / budget amount × 100.
- Remaining budget = budget amount - actual spending.
- Utilization above 100% indicates overspending.
- A budget does not prevent a transaction from being recorded.
- Transfers and income do not contribute to expense budget utilization.

## 9. Date and Reporting Rules

- Store dates in a consistent ISO-compatible format.
- Reporting periods use calendar months in the initial release.
- A transaction belongs to a month based on its transaction date.
- Date filters must use clearly defined inclusive/exclusive boundaries to avoid double counting.
- Timezone handling should be explicit if timestamps are introduced.

## 10. Category Rules

- Categories must have a defined type, such as income or expense.
- A transaction's category type must match its transaction type.
- Transfers do not require an income or expense category in the MVP.
- Category deletion must not silently corrupt historical reporting; consider deactivation or reassignment.

## 11. Edit and Delete Rules

- Editing a transaction must update all affected balances and reports.
- Deleting a transaction must remove its financial effect from derived balances and reports.
- Editing or deleting a transfer must correctly reverse and reapply both account effects.
- Failed operations must not leave partial financial changes.

## 12. Validation Rules

Reject or flag:
- Missing required fields.
- Zero or negative transaction amounts.
- Invalid transaction types.
- Nonexistent account or category references.
- Category/type mismatches.
- Transfers between the same account.
- Invalid reporting periods.
- Duplicate submissions where an idempotency mechanism is implemented.

## 13. Example Scenarios

### Scenario A — Expense
Opening account balance: Rp2,000,000  
Expense: Rp50,000

Expected balance: Rp1,950,000.

### Scenario B — Transfer
Source account: Rp1,000,000  
Destination account: Rp200,000  
Transfer: Rp100,000

Expected source balance: Rp900,000.  
Expected destination balance: Rp300,000.  
Expected combined balance: Rp1,200,000 (unchanged).

### Scenario C — Budget
Monthly food budget: Rp1,000,000  
Recorded food expenses: Rp700,000

Expected utilization: 70%.  
Expected remaining budget: Rp300,000.

### Scenario D — Overspending
Monthly food budget: Rp1,000,000  
Recorded food expenses: Rp1,100,000

Expected utilization: 110%.  
Expected remaining budget: -Rp100,000.  
The transaction remains valid; the system identifies overspending.

## 14. Open Accounting Decisions

- Treatment of refunds and expense reversals.
- Treatment of income reversals.
- Whether pending transactions are supported.
- Whether credit-card purchases are recorded on purchase date or payment date.
- How to represent debt repayments when principal and interest are known.
- Whether historical transactions can be backdated before an account's opening date.

These decisions must be clarified before the related features are implemented.

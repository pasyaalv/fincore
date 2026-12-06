# FinCore Personal — User Stories and Acceptance Criteria

**Document version:** 0.1  
**Status:** Draft — Initial Backlog

Priorities:
- **P0:** Required for the first usable MVP.
- **P1:** Valuable follow-up after core workflows work.
- **P2:** Later enhancement.

## Epic 1 — Accounts

### US-01: Create an account
As a user, I want to create a cash, bank, or e-wallet account so that I can track money held in different places.

Acceptance criteria:
- Account name is required.
- Account type must be supported.
- Opening balance must be valid.
- A newly created account is visible in the account list.

### US-02: View account balance
As a user, I want to view each account's current balance so that I know how much money is recorded in each place.

Acceptance criteria:
- Balance reflects opening balance and valid transactions.
- Transfers affect source and destination correctly.
- Account balance can be reconciled to its transaction history.

## Epic 2 — Transactions

### US-03: Record income [P0]
As a user, I want to record income so that incoming money is included in my financial position.

Acceptance criteria:
- Date, amount, account, and income category are validated.
- The receiving account balance increases.
- The transaction appears in history and income reports.

### US-04: Record expense [P0]
As a user, I want to record an expense so that spending is reflected in my account balance and budget.

Acceptance criteria:
- Date, amount, account, and expense category are validated.
- The paying account balance decreases.
- The expense appears in history and expense reports.
- Relevant budget utilization is updated.

### US-05: Transfer between accounts [P0]
As a user, I want to transfer money between my accounts so that account balances stay accurate without treating transfers as spending.

Acceptance criteria:
- Source and destination must differ.
- Both account effects use the same amount.
- Combined account balance remains unchanged.
- Transfer is excluded from income and expense totals.

### US-06: View and filter transaction history [P0]
As a user, I want to view and filter transactions so that I can find and review financial activity.

Acceptance criteria:
- Transactions are shown in a clear chronological order.
- Filters can include date range and transaction type.
- Account and category filters are available when supported.

### US-07: Edit a transaction [P0]
As a user, I want to edit a transaction so that mistakes can be corrected.

Acceptance criteria:
- Updated fields are validated.
- All affected balances and summaries are recalculated correctly.
- A failed edit does not partially change financial data.

### US-08: Delete a transaction [P0]
As a user, I want to delete a transaction so that an incorrect record no longer affects my financial reports.

Acceptance criteria:
- The user receives an appropriate confirmation.
- The transaction's financial effect is removed.
- Related balances and budget summaries are updated.

## Epic 3 — Categories

### US-09: Classify transactions [P0]
As a user, I want to assign categories to income and expenses so that I can understand where money comes from and goes.

Acceptance criteria:
- Categories have a defined transaction type.
- Only compatible categories can be assigned.
- Category labels appear consistently in transaction history and reports.

## Epic 4 — Budgeting

### US-10: Set a monthly category budget [P0]
As a user, I want to set a spending limit for a category so that I can plan my monthly expenses.

Acceptance criteria:
- Budget period and category are required.
- Budget amount must be greater than zero.
- The system prevents ambiguous duplicate budgets for the same category and period, unless an explicit update workflow is used.

### US-11: Monitor budget utilization [P0]
As a user, I want to see actual spending against my budget so that I can identify overspending.

Acceptance criteria:
- Actual spending includes only matching expense transactions in the period.
- Utilization and remaining budget are calculated correctly.
- Spending above 100% is visibly identified.
- Budget limits do not block valid expense recording.

## Epic 5 — Dashboard and Reports

### US-12: View monthly financial dashboard [P0]
As a user, I want to see a monthly overview so that I can understand my financial position quickly.

Acceptance criteria:
- Income, expenses, and net cash flow use the selected period.
- Transfers are excluded from income and expense totals.
- Dashboard values reconcile with transaction records.

### US-13: View spending breakdown [P0]
As a user, I want to see expenses by category so that I can understand my spending distribution.

Acceptance criteria:
- Category totals equal the relevant period's expense total.
- Empty categories do not produce misleading values.
- The user can identify the selected reporting period.

## Follow-up stories

### US-14: Track debt and repayments [P1]
As a user, I want to track outstanding debt and repayments so that I can understand my financial obligations.

### US-15: Set savings goals [P1]
As a user, I want to set a savings target and track progress so that I can monitor progress toward a financial goal.

### US-16: Compare months [P1]
As a user, I want to compare financial activity across months so that I can identify changes in spending and cash flow.

### US-17: Export a report [P2]
As a user, I want to export a financial summary so that I can review or analyze my data outside the application.

### US-18: Recurring transactions [P2]
As a user, I want to define recurring transactions so that regular income and expenses are easier to record.

## Backlog Notes

- Stories should be split into smaller implementation tasks when necessary.
- Acceptance criteria may be refined after prototype testing.
- A story is done only when its business rules are implemented, validation is handled, and relevant tests pass.

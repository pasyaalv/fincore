# FinCore Personal — Product Requirements Document

**Document version:** 0.1  
**Status:** Draft — Initial Product Definition  
**Product owner / initial user:** Pasya Alv  
**Repository:** https://github.com/pasyaalv/fincore

## 1. Product Overview

FinCore Personal is a mobile-first personal finance management and analytics application. It helps an individual record financial activity, manage budgets, monitor account balances, and understand cash flow through clear, traceable financial information.

The first release is designed for one initial user (Myself First). The architecture should avoid unnecessary constraints that would prevent future expansion to additional users.

## 2. Product Vision

**Take Control of Your Money.**

To empower individuals to understand, manage, and improve their financial conditions through accessible, accurate, and data-driven financial management.

### Product principles

- **Simplicity:** recording a transaction should be quick and understandable on a smartphone.
- **Accuracy:** calculations must be consistent and traceable to source transactions.
- **Visibility:** users should be able to understand their current financial position.
- **Actionability:** reports should help users make informed day-to-day decisions.
- **Privacy:** personal financial records must remain private.
- **Scalability:** the initial design should allow future feature and architecture growth.

## 3. Problem Statement

People with regular income may still lack a clear view of where their money goes, how much of their budget remains, and what funds are actually available.

Common problems include:
- Income and expenses are recorded inconsistently or not at all.
- Spending is difficult to compare with a monthly budget.
- Money is spread across cash, bank accounts, and e-wallets.
- Transfers between accounts can be mistaken for spending.
- Financial summaries are time-consuming to prepare.

FinCore Personal aims to provide a structured, reliable view of everyday personal finances.

## 4. Initial Target User

**Primary persona:** a salaried working professional who uses a smartphone as their primary device.

Initial assumptions:
- One local user in the MVP.
- Income is commonly received monthly.
- Expenses and transfers occur throughout the month.
- Currency is Indonesian Rupiah (IDR).
- Reporting periods follow calendar months.
- Initial timezone is Asia/Jakarta.

These assumptions are provisional and may be revised as the product is tested.

## 5. Product Goals

1. Record income, expenses, and transfers.
2. Maintain balances for cash, bank, and e-wallet accounts.
3. Categorize financial transactions.
4. Set and monitor monthly spending budgets.
5. View monthly cash-flow summaries.
6. Provide a responsive experience suitable for mobile browsers.
7. Produce reliable data that can later support deeper analytics.

## 6. Non-Goals for MVP

The first release will not include:
- Bank or e-wallet API integrations.
- Automatic transaction detection or bank synchronization.
- Investment portfolio tracking.
- AI-generated financial advice.
- Multi-user collaboration or social features.
- Native Android or iOS applications.
- Complex loan amortization or interest allocation.
- Production-grade cloud hosting as a prerequisite for the first usable version.

## 7. MVP Functional Scope

### 7.1 Dashboard
- Show total balances across tracked accounts.
- Show income and expenses for a selected month.
- Show net cash flow.
- Show budget utilization and remaining budget.
- Provide a clear path to recent transactions.

### 7.2 Transactions
- Create income, expense, and transfer records.
- View transaction history.
- Filter transactions by date, type, account, and category.
- Edit and delete transactions.
- Validate required fields and positive amounts.

### 7.3 Categories
- Provide categories for income and expenses.
- Associate each category with an appropriate transaction type.
- Prevent invalid category/type combinations.

### 7.4 Accounts
- Support cash, bank, and e-wallet accounts.
- Store an opening balance.
- Calculate current balance from the opening balance and recorded activity.

### 7.5 Budgeting
- Set a monthly budget for an expense category.
- Calculate actual spending against that budget.
- Show utilization percentage and remaining amount.
- Identify when spending exceeds the budget.

### 7.6 Reports
- Provide a monthly income and expense summary.
- Provide expense breakdown by category.
- Ensure report values can be traced to transactions.

## 8. User Experience Requirements

- Mobile-first responsive layout.
- Common actions should be easy to reach on a small screen.
- Forms should provide clear validation feedback.
- Amounts should be displayed in IDR format.
- Dates should be understandable and consistent.
- Empty states should explain what the user can do next.
- Desktop layouts should remain usable.

## 9. Technical Direction

Initial intended stack:
- **Language:** Python.
- **Backend/API:** FastAPI.
- **Database:** SQLite initially; PostgreSQL may be introduced later.
- **Query language:** SQL.
- **Data analysis:** Pandas.
- **Frontend:** HTML, CSS, and JavaScript.
- **Charts:** Chart.js or another suitable open-source charting library.
- **Analytics/reporting:** application-native charts first; Power BI Desktop is optional, not a runtime dependency.
- **Version control:** Git and GitHub.

The application is intended to be a mobile-first web application. PWA capabilities may be added after the core web workflow is stable.

## 10. Data and Accounting Principles

- The MVP uses a cash-basis personal finance model.
- Income increases the balance of the receiving account.
- Expenses decrease the balance of the paying account.
- Transfers decrease one account and increase another by the same amount.
- Transfers are not classified as income or expenses.
- Amounts must use a representation that avoids floating-point currency errors.
- Reports must be derived from valid transaction records.
- The MVP records a debt repayment as a cash outflow; principal/interest allocation is deferred.

## 11. Non-Functional Requirements

### Accuracy
Financial calculations must be deterministic, validated, and covered by tests.

### Privacy and security
- Do not commit real personal financial data.
- Use synthetic data for public examples and screenshots.
- Do not commit secrets, API keys, passwords, or local environment files.
- Protect write operations from invalid or unauthorized requests as the application evolves.

### Maintainability
Keep API routes, business logic, database access, and presentation concerns separated.

### Usability
The core transaction workflow should be practical on a smartphone.

### Performance
The MVP should comfortably support an individual's transaction history. Large-scale optimization is not an initial requirement.

## 12. Success Criteria

The MVP can be considered usable when:
- A user can create and manage accounts.
- A user can record income, expenses, and transfers.
- Account balances reconcile with the opening balance and transactions.
- A user can create monthly category budgets.
- Budget utilization is calculated correctly.
- Monthly reports reconcile with the underlying transactions.
- Core business rules have automated tests.
- The application is usable on a mobile browser.

## 13. Open Questions

The following decisions remain open and should be resolved as implementation needs become clearer:
- Whether to support recurring transactions in the MVP.
- Whether to support multiple currencies.
- Whether categories can be created and edited by the user.
- Whether account opening balances can be adjusted after initial setup.
- Whether transaction deletion should be permanent or use soft deletion.
- Whether the first deployment will be local-only or hosted.

## 14. Change Log

| Version | Change |
|---|---|
| 0.1 | Initial product definition based on product discovery discussions |

# FinCore Personal — Development Roadmap

**Document version:** 0.1  
**Status:** Draft — Initial Delivery Plan

## Development Approach

FinCore Personal will be developed incrementally using a build-from-scratch learning approach.

The developer is responsible for exploring and implementing the code. The mentor/reviewer provides feature explanations, technical guidance, debugging support, and code review rather than automatically generating complete implementations.

Estimated learning capacity: approximately 10–15 hours per week. Sprint durations are indicative and may change based on learning progress.

## Sprint 0 — Product and Repository Setup

Objectives:
- Establish the GitHub repository.
- Maintain product and technical documentation.
- Configure local development tools.
- Establish privacy-safe repository conventions.

Deliverables:
- README and documentation folder.
- Product requirements, business rules, user stories, and roadmap.
- Python and Git environment ready.
- Initial project structure.

Exit criteria:
- Documentation is committed to GitHub.
- Repository does not contain real personal financial data or secrets.
- Developer can clone and work with the repository locally.

## Sprint 1 — Python Fundamentals

Objectives:
- Build programming fundamentals through small FinCore-related exercises.
- Understand the difference between data, logic, and output.

Topics:
- Variables and data types.
- Numeric and string operations.
- Conditions and loops.
- Lists and dictionaries.
- Functions and return values.
- Basic exception handling.
- Modules and file handling.

Practice deliverable:
- A command-line transaction calculator that accepts income and expenses and calculates net cash flow.

Exit criteria:
- Developer can explain the code and business logic.
- Valid and invalid input scenarios are tested.
- Calculations produce expected results.

## Sprint 2 — Transaction Logic

Objectives:
- Design and implement the core transaction model.

Topics and tasks:
- Transaction representation.
- Income and expense behavior.
- Transfer behavior.
- Category/type validation.
- Editing and deleting records.
- Separating business logic into functions or modules.

Exit criteria:
- Core transaction rules work independently of a web interface.
- Transfer does not affect overall income or expense totals.
- Relevant scenarios are tested.

## Sprint 3 — SQL and Database

Objectives:
- Persist financial data in a relational database.

Topics and tasks:
- Relational database fundamentals.
- Tables, primary keys, and foreign keys.
- Constraints and indexes.
- SELECT, INSERT, UPDATE, DELETE.
- JOIN, GROUP BY, and aggregate functions.
- SQLite integration with Python.
- Transactions and atomic operations.

Exit criteria:
- Accounts, categories, and transactions persist between application runs.
- Database constraints protect data integrity.
- Account balances reconcile with transaction records.

## Sprint 4 — Budgeting

Objectives:
- Implement monthly budget management.

Tasks:
- Create and update category budgets.
- Aggregate expense transactions by category and period.
- Calculate utilization and remaining budget.
- Identify overspending.
- Test period boundaries and edge cases.

Exit criteria:
- Budget summaries reconcile with underlying transactions.
- Income and transfers are excluded from expense budget utilization.

## Sprint 5 — Mobile-First Web Application

Objectives:
- Expose core functionality through a responsive web interface.

Topics and tasks:
- FastAPI fundamentals.
- REST API design.
- Request and response validation.
- HTML, CSS, and JavaScript fundamentals.
- Responsive mobile-first interface.
- Frontend/backend integration.
- Appropriate error and empty states.

Exit criteria:
- User can perform core workflows through a mobile browser.
- API validation and business rules remain consistent.
- UI does not bypass backend financial validation.

## Sprint 6 — Financial Analytics

Objectives:
- Turn transaction records into useful financial information.

Tasks:
- Load data into Pandas.
- Clean and validate analytical datasets.
- Aggregate income and expenses.
- Analyze spending by category.
- Compare monthly financial activity.
- Build charts using Chart.js.
- Prepare synthetic datasets and optional Power BI reporting.

Exit criteria:
- Analytical outputs reconcile with the application database.
- Reports clearly identify the reporting period and metric definitions.
- No private user data is exposed in public demonstrations.

## Sprint 7 — Testing and Portfolio Release

Objectives:
- Improve reliability and prepare the project for public review.

Tasks:
- Unit tests for business logic.
- API and integration tests.
- Validation and edge-case tests.
- Documentation updates.
- Synthetic demo dataset.
- Screenshots or demonstration material.
- GitHub release notes.

Exit criteria:
- Core acceptance criteria pass.
- Setup instructions are reproducible.
- Public repository contains no secrets or personal financial records.
- Product limitations and future work are documented.

## Learning and Review Principles

- Understand requirements before coding.
- Explore official documentation and alternatives independently.
- Prefer small, explainable implementations.
- Share code for review after attempting the feature.
- Fix root causes rather than hiding errors.
- Add tests for important financial rules.
- Update documentation when product decisions change.

## Future Product Direction

Potential future capabilities:
- Debt and repayment tracking.
- Savings goals.
- Recurring transactions.
- Multi-currency support.
- PWA enhancements.
- PostgreSQL migration.
- More advanced financial analytics.
- Business finance and accounting concepts.

These are not commitments for the MVP. They should be prioritized based on user needs and implementation experience.

## Change Log

| Version | Change |
|---|---|
| 0.1 | Initial incremental development roadmap |

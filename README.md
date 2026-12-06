# FinCore Personal

**Take Control of Your Money.**

A mobile-first personal finance management and analytics application designed to help individuals track income, manage expenses, control budgets, and understand their financial health through data-driven insights.

## 1. Project Overview

FinCore Personal is a personal financial management application developed to solve everyday financial management problems.

The application aims to transform daily financial transactions into meaningful financial information that helps users make better financial decisions.

The project starts with individual financial management and is designed with the potential to evolve into a broader financial analytics platform.

## 2. Problem Statement

Many individuals receive regular income but lack clear visibility into their financial activities.

Common challenges include:

- Difficulty tracking monthly income and expenses.
- Lack of control over spending habits.
- Limited visibility into remaining monthly budgets.
- Difficulty monitoring financial obligations.
- Lack of historical financial analysis.

FinCore Personal aims to address these challenges through structured transaction management and financial analytics.

## 3. Product Vision

To empower individuals to understand, manage, and improve their financial conditions through accessible, accurate, and data-driven financial management.

**Core Philosophy:**

Every financial decision should be supported by clear and understandable financial data.

## 4. Target Users

**Initial Target:** Individual working professionals.

The first implementation will focus on a single-user experience, with the product owner serving as the initial user.

## 5. MVP Scope

The initial release focuses on six core modules:

| Module | Description |
|---|---|
| Dashboard | Financial overview and cash flow |
| Transactions | Income, expenses, and transfers |
| Categories | Financial transaction classification |
| Budgeting | Monthly budget management |
| Accounts | Bank accounts, cash, and e-wallets |
| Reports | Monthly financial summaries |

## 6. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend and financial logic |
| FastAPI | REST API development |
| SQLite | Initial relational database |
| SQL | Data management and querying |
| Pandas | Financial data processing |
| HTML, CSS, JavaScript | Mobile-first frontend |
| Chart.js | Interactive data visualization |
| Git & GitHub | Version control and portfolio |

## 7. Development Approach

The project follows an incremental, build-from-scratch approach.

Development stages:

1. Product discovery and documentation.
2. Python fundamentals.
3. Financial transaction engine.
4. SQL database integration.
5. Budget management.
6. Mobile-first web application.
7. Financial analytics and reporting.
8. Testing and portfolio release.

## 8. Financial Business Rules

The initial application follows a cash-basis personal finance approach.

- Income increases account balance.
- Expenses decrease account balance.
- Transfers move funds between accounts without being classified as income or expenses.
- Budget utilization is calculated from categorized expenses.
- Cash flow is calculated as total income minus total expenses.
- Financial reports must be traceable to recorded transactions.

## 9. Privacy & Security

FinCore Personal is designed to handle private financial information responsibly.

- Personal financial records must not be committed to public repositories.
- Synthetic data will be used for public demonstrations.
- Sensitive credentials must never be hardcoded.
- Database files containing actual personal transactions must remain local and excluded from Git.

## 10. Project Status

**Current Status:** Product Discovery & Initial Setup

This project is actively under development. Features, business requirements, and technical specifications may evolve as development progresses.

## 11. Long-Term Vision

FinCore Personal aims to establish a foundation for broader financial analytics capabilities, including advanced financial reporting, accounting logic, and enterprise financial management concepts.

---

*Built as a practical learning and portfolio project combining Finance, Business Logic, Python Programming, SQL, and Data Analytics.*

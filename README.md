# Personal Budget Tracker

A simple command-line budget tracker for recording income and expenses, reviewing transactions, and summarizing spending by category. The app uses Nigerian naira (₦) in its category breakdown.

## Requirements

- Python 3.8 or newer

No third-party packages are required.

## Run

From the project directory, start the program with:

```bash
python3 budget.py
```

## Usage

Choose an option from the menu:

1. **Add Income** — enter an income source, description, and amount.
2. **Add Expense** — enter an expense category, description, and amount.
3. **View All** — display all recorded transactions.
4. **Summary** — view total income, total expenses, and net balance.
5. **By Category** — view expenses grouped by category, including each category's share of total spending.
6. **Exit** — quit the program.

Transaction dates are set automatically to the current date. Enter amounts as numbers, for example `1250` or `1250.50`.

## Data storage

Transactions are held in memory while the program is running. They are not saved to a file or database, so they will be lost when you exit.

## Project files

- `budget.py` — command-line menu and application entry point.
- `utils.py` — transaction input and reporting functions.

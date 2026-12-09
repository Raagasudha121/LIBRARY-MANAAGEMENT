# Stacks: Library Borrowing Tracker

> Built by [Your Name] ([Your Roll No])

Stacks tracks who has borrowed which book and when it is due. Each loan is saved to `db.json`, so the history stays after you close the browser.

## Quick start

```bash
npm install
npm run api    # terminal 1: database API on port 3000
npm run dev    # terminal 2: app on port 5173
```

Open **http://localhost:5173**. Keep both terminals running.

## What you can do

- **See your history.** Every past and current loan appears in a table with its issue date, due date, return date, status and fine.
- **Find a book.** Search by title, author or category.
- **Borrow and return.** One click each. Available copies update automatically.
- **Stay on top of due dates.** Loans are marked Borrowed, Overdue or Returned, and the summary cards at the top show books on loan, overdue count and total fines.

## How the data is organised

The database has three lists that link together:

```
users  ──<  loans  >──  books
```

- A **user** can have many loans.
- A **book** can appear in many loans over time.
- A **loan** connects one user to one book and records the dates and any fine.

An empty `returnDate` means the book is still out.

## Default settings

Change these in `src/rules.js`:

| Setting | Default |
|---|---|
| Loan period | 14 days |
| Books per member | 3 |
| Late fine | Rs 2 per day |

## Viewing the raw data

With the API running, these links show the stored data in your browser:

- http://localhost:3000/users
- http://localhost:3000/books
- http://localhost:3000/loans
- http://localhost:3000/loans?userId=1 (one member's history)

## If something goes wrong

| Problem | Fix |
|---|---|
| Page says "Cannot reach the API" | Start `npm run api` and refresh |
| Port already in use | Close the old terminal, then start again |
| Want fresh sample data | Stop the API and replace `db.json` with your original copy |

## Built with

React, Vite, json-server and CSS.

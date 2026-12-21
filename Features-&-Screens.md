# 📱 Features & Screens

> [!NOTE]
> All data is stored locally in SQLite (`expense-tracker.db`) via Drizzle ORM, with reactive UI updates powered by `useLiveQuery`.

---

## 🏠 Home (`src/app/(tabs)/index.tsx`)

| Section | What It Shows |
| :--- | :--- |
| **📅 Month Switcher** | Navigate backward/forward across months with a quick **This month** jump pill |
| **💳 This Month Card** | Per-account **Income**, **Expenses**, and **Balance** (never summed across currencies) |
| **📊 Insights** | Category donut chart, daily spending bar chart, month-over-month delta, and 6-month cashflow trend |
| **🚩 Budget Alert** | Warns when monthly spending approaches or exceeds your budget limit |
| **➕ Expandable FAB** | Quick-action menu for **Add entry** (`/add`) or **Import statement** (`/import-statement`) |

---

## 🏦 Accounts (`src/app/(tabs)/accounts.tsx`)

- **Stacked Balance Cards**: Dedicated card per active account showing live balance, currency, and current-month `Income` / `Expenses`.
- **Quick Actions**: One-tap **Transfer**, **Add entry**, and **Import** buttons.
- **Multi-Month Opening Balances**: Each account supports independent opening balances per month (`account_opening_balances`):

```mermaid
flowchart LR
    Nov["Nov 2026\n(No entry → ₹0)"] -.->|"Isolated"| Dec["Dec 2026\nOpening: ₹30,910\nNet: -₹27,401.81\nClose: ₹3,508.19"]
    Dec -->|"Carries forward"| Jan["Jan 2027\nStart: ₹3,508.19"]
```

---

## 🔄 Transactions (`src/app/(tabs)/transactions.tsx`)

- Filter by **Month** (or **All months**), **Type** (`All`, `Expense`, `Income`, `Transfer`), **Account**, **Category**, and **Search**.
- Sort by newest/oldest date or highest/lowest amount.

---

## 🎯 Budgets (`src/app/budgets.tsx`)

- Accessible from the **Home** header (`🚩`) and budget alert cards.
- Supports both **Overall** monthly budgets and **Per-Account** monthly budgets with optional rollover.

---

## 💬 Chat (`src/app/(tabs)/chat.tsx`)

- Clean, keyboard-aware chat interface ready for local/RAG LLM integration (`src/features/chat/`).

---
⬅️ Back to **[[Home]]** · Next: **[[Bank Statement Import & AI Extraction]]** ➡️
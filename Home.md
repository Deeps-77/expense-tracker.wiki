# 💸 Expense Tracker — Documentation Wiki

> **Offline-first personal finance & statement-import mobile app** built with **Expo (React Native)**, **SQLite + Drizzle ORM**, and **Local AI (Ollama / OpenAI-compatible)**.

![Expo](https://img.shields.io/badge/Expo-SDK_58-000020?style=for-the-badge&logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-0.88-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Drizzle_ORM-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Tests](https://img.shields.io/badge/Jest-182_Passing-10B981?style=for-the-badge&logo=jest&logoColor=white)

---

## 🧭 Quick Navigation

| Page | Description |
| :--- | :--- |
| 📱 **[[Features & Screens]]** | Home dashboard, per-account balances, transactions, budgets, and chat UI |
| 📄 **[[Bank Statement Import & AI Extraction]]** | AI-first PDF parsing with automatic & manual template-mapping fallback |
| 🤖 **[[Local LLM Setup (Ollama)]]** | Connecting Ollama or OpenAI-compatible servers for statement parsing & chat |
| ⚙️ **[[Development & CI]]** | Local commands, Drizzle migrations, and GitHub Actions PR/Main checks |

---

## ✨ Core Highlights

- 🏦 **Per-Account Accounting** — Track Bank, Cash, Wallet, Credit Card, Investment, and Loan accounts independently without mixing currencies.
- 📅 **Multi-Month Opening Balances** — Set, edit, or remove opening balances for any month without corrupting earlier months.
- 🤖 **AI-Powered Statement Import** — Extracts transactions from PDF, Excel (`.xlsx`/`.xls`), and CSV statements with a one-tap fallback to column mapping.
- 🔒 **100% Local Data** — All transactions, accounts, budgets, and templates live in an on-device SQLite database.
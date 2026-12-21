# 📄 Bank Statement Import & AI Extraction

Import statements from **PDF**, **Excel (`.xlsx` / `.xls`)**, and **CSV** directly on-device (`src/app/import-statement.tsx`).

---

## 🧠 Extraction Pipeline

```mermaid
flowchart TD
    A["📂 Pick PDF / Excel / CSV"] --> B{"Format?"}
    B -->|"CSV / Excel"| C["📊 Table Parser\n(csv.ts / excel.ts)"]
    B -->|"PDF"| D["🤖 Primary: AI Extraction\n(pdfAi.ts)"]
    D -->|"Valid JSON rows"| E["🧩 Standardized Mapper\n(normalizeStatementRows)"]
    D -->|"Unconfigured / Error / 0 rows"| F["📐 Fallback: Template & Column Mapping\n(pdfLayout.ts / pdfColumns.ts)"]
    E --> G["✅ Review & Import"]
    F --> G
    E -.->|"User clicks 'Use template mapping instead'"| F
```

---

## ✨ Key Capabilities

| Feature | Details |
| :--- | :--- |
| **🤖 AI-First PDF Parsing** | Sends positioned PDF text chunks (`3,500` chars max) to your configured LLM and parses standardized JSON (`date`, `description`, `debit`, `credit`, `type`, `currency`). |
| **🛡️ Resilient JSON Recovery** | Automatically strips `<think>...</think>` blocks and code fences, fixes trailing commas, and recovers complete objects from truncated responses. |
| **📐 Template Mapping Fallback** | Recognizes `Deposits → Withdrawals` and `Withdrawals → Deposits` layouts, skips `Opening/Closing Balance` noise, and saves reusable per-account column templates. |
| **🔁 One-Tap Switching** | Even when AI succeeds, you can toggle **Use template mapping instead** or **Switch to AI** before importing. |

> [!TIP]
> Credits/Deposits are imported as **income** and Withdrawals as **expenses**. You can tap any `Cr`/`Dr` badge or category pill in the preview list before confirming the import.

---
⬅️ **[[Features & Screens]]** · Next: **[[Local LLM Setup (Ollama)]]** ➡️
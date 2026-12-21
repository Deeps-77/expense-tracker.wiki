# ⚙️ Development & CI

## 🛠️ Local Commands

| Command | Purpose |
| :--- | :--- |
| `npm start` | Start the Expo development server |
| `npm run lint` | Run ESLint (`expo lint`) including React Hooks & React Compiler checks |
| `npm run typecheck` | Run TypeScript typechecking (`tsc --noEmit`) |
| `npm test` | Run all **21 Jest test suites (182 tests)** |
| `npm run db:generate` | Generate Drizzle SQLite migrations from `src/db/schema.ts` |
| `npm run build:apk` | Build Android preview APK via EAS |

---

## 🚀 GitHub Actions CI (`.github/workflows/ci.yml`)

Triggered automatically on **every PR to `main`** and **every push/merge to `main`** (`ubuntu-latest`, Node.js `22`):

```mermaid
flowchart LR
    PR["PR / Push to main"] --> Checkout["Checkout & Node 22"]
    Checkout --> Install["npm ci"]
    Install --> Lint["npm run lint"]
    Lint --> Typecheck["npm run typecheck"]
    Typecheck --> Jest["npm test -- --ci\n(21 suites · 182 tests)"]
```

> [!TIP]
> In **GitHub Repo Settings → Branches**, add a branch protection rule for `main` and require the **Lint, Typecheck & Test** status check to pass before merging PRs.

---
⬅️ **[[Local LLM Setup (Ollama)]]** · Back to **[[Home]]** 🏠
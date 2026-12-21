# 🤖 Local LLM Setup (Ollama)

Configure your local or self-hosted model in **Settings → Local LLM** (`src/app/llm-settings.tsx`).

---

## 🔌 Supported Providers

| Provider | Endpoints Used | Typical Server URL |
| :--- | :--- | :--- |
| **🦙 Ollama** | `/api/tags`, `/api/chat` | `http://192.168.1.20:11434` (or `http://localhost:11434`) |
| **⚡ OpenAI-Compatible** | `/v1/models`, `/v1/chat/completions` | `http://192.168.1.20:11434/v1` (LM Studio, llama.cpp, vLLM, LocalAI) |

---

## 🛠️ Setup Steps

1. Open **Home → ⚙️ Settings → Local LLM**.
2. Select **Ollama** or **OpenAI-compatible**.
3. Enter your **Server URL** (if running on your PC and testing on your phone, use your PC's LAN IP and ensure Ollama listens on `0.0.0.0:11434`).
4. *(Optional)* Enter a Bearer **Password / API key** if your server requires auth.
5. Tap **Load models** to fetch installed models, pick one, and tap **Test connection**.

> [!IMPORTANT]
> **Reasoning / Thinking Models** (such as `Spark-X2.6`, `Qwen3`, or `DeepSeek-R1`) are supported out of the box—connection tests allocate `128` tokens and fall back to `thinking` / `reasoning` fields when `content` is empty.

---
⬅️ **[[Bank Statement Import & AI Extraction]]** · Next: **[[Development & CI]]** ➡️
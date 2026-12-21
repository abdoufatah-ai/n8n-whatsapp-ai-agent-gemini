# 🤖 n8n WhatsApp AI Sales & Support Agent (Google Gemini + PostgreSQL)

A production-ready **n8n AI Agent architecture** designed to automate customer support, sales, voice conversations, and receipt verification on **WhatsApp Cloud API** using **Google Gemini** and **PostgreSQL**.

---

### 🚀 Get the Complete Pro Version (Voice-to-Voice, Vision & Anti-Fraud)
Want the full, plug-and-play `.json` workflow with all 6 enterprise modules already wired and tested?


👉 **[Download the Full Pro Workflow on Payhip ($29 - PayPal & Card)](https://payhip.com/b/P5ZOC)**


👉 **[Download the Full Pro Workflow on Gumroad ($29)](https://abdoufatahlo.gumroad.com/l/whatsapp-ai-agent-n8n)**

---

### ✨ Feature Comparison: Free Starter vs. Full Pro Edition

| Feature | Free Starter (`starter-bot.json`) | Full Pro Edition (Gumroad) |
| :--- | :---: | :---: |
| **WhatsApp Cloud API Webhook & Reply** | ✅ | ✅ |
| **Google Gemini Text AI Responses** | ✅ | ✅ |
| **🎙️ True Voice-to-Voice (Audio Notes + Gemini TTS)** | ❌ | ✅ |
| **👁️ Computer Vision (Product & Receipt Analysis)** | ❌ | ✅ |
| **🛡️ Anti-Fraud Receipt ID Verification (PostgreSQL)** | ❌ | ✅ |
| **🧠 Persistent Long-Term Conversation Memory** | ❌ | ✅ |
| **🎟️ Built-in Free Trial & 30-Day Subscription Engine** | ❌ | ✅ |
| **Complete PostgreSQL / Neon SQL Schema + 5-Min Guide** | ❌ | ✅ |

---

### 🗄️ Database Architecture (PostgreSQL / Neon)
The full edition uses two lightweight PostgreSQL tables to manage long-term customer memory and prevent duplicate/fake payment receipts:

```sql
CREATE TABLE IF NOT EXISTS chat_history (
    id SERIAL PRIMARY KEY,
    user_phone VARCHAR(50) NOT NULL,
    role VARCHAR(20) NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS transactions (
    id SERIAL PRIMARY KEY,
    transaction_id VARCHAR(100) UNIQUE NOT NULL,
    user_phone VARCHAR(50) NOT NULL,
    amount DECIMAL(10, 2),
    status VARCHAR(30) DEFAULT 'verified',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

### 🛠️ Need Custom n8n Automation or Setup?
Need help deploying this on your server or building a custom AI workflow for your business?
📲 **[Contact me directly on WhatsApp](https://wa.me/221766362228)**

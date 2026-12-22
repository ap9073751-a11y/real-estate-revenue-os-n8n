# Real Estate Revenue OS — AI Lead & Sales Automation Suite (n8n)

An end-to-end **11-workflow AI automation system** built with **n8n, REST APIs/Webhooks, LLM APIs (Gemini/OpenAI), Supabase (`pgvector`), Google Workspace, Telegram, and AI Voice/WhatsApp integrations**.

Originally built to eliminate lead leakage for real estate and service businesses, the same architecture maps directly to **university admissions, student enquiry handling, customer support, HR, and internal reporting workflows**.

---

## Core Capabilities

- **Lead Capture & AI Scoring (`WF-1`):** Captures inbound leads via webhook/form, matches inventory using strict budget & location rules, scores intent (`HOT / WARM / COLD`) via AI, sends automated email responses, dispatches instant Telegram alerts, and triggers live outbound AI voice calls for hot leads.
- **Reply Stopper & Follow-Ups (`WF-2`, `WF-3`):** Automatically stops follow-up sequences once a lead replies or books a visit, and sends scheduled reminders to pending leads.
- **15-Minute SLA Blocker (`WF-6`):** Tracks untouched hot leads during working hours (`10 AM – 8 PM IST`), trims/cleans messy sheet data, retries transient API errors, and auto-reassigns overdue leads (max 2 reassigns).
- **PDF Brochure RAG Chatbot & Concierge (`WF-7`, `WF-8`, `WF-8B`):** Indexes PDF brochures into **Supabase Vector Store (`pgvector`)** for accurate Q&A. Powers website and WhatsApp Business AI concierges with live inventory lookup, Google Calendar visit booking, and a custom JavaScript EMI/stamp-duty calculator tool.
- **AI Voice Calling & Analytics (`WF-9`, `WF-10`):** Places automated outbound AI voice calls via Bolna AI with IST night DND protection (`9:00 AM – 8:30 PM IST`). Logs call status, duration, Hinglish summary, full transcript, and recording URL into Google Sheets + sends instant Telegram updates.
- **Executive Reporting & Error Monitoring (`WF-4`, `WF-5`, `WF-11`):** Sends weekly HTML pipeline & ROI email reports (confirmed vs. potential pipeline, source-wise CPL, SLA misses), 9 PM IST daily leakage summaries on Telegram, and global workflow error alerts.

---

## Tech Stack

- **Automation & Orchestration:** n8n, Webhooks, REST APIs, Cron Schedules, Error Workflows
- **AI / LLMs:** Google Gemini API, OpenAI API, Prompt Engineering, AI Agents, RAG
- **Database & Storage:** Supabase (`pgvector`), Google Sheets (CRM & Analytics), Postgres Chat Memory
- **Channels & Tools:** Gmail, Google Calendar, Telegram Bot API, WhatsApp Business Webhook (Wati/Twilio-ready), Bolna AI Voice
- **Scripting & Reporting:** JavaScript (n8n Code Nodes), HTML Email Templates, JSON Parsing

---

## Repository Contents

- `*.json` — Exported n8n workflow blueprints *(credentials removed)*
- Screenshots of live workflow canvases, HTML reports, chatbot interactions, and call logs

---

## Built By

**Aman Prasad** — AI Automation Builder  
Bhatpara, Kolkata, West Bengal  
Email: amanprasad00@gmail.com

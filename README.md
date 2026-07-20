<h1 align="center">🏠 PropIQ</h1>
<p align="center">
  <b>AI-Powered Property Management Platform</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python" alt="Python"/>
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react" alt="React"/>
  <img src="https://img.shields.io/badge/Supabase-FF4438?logo=supabase" alt="Supabase"/>
  <img src="https://img.shields.io/badge/Vercel-000000?logo=vercel" alt="Vercel"/>
  <img src="https://img.shields.io/badge/Telegram_Bot-26A5E4?logo=telegram" alt="Telegram"/>
  <img src="https://img.shields.io/badge/Google_Calendar-4285F4?logo=googlecalendar" alt="Google Calendar"/>
  <img src="https://img.shields.io/badge/Status-Production_Deployed-22c55e" alt="Status"/>
</p>

---

## 📋 The Problem

Property managers juggle dozens of tools — spreadsheets for rent tracking, separate calendar apps, text messages with tenants, paper invoices. Information is scattered, nothing is automated, and every month-end is a scramble.

## 💡 The Solution

PropIQ consolidates everything into one platform with a 24/7 AI agent. Property owners and managers can check on their portfolio, track payments, manage tasks, and get reports — all through a Telegram chat or web dashboard.

**Deployed for a NYC property manager overseeing 18 residential units across multiple buildings.**

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| **Property Dashboard** | Web dashboard with property overview, occupancy, lease status, and financial snapshots |
| **Tenant Management** | Full tenant lifecycle — applications, leases, payments, communication history |
| **Lease Tracking** | Automated lease expiration alerts, rent escalation reminders, document storage |
| **Google Calendar Sync** | Automatically syncs property events — inspections, maintenance, lease signings |
| **Automated Reporting** | Weekly and monthly financial reports generated and delivered via Telegram |
| **Task Management** | Create, assign, and track property-related tasks with deadlines and priorities |
| **24/7 Telegram AI Agent** | Ask about any property, tenant, or lease — get instant answers via chat |
| **Payment Tracking** | Record and monitor rent payments, late fees, security deposits |

## 🧱 Architecture

```
┌─────────────┐
│  Telegram   │◀────────┐
│  AI Agent   │         │
└─────────────┘         │
                        │
┌─────────────┐   ┌─────┴──────┐   ┌──────────────┐
│  Web UI     │───▶│  API Layer  │───▶│  Supabase    │
│  (React)    │   │  (FastAPI)  │   │  (Postgres)  │
└─────────────┘   └─────┬──────┘   └──────────────┘
                        │
                ┌───────▼────────┐
                │  Google        │
                │  Calendar API  │
                └────────────────┘
```

## 🛠 Tech Stack

- **Backend:** Python (FastAPI) + Node.js
- **Database:** Supabase (PostgreSQL)
- **Frontend:** React + Tailwind CSS
- **Hosting:** Vercel + DigitalOcean VPS
- **AI Agent:** Local LLM (Hermes Agent framework)
- **Calendar:** Google Calendar API
- **Notifications:** Telegram Bot API
- **Deployment:** Systemd + Cloudflare Tunnel

## 🚀 Status

**🟢 Production deployed** — actively serving a NYC property manager with 18 units.

## 📸 Screenshots

![Property Dashboard](screenshots/propiq-overview.png)
*Property management dashboard — portfolio overview with key metrics.*

📹 **Demo video:** [View full walkthrough](docs/demo.mp4)

> *Note: Dashboard requires authentication. Screenshots from live demo environment.*

*Screenshots coming soon.*

---

## 🏁 Getting Started

```bash
git clone https://github.com/terryhuangjr-lgtm/propiq.git
cd propiq

# Backend setup
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Frontend setup
cd frontend
npm install
npm run dev
```

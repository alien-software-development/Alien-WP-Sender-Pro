# 🛸 Alien WP Sender Pro — Enterprise WhatsApp Automation & Marketing Suite

<p align="center">
  <img src="https://raw.githubusercontent.com/alien-software-development/Alien-WP-Sender-Pro/main/assets/banner.jpg" alt="Alien WP Sender Pro Enterprise Banner" width="100%" />
</p>

<p align="center">
  <a href="https://aliensoftwaredevelopment.com"><img src="https://img.shields.io/badge/Official_Website-aliensoftwaredevelopment.com-0284c7?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website" /></a>
  <a href="https://github.com/alien-software-development/Alien-WP-Sender-Pro/releases/latest"><img src="https://img.shields.io/badge/Release-v2.5.0_Enterprise-10b981?style=for-the-badge&logo=windows&logoColor=white" alt="Release" /></a>
  <a href="https://wa.me/8801710978997"><img src="https://img.shields.io/badge/WhatsApp_Hotline-%2B8801710978997-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp Hotline" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows_10_|_11_(64--bit)-blue.svg?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/Architecture-100%25_Self--Contained-purple.svg?style=flat-square" alt="Self-Contained" />
  <img src="https://img.shields.io/badge/Web_Console-Responsive_UI_%2B_API_Auth-0ea5e9?style=flat-square" alt="Web Console" />
  <img src="https://img.shields.io/badge/License-Commercial_Enterprise-orange.svg?style=flat-square" alt="License" />
</p>

---

## 🌟 Executive Overview

**Alien WP Sender Pro** is a high-performance, enterprise-grade desktop & web-enabled WhatsApp automation solution designed for high-throughput WhatsApp marketing, lead generation, protected REST API integration, and 24/7 autonomous AI customer engagement.

Engineered with a **100% self-contained architecture**, the software runs immediately on any fresh Windows computer without requiring manual .NET installation.

---

## 🏗️ Enterprise System Architecture

```mermaid
flowchart TD
    subgraph UI[" 🖥️ Alien WP Sender Pro (Windows Desktop + Responsive Web Console) "]
        A1["📊 Bulk Campaign Manager & Dynamic Variable Mapper"]
        A2["🗺️ Google Maps B2B Lead Extractor & Verified Scraper"]
        A3["🤖 AI Copywriter & Spintax Tone Polisher"]
        A4["🔐 Dynamic App API Auth Key & Web User Management"]
        A5["🔍 Real-Time WhatsApp Number Filter & Group Extractor"]
    end

    subgraph ENGINE[" ⚙️ Anti-Ban Warm-Up & Human Jitter Engine "]
        B1["⏱️ Randomized Dynamic Delay (4s - 12s)"]
        B2["☕ Batch Cooling Intervals & Sleep Cycles"]
        B3["🔄 Multi-Level Spintax Randomizer {Hi|Hello|Dear}"]
        B4["⌨️ Typing Presence Simulator ('composing' state)"]
    end

    subgraph GATEWAY[" 🚀 Local Gateway Server (Protected API + Web UI) "]
        C1["🌐 Responsive Web Console (Login / App Auth Key + CRUD Users)"]
        C2["📡 Protected REST API (/send-message, /status, /groups, /api/v1/chat)"]
        C3["📩 Multi-Modal Event Dispatcher (Text, Ephemeral, Audio, Image, Calls)"]
        C4["🔄 Auto-Reconnect & Keep-Alive Daemon"]
    end

    subgraph AI[" 🤖 24/7 Autonomous AI Agents & n8n Engine "]
        D1["🧠 Direct Multi-Provider AI (Gemini, Groq, OpenAI, Claude, DeepSeek, Ollama, Offline)"]
        D2["🌐 n8n Multi-Modal Autonomous Workflow (Auto X-API-Key)"]
        D3["📊 Live Google Sheet Product Catalog Sync"]
    end

    subgraph WA[" 🌐 Official WhatsApp Network "]
        E1["📲 Recipient Devices (Mobile / Web / Desktop)"]
    end

    UI --> ENGINE
    ENGINE --> GATEWAY
    GATEWAY <--> WA
    GATEWAY -->|Forward Incoming Events| AI
    AI -->|Execute Autonomous Replies| GATEWAY
```

---

## 📊 Feature Comparison Matrix

| Feature / Capability | Standard WhatsApp Senders | Alien WP Sender Pro Enterprise |
| :--- | :---: | :---: |
| **Engine Core** | Browser Automation (Slow/Resource Heavy) | Native High-Speed Socket Protocol |
| **Web Interface & Mobile Access** | ❌ Desktop Only | ✅ Responsive Web Console (Login / Auth Key + User CRUD) |
| **REST API Protection** | ❌ Unprotected Localhost | ✅ Dynamic `X-API-Key` / Bearer Token Rotation |
| **Anti-Ban Protection** | Fixed Static Delays | Dynamic Human Jitter + Typing State Simulation |
| **B2B Lead Extractor** | ❌ Requires Separate Paid Tool | ✅ Integrated Google Maps Scraper with Phone/Email |
| **24/7 Multi-Modal AI Agent** | ❌ Keyword Match Only | ✅ Multi-Provider AI Agents & n8n (Text, Voice, Images, Calls) |
| **Multi-Media Attachments** | Single File per message | ✅ Unlimited Images, Videos, PDFs, Docs, Audio |
| **WhatsApp Number Verifier** | ❌ Paid 3rd-party API | ✅ Built-in Real-Time Socket Prober |
| **Offline Portability** | ❌ Requires .NET Setup | ✅ 100% Self-Contained Standalone Distribution |
| **Monthly Subscription Fees** | ❌ $30 – $100 / month | ✅ Zero Monthly Fees (Lifetime License) |

---

## 🌟 Core Capabilities & Visual Highlights

### 1. 🌐 Responsive Web Console, API Auth Key & User Management
- **Access Anywhere on Desktop or Mobile**: Open `http://localhost:3000/` (or your LAN IP) for live QR pairing, direct messaging, number verification, group participant extraction, AI auto-reply tuning, and live AI chat testing.
- **Dual Login Protection**: Authenticate with **Username & Password** (default `admin` / `admin123` — change immediately after first login) or directly with your **App API Auth Key**.
- **Dynamic Key Rotation**: Generate or regenerate your `awp_...` key anytime inside **Settings → AI Settings** or in the Web Console (`Security / API Key`).
- **Role-Based User Management**: Admins can **Create, Edit, Enable/Disable, and Delete** console user accounts (`admin` / `operator`) directly from the Web UI.

---

### 2. 💬 High-Speed Bulk Campaign Dispatcher & Anti-Ban Engine
- **Dynamic Human Jitter**: Sends each message with randomized delay intervals (e.g. 4s – 12s) to mimic real human behavior.
- **Batch Cooling Cycles**: Automatically pauses sending after a configurable number of messages to prevent account bans.
- **Typing State Simulation**: Broadcasts `'composing'` status to WhatsApp before message delivery.
- **Dynamic Tags & Spintax**: Supports dynamic merge tags (`{{Name}}`, `{{Company}}`, `{{InvoiceNo}}`) and nested Spintax (`{Hi|Hello|Dear} {Name}`).

---

### 3. 🗺️ Integrated Google Maps B2B Lead Extractor
- Search targeted keywords (e.g. *Real Estate Agencies in Dhaka*, *Pharmacies in Dubai*, *Restaurants in London*).
- Extracts business names, verified telephone numbers, emails, addresses, rating, and website URLs.
- **1-Click Export**: Export directly to CSV/Excel or load straight into active broadcast campaigns.

<p align="center">
  <img src="https://raw.githubusercontent.com/alien-software-development/Alien-WP-Sender-Pro/main/assets/Scr.png" alt="Alien WP Sender Pro Desktop GUI" width="95%" />
</p>

---

### 4. 🤖 24/7 Multi-Modal Autonomous AI Sales & Support Agents
- **Universal Modality Ingestion**: Handles standard texts, disappearing/ephemeral messages, voice notes, images/screenshots, documents, and incoming WhatsApp calls.
- **Multi-Provider AI Engines**: Supports **FreeLLMAPI**, **Groq**, **Google Gemini**, **OpenRouter**, **Mistral AI**, **Ollama Local**, **DeepSeek**, **OpenAI**, **Anthropic Claude**, **Custom OpenAI-Compatible APIs**, and a zero-key **Smart Built-in Offline Agent**.
- **n8n Multi-Modal Automation**: Ready-to-import `n8n_whatsapp_ai_workflow.json` with automatic `X-API-Key` gateway authentication and Live Google Sheets catalog sync.

<p align="center">
  <img src="https://raw.githubusercontent.com/alien-software-development/Alien-WP-Sender-Pro/main/assets/N8N_workflow_demo.jpg" alt="n8n Multi-Modal AI Auto-Reply Workflow" width="95%" />
</p>

---

### 5. 🏢 Enterprise Companion Systems & Modules
- **ZKTeco Biometric Attendance Hub**: Push ADMS cloud integration with automated WhatsApp late/absent notifications.
- **Multi-Store POS & Inventory**: Retail billing, thermal printing, and multi-branch inventory tracking.
- **SMS & OTP Broadcaster**: Transactional OTP gateway supporting GP, Robi, Banglalink, Teletalk, and global Twilio channels.

---

## 📥 Official Distribution & Downloads

Download the latest verified release directly from our [**GitHub Releases**](https://github.com/alien-software-development/Alien-WP-Sender-Pro/releases/tag/v2.5.0):

| Package Name | File Format | File Size | Setup Type | Direct Download Link |
| :--- | :---: | :---: | :---: | :--- |
| **Alien WP Sender Pro Setup Wizard** | `.exe` | ~242 MB | Single-File Windows Installer | [📥 Download Setup Wizard](https://github.com/alien-software-development/Alien-WP-Sender-Pro/releases/download/v2.5.0/Alien_WP_Sender_Pro_v2.5.0_Setup.exe) |
| **Alien WP Sender Pro Portable Edition** | `.zip` | ~83 MB | Zero-Install Portable Archive | [📥 Download Portable ZIP](https://github.com/alien-software-development/Alien-WP-Sender-Pro/releases/download/v2.5.0/Alien_WP_Sender_Pro_v2.5.0_Portable.zip) |

> [!IMPORTANT]
> **100% Self-Contained Distribution:** Both distribution packages bundle the .NET 7 Win-x64 runtime, Gateway Server, Web Console UI, and Documentation. No manual .NET installation is needed on target Windows machines.

---

## 💻 System Specifications

- **Operating System:** Windows 10, Windows 11, Windows Server 2016 / 2019 / 2022 (64-bit)
- **Processor:** Dual-Core 2.0 GHz or higher (Intel / AMD)
- **Memory (RAM):** 4 GB RAM minimum (8 GB recommended for heavy scraping)
- **Storage Space:** 600 MB free hard disk space
- **Connectivity:** Standard Internet connection for WhatsApp socket communication

---

## 📦 Transparent Commercial Licensing & Pricing

| License Package | Price (BDT) | Price (USD) | Scope & Inclusions |
| :--- | :---: | :---: | :--- |
| **Lifetime License** *(Software Only)* | **10,000 BDT** | **$90 USD** | Unlimited Bulk WhatsApp Sender + Responsive Web Console + Google Maps Scraper + Real-Time Number Verifier + Free Lifetime Updates + VIP Priority Support + Protected REST API Access |
| **n8n AI Workflow Setup** *(Add-on / Service)* | **5,000 BDT** | **$45 USD** | Complete n8n Multi-Modal AI Auto-Reply Bot Configuration + LLM Integration + Google Sheets Live Catalog Sync + Server Deployment & Webhook Binding |
| **Complete Enterprise Bundle** *(Best Value)* | **15,000 BDT** | **$135 USD** | **Lifetime Software License + Full n8n AI Setup & Turnkey Deployment** + Dedicated 1-on-1 Onboarding & Custom Prompt Engineering |

👉 **[View Live Google Sheets Catalog & Feature Breakdown](https://docs.google.com/spreadsheets/d/1l_LpDLf68Esvvl2LNlL3-wf3pviJd00aOVVTeZpoJ1E/edit?usp=sharing)**

---

## 📞 24/7 Enterprise Sales & Technical Support

- **🌐 Official Website:** [https://aliensoftwaredevelopment.com](https://aliensoftwaredevelopment.com)
- **📱 Direct Hotline / WhatsApp:** **`+8801710978997`** (👉 [Click to Chat on WhatsApp](https://wa.me/8801710978997))
- **💻 Instant Live Demo:** Available daily via AnyDesk / TeamViewer.
- **💳 Accepted Payment Methods:** bKash (Personal/Merchant), Nagad, Rocket, Bank Wire Transfer, Visa / Mastercard, and USDT (Crypto TRC-20).

---

<div align="center">

**Developed with ❤️ by [Alien Software Development](https://aliensoftwaredevelopment.com)**  
*Transforming Businesses with Intelligent Software & Enterprise Automation.*

</div>

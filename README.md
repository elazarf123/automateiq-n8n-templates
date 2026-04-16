# 🤖 AutomateIQ — n8n Automation Templates

**Production-ready n8n workflows built for AI-first businesses.**

This repository contains a curated set of plug-and-play automation workflows covering lead generation, AI agents, content marketing, email automation, and business operations. Each template is built to be imported directly into n8n and customized in minutes.

> Built by [AutomateIQ](https://automateiq.app) — we help businesses eliminate repetitive work through AI-powered automation.

---

## 📂 Template Categories

### 🎯 Lead Generation
Automated systems to find, qualify, and route leads without manual research.

| Template | Description |
|---|---|
| [Lead Generation Using Google Maps](./lead-generation/Lead%20Generation%20Using%20Google%20Maps.json) | Scrapes Google Maps for local businesses by niche + location, outputs structured lead list with name, phone, website, and rating |
| [Lead Generation using Apollo](./lead-generation/Lead%20Generation%20using%20Apollo.json) | Connects to Apollo.io API to pull targeted B2B leads by industry, title, and company size — fully enriched and export-ready |
| [Apollo Simple Lead Scraper](./lead-generation/Apollo%20Simple%20Lead%20Scraper.json) | Lightweight Apollo scraper for quick prospect lists, ideal for daily outreach batches |

---

### 🤖 AI Agents
Autonomous AI agents that handle customer interactions, bookings, and research end-to-end.

| Template | Description |
|---|---|
| [AI Voice Agent — Booking Appointments](./ai-agents/AI%20voice%20Agent%20-%20booking%20appointments.json) | Voice-enabled AI agent that handles inbound appointment requests, checks availability, and confirms bookings automatically |
| [Customer Service System](./ai-agents/Customer%20Service%20System.json) | Full AI customer support pipeline — triages tickets, resolves common questions with GPT, escalates complex issues to humans |
| [WhatsApp AI Agent — Customer Support & Sales](./ai-agents/WhatsApp%20AI%20Agent%20Customer%20Support%20%26%20Low-Ticket%20Sales%20Agent%20Audio.json) | WhatsApp-native AI agent that handles support queries and low-ticket sales conversations with audio message support |
| [Human-in-the-Loop AI Agents](./ai-agents/Human%20in%20the%20loop%20AI%20Agents.json) | Multi-agent workflow with a human approval checkpoint — perfect for sensitive workflows like contracts, replies, or content before publishing |

---

### 📣 Content & Marketing
Automated content pipelines that generate, schedule, and post across platforms.

| Template | Description |
|---|---|
| [Social Media Autoposting](./content-marketing/Social%20Media%20Autoposting.json) | End-to-end pipeline: pulls content ideas → GPT writes posts → auto-schedules across LinkedIn, Instagram, and Facebook |
| [AI LinkedIn Post Machine](./content-marketing/AI%20LinkedIn%20Post%20Machine.json) | Generates high-engagement LinkedIn posts from a topic or URL, formats for virality, and queues for posting |
| [SEO Agent — Keyword Research & Article Creation](./content-marketing/SEO%20Agent%20for%20Keyword%20Research%20Article%20Creation.json) | AI SEO agent that researches target keywords, analyzes SERPs, and produces a full SEO-optimized article draft |
| [Create Image Ads](./content-marketing/Create%20Image%20Ads.json) | Generates on-brand ad creatives using AI image generation from a product brief — outputs ready-to-use ad images |

---

### 📧 Email Automation
AI-powered email systems that classify, respond, and follow up at scale.

| Template | Description |
|---|---|
| [AI Automation — Manage & Classify Gmail](./email-automation/AI%20Automation%20Manage%20and%20Classify%20Gmail%20Emails.json) | Reads your inbox, classifies emails by type (lead, support, spam, urgent), applies labels, and drafts context-aware replies |
| [Team of Email AI Agents](./email-automation/Team%20of%20Email%20AI%20Agents.json) | Multi-agent email system with specialized agents for research, drafting, and review — produces human-quality email responses at scale |

---

### ⚙️ Operations
Backend automation that saves hours weekly on reporting, invoicing, and project management.

| Template | Description |
|---|---|
| [Monthly Invoice Summarizer](./operations/Monthly%20Invoice%20Summarizer.json) | Pulls invoices from Gmail/Google Drive, extracts line items with AI, and generates a monthly revenue summary spreadsheet |
| [Notion + Slack Tasks](./operations/Notion%20%2B%20Slack%20Tasks.json) | Syncs tasks between Notion and Slack in real-time — create a task in Notion, get a Slack alert; reply in Slack, task gets updated |

---

## 🚀 How to Use These Templates

1. **Copy the JSON** — Click any template file above and copy its raw content
2. **Open n8n** — Go to your n8n instance (cloud or self-hosted)
3. **Import workflow** — Click `+` → `Import from JSON` → paste the JSON
4. **Add credentials** — Connect your accounts (Google, OpenAI, Slack, etc.)
5. **Activate** — Toggle the workflow on and you're live

---

## 🏗️ Stack These Workflows

These templates are designed to work together. A high-converting agency stack looks like:

```
Google Maps Lead Gen → Apollo Enrichment → AI LinkedIn Post Machine
                                         ↓
                              Gmail AI Classifier → Team of Email Agents
                                         ↓
                              AI Voice Agent → Customer Service System
```

---

## 💼 Need Custom Automations?

These are starter templates. At **AutomateIQ** we build custom automation systems tailored to your exact business workflows — from CRM integrations to fully autonomous AI agents.

📩 **Book a free automation audit:** [automateiq.app](https://automateiq.app)

We typically save clients 15–30 hours/week and help agencies deliver results at 5x the speed.

---

## 📜 License

Templates are provided as-is for educational and commercial use. Attribution appreciated but not required.

---

*Star ⭐ this repo if it saves you time. Follow for new templates every week.*

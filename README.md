# prestige-concierge
24/7 WhatsApp store assistant for Prestige Xclusive Adyar built with Google ADK, FastMCP, Cloud Run &amp; Supabase.

# Ananya — Prestige Xclusive Adyar WhatsApp Assistant
**Project Scope & Master Roadmap**  
**Last Updated:** December 26, 2026

## 1. What We Are Building (In Plain English)
**Ananya** is a 24/7 WhatsApp store assistant for **Prestige Xclusive, Adyar (Chennai)**.  
Her job is to answer customer questions instantly in the customer's own language (English, Tanglish, Tamil, Hindi, etc.), guide them on repairs and spare parts, share accurate prices and offers, and—in later versions—help close sales and assist walk-in customers right inside the store.

## 2. How We Got Here (Pivot History)
- **2025:** First attempt using **Rasa** (did not reach production).
- **September 2026:** Started prototyping with **n8n workflows** to connect WhatsApp and store data.
- **Late November – December 2026:** Abandoned n8n and rebuilt everything using **Google ADK (Agent Development Kit) + FastMCP** hosted on **Google Cloud Run**, connected to **Supabase** and the **Meta WhatsApp Cloud API**. Moved multilingual/Tanglish mirroring into `v1.0` because the newer Gemini/ADK stack handles it naturally out of the box.

## 3. What Is LIVE Right Now (`v1.0` + `v1.0.1` Hotfix)
Hosted 24/7 on Google Cloud Run (`prestige-store-agent`, region `us-central1`) on live number **+91 89398 04058**. Runs even when the laptop is off.
- **Store FAQs:** Store hours (10 AM – 8 PM), Adyar directions, phone (`+91-44-24464979`).
- **Service & Repair Routing:** T. Nagar Regional Service Center for new/defect issues, weekly Thu/Fri HO technician visits for older items, Gas Stove/Chimney helpline, and E0/E1 induction guide + Instagram reel link.
- **Multi-Turn Memory:** Remembers the current conversation (`chat_history`).
- **Language Mirroring:** Replies in English, Tanglish, Tamil script, Hindi, etc., matching the customer's style.
- **WhatsApp Business Profile:** Ananya avatar, description, Facebook link, Instagram link (`@ananya_prestigexclusiveadyar`), welcome & closing store photos.
- **v1.0.1 Hotfix (Live Dec 26, 2026):**
  - Increased `McpToolset` timeout from `5.0s` to `30.0s` so catalog tools don't drop out on Cloud Run cold starts.
  - Tightened `SCOPE` guardrail to politely redirect off-topic small talk/flirting back to store topics.
  - Tightened `ANTI-HALLUCINATION` guardrail so Ananya never flatly denies an unlisted Prestige model and instead directs the user to call the store.

### Known Limitations in v1.0.1
- **No full product catalogue / pricelist parsed yet.**
- **No live in-store shelf stock (ERP) sync.**
- **No online ordering or payment flow.**
- **No voice-note replies yet.**
- **No automated HO PDF/PNG offer ingestion yet.**

## 4. Master Roadmap & Realistic Timelines

*(Note: Timelines generally assume ~1–2 focused hours per day alongside testing.)*

| Release | Status | What Goes Live | Realistic Timeline |
| :--- | :--- | :--- | :--- |
| **v1.0 + v1.0.1** | Live | Core Store Concierge on Google ADK + FastMCP + Cloud Run + Supabase + Meta WhatsApp. FAQs, service routing, E0/E1 induction guide, chat memory, Tanglish/English mirroring, profile photos, 30.0s MCP timeout, and scope/anti-hallucination guardrails. | Completed (Dec 26, 2026) |
| **v1.1 — Smart Pricing, Logger & Core Tracking** | In Progress (~70%) | **Done:** HO Excel pricelist parser (`store_pricelist` 3,546 rows, `exchange_prices` 3,431 rows, 891 liquidation flags), MCP lookup tools, Winter Carnival rules (valid through Jan 15, 2027), exchange disclaimers, and value-positioning prompt deployed. **Remaining:** `main.py` passive logging (`chat_history`, `contacts`, `fallback_logs`, `bot_feedback` env check), basic WhatsApp HITL alert, and Google Business Review link on happy close. | 1 – 2 days left |
| **v1.2 — Automated Offers, Windows Sync & Multi-Store Ready** | Planned | Daily 1:00 PM Windows Task Scheduler sync, batch pipeline for HO PDF/PNG offers into `active_offers`, dynamic `stores` table lookup using Meta's `phone_number_id`, and opt-in warranty/gasket reminder capture. | 4 – 6 days |
| **v1.3 — In-Store QR Multilingual Concierge** | Planned | Printed counter QR code with pre-filled WhatsApp text to auto-tag `source = in_store_qr`. Walk-in customers speak naturally in any Indian language; HITL relay notifies staff to pull the item from the stockroom. | 2 – 4 days |
| **v2.0 — 15-Hero Catalogue, 2-Hr Delivery, Coupon Scanner & ERP Sync** | Planned | WhatsApp Catalogue (15 hero items), live ERP stock sync, 2-hour local delivery flow (free above ₹3,000 via Rapido/Uber Parcel), mobile counter QR coupon scanner page (2%–3% discount calculation + auto-redeem), and voice-note input/output. | 2 – 3 weeks |
| **v2.1 — SEO / AEO & Competitor Insights (Growth Track)** | Planned | Scheduled Cloud Run job pulling local insights and search terms, syncing structured JSON knowledge bases to Supabase + Google Business Profile / Cloudflare static pages. | 1 – 2 weeks |
| **v2.2 — Multi-Tenant Store Owner Dashboard & Live Viewer** | Planned | Real-time web dashboard over Supabase (any date range, any store): leads, happy/sad/abandoned chats, source breakdown (Instagram, WhatsApp Status, Google Maps, QR), orders & courier status, net profit summary, 2%–3% coupon usage, unanswered logs, and a live read-only Ananya chat viewer. | 2 – 3 weeks |
| **v3.0 — Accessibility Track** | Parking Lot | Speech-impaired in-store assist mode (tap/button quick-replies) followed by visually impaired voice-first guidance. | Future |

- **v1.0.2 — Welcome Scaffolding & Feedback (Dec 28, 2026):**
  - Added interactive WhatsApp Reply Buttons (`Timings & Location`, `Service / Repair`, `What can I ask?`) and a List Menu with English, Tamil/Tanglish, and Telugu starter prompts.
  - Added zero-LLM-cost webhook interception for `👍 Helpful` / `👎 Needs work` feedback buttons, logged directly to Supabase `public.bot_feedback`.

- ## 5. Infrastructure & Business Snapshot
- **Cloud Run Services (`us-central1`):** `prestige-store-agent`, `prestige-mcp-server`
- **Live WhatsApp Number:** `+91 89398 04058`
- **Supabase Tables:** `chat_history` (session/memory), `bot_feedback` (👍/👎 ratings)
- **SaaS Brand & Entity:** LinguaPing (by Smart Concierge)
- **Pricing Model:** ₹999–₹1,999/mo base SaaS (>85% gross margin within Meta's 1,000 free monthly service replies; Meta charges beyond 1,000 replies or for templates billed at actuals)
- **Milestones:** NSRCEL application submitted (`KOTA-056056`, Dec 27, 2026) | Chennai store pilots pitching Jan 14, 2027

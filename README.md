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

| Release | What Goes Live | Realistic Timeline |
| :--- | :--- | :--- |
| **v1.0 + v1.0.1** (Live) | Core Store Concierge on Google ADK + FastMCP + Cloud Run + Supabase + Meta WhatsApp. FAQs, service routing, E0/E1 induction guide, chat memory, Tanglish/English mirroring, profile photos, `30.0s` MCP timeout, and scope/anti-hallucination guardrails. | **Completed** (Dec 26, 2026) |
| **v1.1** — Smart Pricing, Logger & Core Tracking | Python parser for monthly/bi-monthly HO Excel pricelist into `store_pricelist`. Plain-English labels (**MRP**, **Offer Price / MOP**, Exchange tiers, Chimney Combi). Unanswered logger + basic WhatsApp HITL alert (*e.g., "keep store open 15 mins late"*). **Passive Supabase logging** for `source`, `purchase_intent`, and `abandoned` chats (pull-marketing analytics only). | **3 – 5 days** |
| **v1.2** — Automated Offers & Multi-Store Ready | Batch pipeline to ingest unstructured HO **PDF/PNG** offers into `active_offers`. Dynamic `stores` table lookup using Meta's `phone_number_id` (replaces hardcoded `prestige_adyar`). | **4 – 6 days** |
| **v1.3** — In-Store QR Multilingual Concierge | Printed counter **QR code** with pre-filled WhatsApp text to auto-tag `source = in_store_qr`. Walk-in customers speak naturally in any Indian language; **HITL relay** notifies store owner/staff in Tamil/English to pull the item from the stockroom. | **2 – 4 days** |
| **v2.0** — 15-Hero Catalogue, 2-Hr Delivery, ERP Sync & Vouchers | WhatsApp Catalogue (15 hero items), live **store ERP stock sync**, 2-hour local delivery order flow, time-bound **3% discount vouchers** with redemption tracking, and **voice-note** input/output. | **2 – 3 weeks** |
| **v2.1** — SEO / AEO & Competitor Insights (Growth Track) | Separate scheduled Cloud Run job that pulls local competitor insights and search terms, builds structured **JSON knowledge bases**, and syncs to Supabase + Google Business Profile / Cloudflare static pages to drive **organic pull traffic** to the bot. | **1 – 2 weeks** |
| **v2.2** — Store Owner Dashboard (Enterprise UI) | Real-time web dashboard over Supabase showing: live conversations & HITL approval queue, orders received, 3% voucher usage, fallback/unanswered logs, and funnel analytics (initiated, purchase intent, abandoned, source breakdown). | **1 – 2 weeks** |
| **v3.0** — Accessibility Track (Parking Lot) | **Speech-impaired** in-store assist mode (tap/button + visual quick-reply flows) first, followed later by **visually impaired** voice-first guidance. | **Future** |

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

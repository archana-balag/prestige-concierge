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

## 4. Master Roadmap (What Is Left to Build)

### v1.1 — Smart Pricing, Plain-English Labels & Unanswered Logger (~3–5 days)
- **HO Excel Pricelist Parser:** Build a Python script to convert the monthly/bi-monthly HO Excel sheet (e.g., `Pricelist01122026.xlsx`) into a clean `store_pricelist` table in Supabase.
- **Customer-Friendly Pricing:** Translate internal store jargon into plain English when talking to customers:
  - Quote **MRP** (*Maximum Retail Price*) and **Offer Price / MOP** (*Maximum Offer Price — the store's selling price*), plus clear **Exchange Price** tiers and Chimney Combi prices.
- **Unanswered Question Logger + Basic HITL Alert:** Log questions Ananya cannot answer (e.g., *"Can you keep the store open 15 minutes late?"*) and notify the store owner via WhatsApp.

### v1.2 — Automated Offers & Multi-Store Ready (~3–5 days)
- **Unstructured HO Offer Ingestion:** Simple upload/batch pipeline that reads **PDFs or PNGs** sent by HO (with or without the pricelist) and extracts ongoing offers/exchange schemes into a structured `active_offers` table so Ananya always gives consistent, structured answers.
- **Multi-Store Ready:** Replace the hardcoded `prestige_adyar` value with a dynamic `stores` table lookup using Meta's `phone_number_id`, so onboarding Store #2 takes minutes.

### v1.3 — In-Store QR Multilingual Concierge (Mom's Feature) (~2–4 days)
- Print and stick a **QR code at the store counter** that opens WhatsApp with Ananya.
- Helps walk-in customers who speak Hindi, Telugu, or other languages ask questions in their own language when staff face a language barrier.
- Includes a **Human-in-the-Loop (HITL) staff relay**: notifies store staff/owner in Tamil/English what the walk-in customer is looking for so they can assist smoothly.

### v2.0 — 15-Hero Catalogue, 2-Hour Delivery, ERP Sync & Vouchers (~2–3 weeks)
- **WhatsApp Catalogue (15 Hero Products):** Connect the top 15 fast-moving items for quick browsing and booking.
- **Store ERP Stock Sync:** Connect Ananya to the store's ERP/inventory system so online bookings and stock checks reflect real shelf availability.
- **2-Hour Delivery Order Flow:** Simple order placement and confirmation workflow for local Adyar deliveries.
- **Smart Discount Vouchers:** Offer time-bound **3% discount voucher codes** to nudge undecided customers to visit or buy, and track voucher redemptions in-store so you know how many sales Ananya directly drove.
- **Voice Notes:** Interpret customer voice messages and reply with voice notes in their language/accent.

### Future / Long-Term Ideas (Parking Lot — Do Not Build Yet)
- Accessibility features for visually impaired customers.

# HouseSmart — Scan Service

**Service:** Receipt & Bill Scanning — Core Engine
**Version:** 2.0
**Status:** Ready for Development — POC Phase
**Stack:** Supabase Edge Functions (Deno) · Gemini 2.0 Flash · Claude Haiku 4.5 (fallback) · Supabase Storage · PostgreSQL

> See [ARCHITECTURE.md](./ARCHITECTURE.md) for the full system design, component inventory, and sequence diagrams.

---

## What This Service Does

Takes a photo of any receipt or bill. Returns fully structured JSON — merchant, date, every line item, subtotal, GST, total — in under 5 seconds. Stores the result and notifies downstream services asynchronously.

Every other HouseSmart service (Nutrition, Shopping List, Price Scout) is a downstream consumer of data produced here. This is the service to get right first.

---

## Pipeline (v2 — Single-Step Vision)

**Previous approach (expensive, two API calls):**
```
Image → Google Cloud Vision (OCR) → Claude Sonnet (extraction) → JSON
```

**Current approach (cheaper, one API call):**
```
Image → Gemini 2.0 Flash (vision + extraction in one step) → JSON
        └── fallback: Claude Haiku 4.5 if confidence < 0.80
```

Gemini 2.0 Flash reads the image directly and returns structured JSON — no separate OCR step. Simpler pipeline, lower latency (~2.5s vs ~4s), and ~100× cheaper at POC scale.

---

## Features

### Core (POC)
- Accept receipt image (PNG, JPG, HEIC, PDF single-page)
- Single-call AI extraction: store name, date, all line items, subtotal, GST, total
- Per-field confidence scoring — flag fields below 80% threshold for user review
- Store structured receipt + original image to Supabase
- Emit `ReceiptProcessed` event for downstream consumers

### Supported Receipt Types
- Grocery: Woolworths, Coles, ALDI, IGA, Costco
- Utilities: electricity, gas, water, internet
- Dining, pharmacy, petrol, retail

### Phase 2 (Post-POC)
- User correction endpoint (manual fix for low-confidence fields)
- Offline queue — scan without internet, sync on reconnect
- Searchable receipt history with filters
- Batch processing for multiple receipts

---

## API Endpoints

| Method | Endpoint | Auth | POC |
|--------|----------|------|-----|
| `POST` | `/scan` | JWT | ✅ Required |
| `GET` | `/scan/:id` | JWT | ✅ Required |
| `GET` | `/scans` | JWT | Phase 2 |
| `PATCH` | `/scan/:id/confirm` | JWT | Phase 2 |
| `DELETE` | `/scan/:id` | JWT | Phase 2 |

### POST /scan

**Request**
```json
{
  "image": "<base64 encoded image string>",
  "mime_type": "image/jpeg"
}
```

**Response — success**
```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "store_name": "Woolworths Metro Melbourne CBD",
  "store_type": "grocery",
  "purchase_date": "2026-06-03",
  "confidence": 0.94,
  "low_confidence_fields": [],
  "model_used": "gemini-2.0-flash",
  "items": [
    {
      "id": "uuid",
      "name": "Full Cream Milk 2L",
      "quantity": 2,
      "unit_price": 3.50,
      "total_price": 7.00,
      "category": "dairy",
      "confidence": 0.98
    },
    {
      "id": "uuid",
      "name": "Sourdough Bread 680g",
      "quantity": 1,
      "unit_price": 5.50,
      "total_price": 5.50,
      "category": "bakery",
      "confidence": 0.96
    }
  ],
  "subtotal": 82.40,
  "gst": 5.00,
  "total": 87.40,
  "image_url": "https://<project>.supabase.co/storage/v1/object/receipts/user_id/uuid.jpg",
  "processed_at": "2026-06-03T10:23:41Z"
}
```

**Response — low confidence (triggers fallback)**
```json
{
  "id": "uuid",
  "confidence": 0.61,
  "low_confidence_fields": ["purchase_date", "total"],
  "model_used": "claude-haiku-4-5",
  "fallback_triggered": true,
  ...
}
```

**Response — error**
```json
{
  "error": "EXTRACTION_FAILED",
  "message": "Could not extract structured data from image. Please try again or enter manually.",
  "receipt_id": "uuid",
  "image_url": "https://..."
}
```

---

## AI Prompt — Gemini 2.0 Flash

```
You are a receipt parser for an Australian household finance app.
Analyse this receipt image and extract all data.
Return ONLY valid JSON matching the schema below.
Use null for any field not clearly visible. Do not guess or infer values.
Australian currency (AUD). Dates in YYYY-MM-DD format.

{
  "store_name": string,
  "store_type": "grocery|dining|pharmacy|utility|retail|petrol|other",
  "purchase_date": "YYYY-MM-DD",
  "items": [
    {
      "name": string,
      "quantity": number,
      "unit_price": number,
      "total_price": number
    }
  ],
  "subtotal": number,
  "gst": number,
  "total": number,
  "confidence": number  // 0.0 to 1.0 — your confidence in the full extraction
}
```

---

## Data Model

```sql
CREATE TABLE receipts (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id          UUID REFERENCES users(id) ON DELETE CASCADE,
  store_name       TEXT NOT NULL,
  store_type       TEXT NOT NULL,                 -- grocery|dining|pharmacy|utility|retail|petrol|other
  purchase_date    DATE NOT NULL,
  extracted_data   JSONB,                         -- full raw response from AI model
  total_amount     DECIMAL(10,2),
  gst_amount       DECIMAL(10,2),
  confidence_score DECIMAL(3,2),
  model_used       TEXT,                          -- 'gemini-2.0-flash' | 'claude-haiku-4-5'
  fallback_used    BOOLEAN DEFAULT false,
  image_url        TEXT,
  created_at       TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE receipt_items (
  id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  receipt_id           UUID REFERENCES receipts(id) ON DELETE CASCADE,
  item_name            TEXT NOT NULL,
  item_name_normalised TEXT,                      -- cleaned for downstream matching
  quantity             DECIMAL(8,3) DEFAULT 1,
  unit_price           DECIMAL(10,2),
  total_price          DECIMAL(10,2),
  category             TEXT,                      -- produce|dairy|meat|pantry|bakery|snacks|...
  confidence           DECIMAL(3,2)
);

CREATE INDEX idx_receipts_user_date  ON receipts(user_id, purchase_date DESC);
CREATE INDEX idx_items_receipt        ON receipt_items(receipt_id);
CREATE INDEX idx_items_name_norm      ON receipt_items(item_name_normalised);
```

---

## Environment Variables

```env
# Supabase
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_SERVICE_ROLE_KEY=<service_role_key>

# AI Models
GEMINI_API_KEY=<google_ai_studio_key>       # Free at: aistudio.google.com
ANTHROPIC_API_KEY=<anthropic_key>           # Fallback only

# Config
CONFIDENCE_THRESHOLD=0.80                   # Below this → trigger fallback model
MAX_IMAGE_SIZE_MB=10
```

---

## Cost Model

| Scale | Gemini 2.0 Flash | Claude Haiku (fallback ~10%) | Total/month |
|-------|-----------------|------------------------------|-------------|
| POC (< 1,500 scans/day) | **$0 (free tier)** | ~$0.10 | ~$0.10 |
| 1,000 MAU (3 scans/week) | ~$0.50 | ~$0.05 | ~$0.55 |
| 10,000 MAU | ~$5.00 | ~$0.50 | ~$5.50 |
| Previous plan (10K MAU) | ~~AU$330/month~~ | — | — |

---

## Performance Targets

| Operation | P50 | P95 |
|-----------|-----|-----|
| Full scan → response | 2.0s | 4.5s |
| Gemini extraction only | 1.5s | 3.0s |
| Haiku fallback | 1.0s | 2.0s |
| DB write | 50ms | 150ms |
| Woolworths/Coles accuracy | ≥ 92% | item-level |
| ALDI accuracy | ≥ 80% | item-level |

---

## Client Dependencies

```
expo-camera            — camera capture
expo-image-picker      — gallery fallback
expo-file-system       — base64 encoding before upload
@supabase/supabase-js  — API calls + auth tokens
```

---

## Technology Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Primary AI model | Gemini 2.0 Flash | Free tier (1,500 req/day), single-call vision + extraction, ~100× cheaper than prior plan |
| Fallback AI model | Claude Haiku 4.5 | Low cost ($0.25/1M tokens), high JSON reliability, different model avoids correlated failures |
| OCR step | Eliminated | Gemini reads images natively — separate OCR is redundant and adds cost + latency |
| Image storage | Supabase Storage | Same stack, user-scoped RLS policies, no extra service to manage |
| Runtime | Supabase Edge Functions (Deno) | Collocated with DB, no cold-start penalty at POC scale |
| Event bus | pg_notify | Native to Postgres, no extra infrastructure required at this scale |

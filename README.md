# HouseSmart — Scan Service

**Service:** Receipt & Bill Scanning (Core Engine)
**Status:** Ready for Development
**Stack:** Supabase Edge Functions (Deno) · Google Cloud Vision · Anthropic Claude API · Supabase Storage

---

## Overview

The Scan Service is the core engine of HouseSmart. It takes a photo of any receipt or bill, runs it through OCR, extracts structured data using AI, and stores the result. Every other service in the platform is a downstream consumer of data produced here.

This is the service to get right first. Accuracy and speed here determine the entire user experience.

---

## Features

### Receipt Processing Pipeline
- Accept image upload (PNG, JPG, HEIC, PDF single-page)
- Run Google Cloud Vision Document Text Detection (OCR)
- Pass raw OCR text to Claude API for structured extraction
- Return structured JSON: merchant, date, line items, subtotal, GST, total
- Per-field confidence scoring (flag fields < 80% confidence for user review)
- Store raw OCR text + structured output to Supabase

### Supported Receipt Types
- Grocery (Woolworths, Coles, ALDI, IGA, Costco)
- Utilities (electricity, gas, water, internet)
- Dining and takeaway
- Pharmacy
- Petrol
- General retail

### User Corrections
- Low-confidence fields surfaced to user for manual correction
- Correction endpoint updates stored structured data
- Corrections used as feedback signal to improve prompts over time

### Receipt History
- Searchable log of all scanned receipts per user
- Filter by store, date range, category, amount
- Re-fetch structured data for any past receipt

### Offline Queue
- If device has no internet at scan time, image queued locally (expo-sqlite)
- Auto-uploads and processes when connectivity restored

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/scan` | Submit receipt image for processing |
| `PATCH` | `/scan/:id/confirm` | Submit user corrections for a processed receipt |
| `GET` | `/scan/:id` | Fetch a single processed receipt |
| `GET` | `/scans` | List all receipts for current user (paginated) |
| `DELETE` | `/scan/:id` | Delete a receipt and its line items |

### POST /scan — Request
```json
{
  "image": "<base64 encoded image>",
  "mime_type": "image/jpeg"
}
```

### POST /scan — Response
```json
{
  "id": "uuid",
  "store_name": "Woolworths",
  "store_type": "grocery",
  "purchase_date": "2026-06-03",
  "items": [
    {
      "id": "uuid",
      "name": "Full Cream Milk 2L",
      "quantity": 2,
      "unit_price": 3.50,
      "total_price": 7.00,
      "confidence": 0.97
    }
  ],
  "subtotal": 82.40,
  "gst": 5.00,
  "total": 87.40,
  "confidence": 0.94,
  "low_confidence_fields": ["purchase_date"],
  "image_url": "https://...supabase.co/storage/..."
}
```

---

## Technical Architecture

```
Mobile App
    │
    │  POST /scan  (base64 image)
    ▼
Supabase Edge Function /scan
    │
    ├──▶ Google Cloud Vision API
    │       └── Document Text Detection → raw OCR text
    │
    ├──▶ Claude API (claude-sonnet-4-6)
    │       └── Structured extraction → validated JSON
    │
    ├──▶ Supabase Storage
    │       └── Store original image (user-scoped bucket)
    │
    └──▶ Supabase PostgreSQL
            ├── INSERT receipts
            └── INSERT receipt_items
                    │
                    └──▶ Emit: ReceiptProcessed (pg notify)
                              │
                              ├── Purchase History Service (async)
                              └── Nutrition Service (async)
```

### Claude Extraction Prompt

```
You are a receipt parser. Extract the following from this OCR text.
Return ONLY valid JSON. Use null for missing fields.
Do not infer or guess — use null if the value is not visible.

Schema:
{
  "store_name": string,
  "store_type": "grocery|dining|pharmacy|utility|retail|petrol|other",
  "purchase_date": "YYYY-MM-DD",
  "items": [
    { "name": string, "quantity": number, "unit_price": number }
  ],
  "subtotal": number,
  "gst": number,
  "total": number,
  "confidence": 0.0–1.0
}

OCR text:
{{raw_text}}
```

---

## Data Model

```sql
-- Raw scan records
CREATE TABLE receipts (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id          UUID REFERENCES users(id) ON DELETE CASCADE,
  store_name       TEXT NOT NULL,
  store_type       TEXT NOT NULL,
  purchase_date    DATE NOT NULL,
  raw_ocr_text     TEXT,
  extracted_data   JSONB,
  total_amount     DECIMAL(10,2),
  gst_amount       DECIMAL(10,2),
  confidence_score DECIMAL(3,2),
  image_url        TEXT,
  created_at       TIMESTAMPTZ DEFAULT now()
);

-- Line items from each receipt
CREATE TABLE receipt_items (
  id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  receipt_id           UUID REFERENCES receipts(id) ON DELETE CASCADE,
  item_name            TEXT NOT NULL,
  item_name_normalised TEXT,
  quantity             DECIMAL(8,3) DEFAULT 1,
  unit_price           DECIMAL(10,2),
  total_price          DECIMAL(10,2),
  category             TEXT,
  confidence           DECIMAL(3,2)
);

CREATE INDEX idx_receipts_user_date ON receipts(user_id, purchase_date DESC);
CREATE INDEX idx_items_receipt ON receipt_items(receipt_id);
CREATE INDEX idx_items_name ON receipt_items(item_name_normalised);
```

---

## Performance Targets

| Operation | Target |
|-----------|--------|
| Image upload → OCR text | < 2 seconds |
| Claude extraction | < 2 seconds |
| Full scan → result displayed | < 5 seconds (P95) |
| Accuracy on Woolworths/Coles | ≥ 92% item-level |
| Accuracy on ALDI | ≥ 80% item-level |

---

## Environment Variables

```env
SUPABASE_URL=https://<project>.supabase.co
SUPABASE_SERVICE_ROLE_KEY=<service_role_key>
GOOGLE_CLOUD_VISION_API_KEY=<key>
ANTHROPIC_API_KEY=<key>
```

---

## Options Considered

### OCR Provider

| Option | Accuracy | Cost | AU Receipt Support | Decision |
|--------|----------|------|--------------------|----------|
| **Google Cloud Vision** | Excellent | ~$1.50/1K images | Proven | ✅ Chosen |
| AWS Textract | Excellent | ~$1.50/1K pages | Good | Strong alternative |
| Azure Form Recognizer | Good | ~$1.00/1K pages | Good | Considered |
| Tesseract (self-hosted) | Poor on photos | Free | Poor | Rejected |

### AI Extraction Model

| Option | Accuracy | Cost | Latency | Decision |
|--------|----------|------|---------|----------|
| **Claude Sonnet 4.6** | Excellent | Medium | ~1.5s | ✅ Chosen — best JSON reliability |
| Claude Haiku 4.5 | Good | Low | ~0.8s | Fallback for cost optimisation at scale |
| GPT-4o | Excellent | Medium | ~2s | Alternative if Claude unavailable |
| Gemini 1.5 Pro | Good | Low | ~1s | Considered |

### Image Storage

| Option | Decision |
|--------|----------|
| **Supabase Storage** | ✅ Chosen — same stack, user-scoped policies, no extra service |
| AWS S3 | Overkill for MVP |
| Cloudinary | Adds cost, unnecessary for plain image storage |

---

## Dependencies

- `@supabase/supabase-js` — DB client in Edge Function
- `@anthropic-ai/sdk` — Claude API client
- `expo-camera` — Camera capture on device
- `expo-image-picker` — Gallery fallback
- `expo-file-system` — Base64 encoding before upload

# CLAUDE.md — Scan Service

## What This Repo Is

This is the **Scan Service** — the core engine for HouseSmart. It accepts a receipt or bill photo and returns fully structured JSON (merchant, date, every line item, totals). Every other HouseSmart service (Nutrition, Shopping List, Price Scout) is a downstream consumer of data this service produces.

**This repo contains only the scan service.** The mobile client lives separately. Do not build mobile UI here.

See `docs/PRD.md` for product requirements, `ARCHITECTURE.md` for full system design, and `docs/PHASE-ARCHITECTURE.md` for Phase 1 vs Phase 2 strategy.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Supabase Edge Functions (Deno) |
| Language | TypeScript |
| Primary AI | Gemini 2.0 Flash (`@google/generative-ai`) |
| Fallback AI | Claude Haiku 4.5 (`@anthropic-ai/sdk`) |
| Database | Supabase PostgreSQL |
| Storage | Supabase Storage |
| Event bus | `pg_notify` (channel: `receipt_processed`) |
| Validation | zod |
| Error tracking | Sentry (`@sentry/deno`) |

---

## Directory Structure

```
scan-service/
├── supabase/
│   ├── functions/
│   │   ├── scan/
│   │   │   └── index.ts          # POST /scan — main endpoint
│   │   └── scan-get/
│   │       └── index.ts          # GET /scan/:id
│   └── migrations/
│       └── 001_scan_schema.sql   # receipts + receipt_items tables
├── lib/
│   ├── auth.ts                   # JWT validation middleware
│   ├── validator.ts              # Request validation (zod)
│   ├── ai-orchestrator.ts        # Routes Gemini → Haiku fallback
│   ├── gemini.ts                 # Gemini 2.0 Flash client
│   ├── haiku.ts                  # Claude Haiku 4.5 client
│   ├── prompts.ts                # Extraction prompts (AU-specific)
│   ├── schema.ts                 # Zod schema for AI response validation
│   ├── confidence.ts             # Per-field confidence scoring
│   ├── categories.ts             # Item name → grocery category lookup
│   ├── db.ts                     # Supabase client + DB write helpers
│   ├── events.ts                 # pg_notify wrapper
│   └── errors.ts                 # Typed error responses
├── tests/
│   ├── receipts/                 # Real (redacted) receipt images for golden set
│   └── scan.test.ts              # Unit tests (Deno test)
├── docs/                         # All research + architecture docs
├── CLAUDE.md                     # This file
├── ARCHITECTURE.md               # Full system design + sequence diagrams
└── README.md                     # Service overview + API contract
```

---

## Core Pipeline (Phase 1)

```
POST /scan
  → validate JWT + request
  → upload image to Supabase Storage
  → Gemini 2.0 Flash: image → structured JSON
  → if confidence < 0.80: Claude Haiku 4.5 fallback
  → validate JSON schema (zod)
  → score per-field confidence
  → tag item categories
  → INSERT receipts + receipt_items
  → pg_notify('receipt_processed', {receipt_id, user_id, store_type})
  → return structured receipt
```

---

## Critical Rules — Non-Negotiable

1. **RLS on every table.** Users can only access their own data. Use `auth.uid()` in all policies. Edge Functions use the service role key only for actions that must bypass RLS (event emission); all user-data reads use the anon key + JWT.

2. **No PII in Sentry or logs.** Log `receipt_id` and error codes only. Never log item names, amounts, or image content.

3. **No API keys in the mobile client.** All secrets live in Edge Function env vars only.

4. **Confidence threshold is 0.80.** Below this on Gemini → trigger Haiku fallback. Below 0.50 on Haiku → return `EXTRACTION_FAILED` and route user to manual entry. Do not silently accept low-quality extractions.

5. **Idempotency key required on POST /scan.** Client generates a UUID v4 per image at capture time. Edge Function upserts on `(user_id, idempotency_key)` — a retry must never create a duplicate receipt.

6. **Async is async.** Downstream processing (nutrition mapping, purchase history) happens via `pg_notify` after the DB write. It must never run inline in the `/scan` handler or it will blow the 5-second P95 target.

7. **Image size limit: 10MB on the server, 8MB enforced on the client.** Reject before calling any AI.

8. **Additive migrations only.** Never drop or rename columns in a single migration — always two-step (add new → backfill → remove old in a follow-up PR).

---

## Environment Variables

```env
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_SERVICE_ROLE_KEY=<service_role_key>
GEMINI_API_KEY=<google_ai_studio_key>
ANTHROPIC_API_KEY=<anthropic_key>
CONFIDENCE_THRESHOLD=0.80
MAX_IMAGE_SIZE_MB=10
SENTRY_DSN=<sentry_dsn>
```

Never commit these. Never reference them in any file that ships to the client.

---

## API Contract

### POST /scan
**Request:** `{ image: string (base64), mime_type: string, idempotency_key: string }`

**Response 200:**
```json
{
  "id": "uuid",
  "store_name": "Woolworths Metro",
  "store_type": "grocery",
  "purchase_date": "2026-06-03",
  "confidence": 0.94,
  "low_confidence_fields": [],
  "model_used": "gemini-2.0-flash",
  "fallback_triggered": false,
  "items": [{ "id": "uuid", "name": "Milk 2L", "quantity": 1, "unit_price": 3.50, "total_price": 3.50, "category": "dairy", "confidence": 0.98 }],
  "subtotal": 82.40,
  "gst": 5.00,
  "total": 87.40,
  "image_url": "https://...",
  "processed_at": "2026-06-03T10:23:41Z"
}
```

**Response 422:** `{ "error": "EXTRACTION_FAILED", "message": "...", "receipt_id": "uuid", "image_url": "..." }`

All errors follow: `{ "error": "<CODE>", "message": "<human>", "retryable": true|false }`

### GET /scan/:id
Returns the same shape as POST /scan 200 response for a stored receipt.

---

## Downstream Event Contract

After a successful scan, the Edge Function emits:
```sql
NOTIFY receipt_processed, '{"receipt_id":"uuid","user_id":"uuid","store_type":"grocery"}'
```

Downstream services (Nutrition, Shopping List) listen on this channel. This service does not call them directly. **Do not add direct calls to downstream services in this repo.**

---

## Testing

- **Unit tests:** `deno test` — pure functions only (confidence scoring, category lookup, schema validation)
- **Golden receipt set:** 30+ real (redacted) receipt images in `tests/receipts/`. CI runs extraction against these on every PR that touches `lib/prompts.ts`, `lib/ai-orchestrator.ts`, or model clients. Accuracy must not drop below targets:
  - Woolworths/Coles: ≥ 92% item-level
  - ALDI: ≥ 80% item-level
  - Utilities: ≥ 95%
- **Integration:** Run against Supabase local CLI (`supabase start`), third-party AI calls mocked

---

## Development Setup

```bash
# Install Supabase CLI
brew install supabase/tap/supabase

# Start local stack (Postgres + Edge Functions)
supabase start

# Run migrations
supabase db reset

# Serve functions locally
supabase functions serve scan --env-file .env.local

# Run tests
deno test --allow-net --allow-env tests/
```

---

## Phase Scope

**Phase 1 (now — POC):** Build exactly what is listed in the POC Component Inventory in `ARCHITECTURE.md §8`. Gemini 2.0 Flash primary, Claude Haiku 4.5 fallback, `POST /scan`, `GET /scan/:id`, all DB writes, `pg_notify` event.

**Phase 2 (post-POC):** User correction endpoint, offline queue, receipt search/history, rate limiting, batch processing. See `docs/PHASE-ARCHITECTURE.md` for Phase 2 OCR strategy options.

Do not build Phase 2 items during Phase 1. Do not design for them speculatively.

---

## Key Decisions Already Made

- **No separate OCR step** — Gemini reads the image directly (ADR-001)
- **Claude Haiku as fallback, not Gemini Pro** — different provider means uncorrelated failures (ADR-002)
- **Supabase Edge Functions, not a dedicated server** — collocated with DB (ADR-003)
- **pg_notify as event bus** — zero infrastructure at POC scale (ADR-004)
- **RLS everywhere** — non-negotiable, enforced at DB layer (ADR-005)

Full rationale in `ARCHITECTURE.md §9`.

---

## Australian Context

- Currency: AUD. Dates: YYYY-MM-DD.
- Primary stores: Woolworths, Coles, ALDI, IGA, Costco.
- GST is 10% on most items; fresh food is GST-free.
- Nutrition targets are Australian Dietary Guidelines (ADG), not USDA RDAs.
- Compliance: Privacy Act 1988, TGA (no health claims), ACL (savings claims must be substantiated).

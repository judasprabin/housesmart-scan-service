# Scan Service — Phase Architecture

**Scope:** Phase 1 (vision model, POC) → Phase 2 (production OCR strategy)  
**Last updated:** June 2026  
**Author:** Prabin Karki

---

## Overview

This service is designed to evolve across two phases:

| | Phase 1 — Vision-First | Phase 2 — Production OCR |
|--|------------------------|--------------------------|
| **Goal** | Ship fastest, validate accuracy | Scale with higher accuracy + lower cost |
| **Primary model** | Gemini 2.0 Flash (multimodal) | TBD — see options below |
| **Fallback** | Claude Haiku 4.5 | Claude Haiku 4.5 (retained) |
| **Pipeline steps** | 1 (image → JSON) | 2–3 (preprocess → OCR → extract) |
| **Cost at 10K MAU** | ~$5.50/month | ~$15–80/month depending on choice |
| **When to move** | Now → POC launch | After product-market fit (≥ 1K WAU) |

---

## Phase 1 — Vision-First Pipeline

### Why This Approach

The fastest path to a working scan pipeline is to skip traditional OCR entirely and send the raw image directly to a multimodal model. Gemini 2.0 Flash can read an image and return structured JSON in a single API call.

This is the right choice for Phase 1 because:
- **Free tier covers the POC** — 1,500 req/day at $0 cost
- **No OCR service to manage** — one external dependency instead of two
- **Lower latency** — ~2.5s P50 vs ~4s for the old two-step pipeline
- **Good enough accuracy** — Gemini 2.0 Flash hits ≥ 90% on Woolworths/Coles receipts

The downside is accuracy on complex layouts (ALDI, dense pharmacy receipts) and no fine-tuning path. That is acceptable during POC when we need to validate user behaviour, not optimise extraction.

### Service Structure

```
supabase/functions/
└── scan/
    └── index.ts           # Entry point — orchestrates the pipeline

lib/
├── auth.ts                # JWT validation (shared with all functions)
├── validator.ts           # Request validation: mime_type, size, idempotency_key
├── ai-orchestrator.ts     # Routes image to Gemini, handles fallback to Haiku
├── gemini.ts              # Gemini 2.0 Flash client (single-call vision + JSON)
├── haiku.ts               # Claude Haiku 4.5 client (fallback)
├── prompts.ts             # System prompt — AU receipt context, JSON schema
├── schema.ts              # Zod: validates AI JSON output, normalises nulls
├── confidence.ts          # Per-field confidence scoring, low_confidence_fields[]
├── categories.ts          # Static: item name → grocery category lookup table
├── db.ts                  # INSERT receipts, INSERT receipt_items (bulk)
├── events.ts              # pg_notify('receipt_processed', payload)
└── errors.ts              # Typed error codes + response shapes
```

### Tools Used (Phase 1)

| Tool | Role | Why |
|------|------|-----|
| **Gemini 2.0 Flash** | Primary extraction | Free tier (1,500/day), single-call vision, fast |
| **Claude Haiku 4.5** | Fallback when confidence < 0.80 | Different provider = uncorrelated failures; excellent JSON reliability |
| **Supabase Edge Functions** | API runtime (Deno) | Collocated with Postgres, no server to manage |
| **Supabase Storage** | Image storage | User-scoped RLS policies, same stack |
| **Supabase PostgreSQL** | Data store | RLS everywhere, migrations via CLI |
| **pg_notify** | Downstream event bus | Native to Postgres, zero infrastructure |
| **zod** | Schema validation | Runtime type safety for AI responses |
| **Sentry** | Error tracking | Catch extraction failures, track latency |

### Extraction Prompt (Gemini)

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
  "items": [{ "name": string, "quantity": number, "unit_price": number, "total_price": number }],
  "subtotal": number,
  "gst": number,
  "total": number,
  "confidence": number  // 0.0 to 1.0
}
```

### Fallback Logic

```
Gemini 2.0 Flash
  ├── confidence >= 0.80 → accept, store, emit event
  ├── confidence < 0.80  → Claude Haiku 4.5 (same prompt, same schema)
  │     ├── confidence >= 0.50 → accept with fallback_triggered=true
  │     └── confidence < 0.50  → EXTRACTION_FAILED → manual entry
  └── error / timeout → Claude Haiku 4.5 (same as above)
```

### Phase 1 Accuracy Targets

| Store | Target | How Measured |
|-------|--------|-------------|
| Woolworths | ≥ 92% item-level | Golden set: 50 real receipts |
| Coles | ≥ 92% item-level | Golden set: 50 real receipts |
| ALDI | ≥ 80% item-level | Golden set: 30 real receipts |
| Utilities / bills | ≥ 95% | Golden set: 20 bills |

### Phase 1 Cost Model

| Scale | Gemini 2.0 Flash | Claude Haiku (~10% fallback) | Total/month |
|-------|-----------------|-------------------------------|------------|
| POC (< 1,500 scans/day) | $0 (free tier) | ~$0.10 | **~$0.10** |
| 1,000 MAU (3 scans/week) | ~$0.50 | ~$0.05 | **~$0.55** |
| 10,000 MAU | ~$5.00 | ~$0.50 | **~$5.50** |

### Phase 1 Limitations

- No fine-tuning — the model cannot be trained on Australian receipt layouts
- ALDI receipts (dense, non-standard layout) may underperform; test early
- 1,500 req/day Gemini free tier cap — monitor; upgrade to pay-as-you-go at ~$0.10/1M tokens if needed
- HEIC format (default iPhone) must be converted to JPEG client-side before upload

---

## Phase 2 — Production OCR Strategy

### When to Move

Trigger Phase 2 when **any one** of these is true:
- Gemini accuracy consistently below target on any store type after prompt iteration
- Volume exceeds Gemini free tier and cost becomes a concern vs accuracy gains
- Product-market fit confirmed (≥ 1K WAU, ≥ 25% Week-4 retention) and ready to invest in the stack
- Need to expand to visa form scanning (structured form extraction demands a different approach)

### Options Analysis

#### Option A — Azure Document Intelligence (Recommended for production receipts)

Azure's Document Intelligence has a **pre-built receipt model** trained specifically on receipt formats globally, including AU retailers.

| Attribute | Detail |
|-----------|--------|
| How it works | Send image → pre-built receipt model → structured receipt fields returned |
| AU receipt coverage | Woolworths, Coles — high accuracy out of the box |
| Custom model | Can train on your own receipt golden set (labelled) |
| Price | ~$1.50/1,000 pages (pre-built), ~$5/1,000 pages (custom) |
| Latency | ~1–2s |
| Form support | Yes — also handles structured forms (critical for visa scanner, see below) |
| Verdict | Best choice if cost at scale justifies it, and especially if building the visa form scanner |

```
Phase 2 pipeline with Azure:
Image → Azure Document Intelligence (pre-built receipt) → structured fields
     → Claude Haiku 4.5 (entity normalisation + AU context + confidence gaps)
     → zod validation → DB write → pg_notify
```

The Claude call in Phase 2 shifts from full extraction to a cheaper, targeted job: fill nulls, normalise field values to the AU schema, and produce confidence scores for fields the Azure model wasn't sure about.

#### Option B — AWS Textract

Amazon's document AI with Forms and Tables extraction. Strong on structured documents and forms.

| Attribute | Detail |
|-----------|--------|
| How it works | Detect text → extract key-value pairs (Forms) or tables (Tables feature) |
| Accuracy on receipts | Good on structured receipts; weaker on irregular ALDI-style layouts |
| Custom model | Yes — Custom Queries feature for targeted field extraction |
| Price | ~$1.50/1,000 pages (Detect), ~$15/1,000 pages (Analyze Forms + Tables) |
| Latency | ~1–3s |
| Form support | Excellent — best for structured forms with labelled fields (visa forms) |
| Verdict | Better than Azure for structured forms (visa scanner use case); weaker for grocery receipt variability |

#### Option C — Google Document AI (Receipt Parser Processor)

Google's specialist receipt parsing processor, separate from Vision API.

| Attribute | Detail |
|-----------|--------|
| How it works | Dedicated receipt processor, not generic document AI |
| Accuracy | High on common formats; AU-specific coverage depends on processor version |
| Custom model | Yes — AutoML custom processors |
| Price | ~$1.50/1,000 pages (online), cheaper for batch |
| Latency | ~1–2s |
| Ecosystem | Same Google account as Gemini — one vendor |
| Verdict | Good if sticking to Google ecosystem; evaluate when Gemini accuracy hits a ceiling |

#### Option D — Fine-Tuned Vision Model

Fine-tune a compact vision model (e.g. Gemini 1.5 Flash fine-tuned, or PaliGemma) on labelled AU receipt images.

| Attribute | Detail |
|-----------|--------|
| How it works | Self-hosted or Vertex AI — model trained on your golden set |
| Accuracy | Potentially highest — tuned to exact AU receipt formats |
| Cost (inference) | Near-zero at scale (self-hosted), or Vertex AI pricing |
| Upfront cost | High — 1,000+ labelled receipt images, ML engineering time |
| Latency | Depends on hosting |
| Verdict | Right choice at 100K+ MAU with budget for ML; premature at Phase 2 |

#### Option E — Stay on Gemini 2.0 Flash + Better Prompting

Continue with the Phase 1 approach but invest in prompt engineering, few-shot examples, and structured output modes.

| Attribute | Detail |
|-----------|--------|
| How it works | Same pipeline; add few-shot receipt examples to prompt, use Gemini structured output |
| Expected accuracy gain | +3–5% on edge cases from few-shot examples |
| Cost | Same as Phase 1 (~$5/month at 10K MAU) |
| Effort | Low — 1–2 weeks of prompt iteration |
| Verdict | Best first step before committing to a new OCR vendor. Do this before moving to A/B/C. |

### Recommended Phase 2 Path

```
Step 1 (do first): Prompt iteration + few-shot examples on Gemini 2.0 Flash
  → Measure: does ALDI accuracy reach ≥ 80%? Do edge cases improve?
  → Cost: $0 extra
  → Timeline: 1–2 weeks

Step 2 (if accuracy ceiling hit): Evaluate Azure Document Intelligence
  → Run A/B test: Azure receipt model vs Gemini on your golden set
  → Add Claude Haiku for gap-filling + normalisation (cheaper role)
  → Cost: ~$15–30/month at 10K MAU

Step 3 (if visa form scanner is a priority): AWS Textract or Azure DI
  → Both handle structured forms well — see Visa Form Scanner section below
  → Avoid building two separate extraction stacks if one service covers both
```

### Phase 2 Service Structure Changes

```
lib/
├── ai-orchestrator.ts     # Updated: Azure DI primary → Claude Haiku gap-fill → Gemini fallback
├── azure-di.ts            # New: Azure Document Intelligence client
├── image-preprocessor.ts  # New: normalise image orientation, enhance contrast before OCR
├── field-normaliser.ts    # New: map Azure field names → internal schema
└── ...                    # Everything else unchanged
```

The key architectural principle: **the pipeline contract does not change**. `POST /scan` still returns the same response shape. Only the internal steps change. Downstream services are unaffected.

---

## Extension: Visa Form Scanner

You plan to build a visa form scanner and filler as a parallel service. This section covers how the scan architecture extends to that use case.

### Receipts vs Visa Forms — Key Differences

| Attribute | Receipt Scanner | Visa Form Scanner |
|-----------|----------------|-------------------|
| Document type | Unstructured (freeform receipt) | Semi-structured (form with labelled fields) |
| Input variability | High — every store is different | Medium — forms are standardised per visa type |
| Key task | Extract line items from varying layout | Map form fields → extracted values |
| Output | Receipt JSON (items, prices, totals) | Form JSON (field_name → value pairs) |
| Handwriting | Rare | Common (handwritten applications) |
| Multi-page | Uncommon | Very common (visa applications are 4–20 pages) |
| Checkboxes | No | Yes — must detect checked/unchecked state |
| Fill task | Not applicable | Write extracted data back into a digital form |
| Best OCR tool | Gemini Vision / Azure Receipt | AWS Textract Forms / Azure Document Intelligence |

### Visa Form Scanner Architecture

#### Phase 1 (Quickest — Vision Model)

Same approach as receipt scanning: send each page as an image directly to Gemini 2.0 Flash or Claude Sonnet 4.5, with a form-specific extraction prompt.

```
POST /scan/form
  → validate JWT + request (multi-page PDF support required)
  → upload pages to Storage
  → for each page:
      → Gemini 2.0 Flash: image + form-specific prompt → field extraction JSON
  → merge multi-page extractions
  → validate against visa form schema (zod — per visa type)
  → store in form_extractions table
  → return { form_type, fields: { field_name: value }, low_confidence_fields[] }
```

Visa-specific prompt pattern:
```
You are a visa application form parser.
This is page {N} of an Australian {visa_type} visa application form.
Extract ALL form fields visible on this page.
Return ONLY valid JSON: { "fields": [{ "label": string, "value": string|null, "type": "text|checkbox|date|signature", "checked": boolean|null }] }
For checkboxes, "checked" is true/false. For signatures, value is "present" or null.
Use null for any field that is blank or not clearly legible.
```

**Best model for visa forms (Phase 1):** Claude Sonnet 4.5 outperforms Gemini 2.0 Flash on form layout understanding and checkbox detection. Use Sonnet as primary, Haiku as fallback for cost control.

#### Phase 2 (Production — Structured OCR)

For production form scanning, **AWS Textract Analyze Document (Forms feature)** or **Azure Document Intelligence** are the right tools because they:
- Return key-value pairs from labelled form fields natively
- Handle printed + handwritten text on the same page
- Detect checkboxes and their checked state
- Produce coordinates for each field (needed for the form filler)
- Support multi-page PDF input natively

```
Phase 2 visa form pipeline:
PDF upload → split to pages → AWS Textract AnalyzeDocument (FORMS feature)
          → key-value pairs + bounding boxes
          → Claude Haiku 4.5: map raw labels → canonical field names + validate values
          → store with bounding box coordinates
          → form_filler: use coordinates to populate digital PDF
```

#### Form Filler Pipeline

The filler is a separate concern from extraction. After extraction:

```
form_extractions table (field_name, value, page, bounding_box)
          ↓
Form Filler Service
  → load blank target PDF (official visa form)
  → for each extracted field:
      → find matching field in target PDF by label similarity
      → populate: text fields, checkboxes, dates
  → produce filled PDF
  → store in Storage → return download URL
```

Tools for the filler:
- **pdf-lib** (JavaScript) — programmatic PDF field population for digital forms
- **PyMuPDF / pdfplumber** (Python) — if coordinate-based overlay is needed for scanned PDFs
- Both can run in Supabase Edge Functions (pdf-lib) or a lightweight serverless function

#### Shared vs Separate Service

The visa scanner shares the same infrastructure (Supabase, Storage, auth, pg_notify) but should be a **separate Edge Function** with its own schema:

```
supabase/functions/
├── scan/           # Receipt scanner (existing)
│   └── index.ts
└── scan-form/      # Visa form scanner (new)
    └── index.ts

supabase/migrations/
└── 002_form_schema.sql   # form_extractions, form_fills tables
```

Do not merge them into one function — the prompts, schemas, models, and output shapes are different enough that coupling them adds complexity with no benefit.

---

## Migration Path: Phase 1 → Phase 2

When it is time to upgrade:

1. **Do not change the API contract.** `POST /scan` input/output shape stays identical. Callers (mobile app, downstream services) must not need changes.
2. **Run old and new pipelines in parallel** on the golden receipt set. Only switch when the new pipeline matches or exceeds Phase 1 accuracy on all store types.
3. **Keep Claude Haiku as the final fallback** regardless of which OCR vendor you pick. The two-provider design (different vendors for primary and fallback) is a deliberate resilience choice — do not collapse it to a single vendor.
4. **Add `ocr_provider` field to the `receipts` table** before switching, so you can query accuracy by provider across the transition period.
5. **Phase 2 is an internal pipeline change, not a feature.** Ship it as a dark deployment — users should not notice.

---

## Decision Log

| Date | Decision | Rationale |
|------|----------|-----------|
| Jun 2026 | Phase 1: Gemini 2.0 Flash as primary | Free tier, fastest to ship, validates accuracy before investing in OCR vendors |
| Jun 2026 | Claude Haiku 4.5 as fallback | Different provider = uncorrelated failures; excellent JSON output |
| Jun 2026 | Phase 2 shortlist: Azure DI, AWS Textract | Both support receipts AND structured forms — single vendor could serve both use cases |
| Jun 2026 | Visa scanner: separate Edge Function | Different schemas, models, prompts — no benefit to coupling with receipt scanner |
| Jun 2026 | Visa Phase 1: Claude Sonnet 4.5 primary | Better form layout + checkbox understanding than Gemini 2.0 Flash |

# HouseSmart — Architecture Requirements Document

**Document Type:** Architecture Requirements + Design
**Version:** 1.0
**Date:** June 2026
**Author:** Prabin Karki
**Status:** Approved for POC Development
**Scope:** Scan Service (primary) + Full Product Context

---

## Table of Contents

1. [Purpose & Scope](#1-purpose--scope)
2. [System Context — Full Product](#2-system-context--full-product)
3. [Container Architecture — All Services](#3-container-architecture--all-services)
4. [Scan Service — Component Breakdown](#4-scan-service--component-breakdown)
5. [Request Flow — Sequence Diagrams](#5-request-flow--sequence-diagrams)
6. [Data Architecture](#6-data-architecture)
7. [Infrastructure & Deployment](#7-infrastructure--deployment)
8. [POC Component Inventory](#8-poc-component-inventory)
9. [Architecture Decision Records (ADRs)](#9-architecture-decision-records-adrs)
10. [Non-Functional Requirements](#10-non-functional-requirements)
11. [Error Handling Strategy](#11-error-handling-strategy)
12. [Security Architecture](#12-security-architecture)
13. [Open Questions & Risks](#13-open-questions--risks)

---

## 1. Purpose & Scope

### Purpose
This document defines the complete technical architecture for HouseSmart with primary focus on the Scan Service. It serves as the single source of truth for engineering decisions, component design, and POC scope.

### What We Are Building (POC)
A mobile app that lets Australian households photograph any receipt and instantly receive:
- Structured item-level data (what was bought, where, for how much)
- Automatic storage and history
- Foundation data for downstream Nutrition and Shopping List services

### What We Are NOT Building (POC)
- Price comparison (needs accumulated data, Phase 2)
- Bank sync (Basiq onboarding takes weeks, Phase 2)
- Shopping list prediction (needs purchase history over time, Phase 2)
- AI chat interface (Phase 3)
- Web dashboard (mobile-only for POC)

### Guiding Principles
1. **One source of truth** — Scan Service produces data; all others consume it
2. **Async by default** — Downstream processing never blocks the scan response
3. **Fail gracefully** — Every AI failure has a defined fallback path
4. **Cheap until proven** — Optimise for free tiers and low spend until product-market fit
5. **RLS everywhere** — Users can only ever see their own data

---

## 2. System Context — Full Product

How HouseSmart sits in relation to users and external systems.

```mermaid
graph TD
    User["👤 User<br/>Australian Household"]

    subgraph HouseSmart Platform
        App["📱 Mobile App<br/>React Native + Expo"]
        AuthSvc["🔐 Auth Service<br/>Supabase Auth"]
        ScanSvc["📸 Scan Service<br/>Core Engine"]
        NutriSvc["🥦 Nutrition Service<br/>Weekly Analysis"]
        ListSvc["🛒 Shopping List<br/>Phase 2"]
        PriceSvc["💰 Price Scout<br/>Phase 2"]
        BankSvc["🏦 Bank Sync<br/>Phase 2"]
    end

    subgraph External — AI
        Gemini["🤖 Gemini 2.0 Flash<br/>Google AI Studio"]
        Haiku["🤖 Claude Haiku 4.5<br/>Anthropic — Fallback"]
    end

    subgraph External — Data
        OFF["🥗 Open Food Facts<br/>Free API"]
        USDA["🥗 USDA FoodData<br/>Free API"]
        Basiq["🏦 Basiq<br/>AU Open Banking"]
    end

    subgraph Infrastructure
        Supabase["🗄️ Supabase<br/>PostgreSQL · Auth · Storage · Edge Functions"]
        Sentry["🚨 Sentry<br/>Error Tracking"]
        PostHog["📊 PostHog<br/>Analytics"]
    end

    User -->|"photographs receipt"| App
    App --> AuthSvc
    App --> ScanSvc
    App --> NutriSvc

    ScanSvc -->|"vision + extraction"| Gemini
    ScanSvc -->|"fallback extraction"| Haiku
    ScanSvc --> Supabase

    NutriSvc --> OFF
    NutriSvc --> USDA
    NutriSvc --> Supabase

    AuthSvc --> Supabase
    BankSvc --> Basiq

    App --> Sentry
    App --> PostHog
    ScanSvc --> Sentry
```

---

## 3. Container Architecture — All Services

How the three POC services interact with each other and shared infrastructure.

```mermaid
graph TD
    subgraph "Mobile Client (React Native / Expo)"
        CameraModule["📸 Camera Module<br/>expo-camera"]
        AuthClient["🔐 Auth Client<br/>supabase-js"]
        ScanClient["📡 Scan API Client<br/>supabase-js + fetch"]
        NutriClient["📡 Nutrition API Client"]
        LocalCache["💾 Local Cache<br/>expo-sqlite"]
        OfflineQueue["📤 Offline Queue<br/>expo-sqlite"]
    end

    subgraph "Supabase Edge Functions (Deno)"
        AuthEdge["🔐 Auth Edge Functions<br/>/profile · /account"]
        ScanEdge["📸 Scan Edge Functions<br/>/scan · /scan/:id"]
        NutriEdge["🥦 Nutrition Edge Functions<br/>/nutrition/weekly · /gaps"]
    end

    subgraph "Supabase PostgreSQL"
        UsersTable[("users")]
        ReceiptsTable[("receipts")]
        ItemsTable[("receipt_items")]
        NutriTable[("nutrition_summaries")]
        FoodCache[("food_item_cache")]
        SubsTable[("subscriptions")]
    end

    subgraph "Supabase Storage"
        ReceiptBucket["🖼️ receipts/ bucket<br/>user-scoped"]
    end

    subgraph "Event Bus"
        PGNotify["📨 pg_notify<br/>receipt_processed channel"]
    end

    subgraph "External AI"
        GeminiAPI["🤖 Gemini 2.0 Flash"]
        HaikuAPI["🤖 Claude Haiku 4.5"]
    end

    subgraph "External Data"
        OFFApi["Open Food Facts"]
        USDAApi["USDA FoodData"]
    end

    CameraModule --> ScanClient
    ScanClient --> ScanEdge
    AuthClient --> AuthEdge
    NutriClient --> NutriEdge

    AuthEdge --> UsersTable
    ScanEdge --> GeminiAPI
    ScanEdge --> HaikuAPI
    ScanEdge --> ReceiptBucket
    ScanEdge --> ReceiptsTable
    ScanEdge --> ItemsTable
    ScanEdge --> PGNotify

    PGNotify -->|"async trigger"| NutriEdge
    NutriEdge --> OFFApi
    NutriEdge --> USDAApi
    NutriEdge --> FoodCache
    NutriEdge --> NutriTable

    ScanClient <-.->|"offline fallback"| OfflineQueue
    OfflineQueue -->|"reconnect"| ScanEdge
```

---

## 4. Scan Service — Component Breakdown

Every component inside the Scan Service, what it does, and its POC status.

```mermaid
graph TD
    subgraph "Mobile — Client Side"
        A["📸 Camera Capture<br/><i>expo-camera</i>"]
        B["🖼️ Image Preprocessor<br/><i>resize · compress · base64</i>"]
        C["📤 Offline Queue<br/><i>expo-sqlite — Phase 2</i>"]
        D["🔄 Retry Handler<br/><i>exponential backoff</i>"]
    end

    subgraph "Edge Function — /scan"
        E["🛡️ Auth Middleware<br/><i>JWT validation · auth.uid()</i>"]
        F["✅ Request Validator<br/><i>mime type · file size · format</i>"]
        G["📦 Image Store<br/><i>Supabase Storage upload</i>"]
        H["🤖 AI Orchestrator<br/><i>primary → fallback routing</i>"]
        I["🟢 Gemini 2.0 Flash<br/><i>Primary — free tier</i>"]
        J["🟡 Claude Haiku 4.5<br/><i>Fallback — confidence < 0.80</i>"]
        K["📝 Prompt Builder<br/><i>system prompt + image payload</i>"]
        L["✔️ Response Validator<br/><i>JSON schema · null handling</i>"]
        M["🎯 Confidence Scorer<br/><i>per-field + overall score</i>"]
        N["🗂️ Category Tagger<br/><i>item → grocery category</i>"]
        O["💾 DB Writer<br/><i>receipts + receipt_items INSERT</i>"]
        P["📨 Event Emitter<br/><i>pg_notify receipt_processed</i>"]
        Q["📋 Response Builder<br/><i>format final API response</i>"]
    end

    subgraph "Edge Function — /scan/:id"
        R["📄 Receipt Fetcher<br/><i>GET single receipt + items</i>"]
    end

    subgraph "Error Handling"
        S["🚨 Error Handler<br/><i>classify · log · respond</i>"]
        T["📊 Sentry Logger<br/><i>exceptions · performance</i>"]
    end

    A --> B --> D --> E
    E --> F
    F -->|"valid"| G
    F -->|"invalid"| S
    G --> H
    H --> K --> I
    I -->|"confidence >= 0.80"| L
    I -->|"confidence < 0.80"| J
    J --> L
    L --> M --> N --> O --> P --> Q
    L -->|"invalid JSON"| S
    S --> T

    R --> E
```

### Component Descriptions

#### Client-Side Components

| Component | Technology | Responsibility | POC Status |
|-----------|-----------|----------------|------------|
| **Camera Capture** | `expo-camera` | Full-screen camera view, tap-to-capture, auto-focus, flash control | ✅ Required |
| **Image Preprocessor** | `expo-image-manipulator` | Resize to max 2048px, compress JPEG to 85% quality, encode base64 | ✅ Required |
| **Offline Queue** | `expo-sqlite` | Persist failed scan jobs locally, retry on reconnect | ⏸ Phase 2 |
| **Retry Handler** | custom hook | 3 retries with exponential backoff (1s, 2s, 4s) | ✅ Required |

#### Edge Function Components

| Component | Technology | Responsibility | POC Status |
|-----------|-----------|----------------|------------|
| **Auth Middleware** | Supabase JWT | Validate Bearer token, extract `auth.uid()`, reject unauthenticated requests | ✅ Required |
| **Request Validator** | zod | Validate mime_type (allowlist), image size (≤ 10MB), base64 format | ✅ Required |
| **Image Store** | Supabase Storage SDK | Upload original image to `receipts/{user_id}/{uuid}.jpg`, return public URL | ✅ Required |
| **AI Orchestrator** | custom | Route to primary model, detect low confidence, trigger fallback, track model used | ✅ Required |
| **Gemini 2.0 Flash Client** | `@google/generative-ai` | Send image + prompt, receive structured JSON, handle rate limits | ✅ Required |
| **Claude Haiku 4.5 Client** | `@anthropic-ai/sdk` | Fallback extraction when Gemini confidence < 0.80 | ✅ Required |
| **Prompt Builder** | static template | Construct extraction prompt with AU context, embed image, enforce JSON output | ✅ Required |
| **Response Validator** | zod schema | Validate AI response matches expected schema, handle null fields, reject malformed JSON | ✅ Required |
| **Confidence Scorer** | custom | Calculate per-field confidence, compute overall score, build `low_confidence_fields[]` list | ✅ Required |
| **Category Tagger** | lookup table | Map item name → grocery category (dairy, produce, meat, pantry, bakery, snacks, household) | ✅ Required |
| **DB Writer** | Supabase SDK | Bulk INSERT to `receipts` and `receipt_items`, return inserted IDs | ✅ Required |
| **Event Emitter** | `pg_notify` | Notify `receipt_processed` channel with `{receipt_id, user_id, store_type}` payload | ✅ Required |
| **Response Builder** | custom | Merge receipt + items + metadata into final API response shape | ✅ Required |
| **Error Handler** | custom | Classify errors (AI failure, storage failure, validation failure), return typed error response | ✅ Required |
| **Sentry Logger** | `@sentry/deno` | Capture exceptions, track scan latency as performance transaction | ✅ Required |

#### Deferred Components (Post-POC)

| Component | Deferred Reason |
|-----------|----------------|
| **User Correction Handler** (`PATCH /scan/:id/confirm`) | Not needed until you have real users providing feedback |
| **Receipt History + Search** (`GET /scans`) | Not needed for POC demo; basic `GET /scan/:id` is sufficient |
| **Rate Limiter** | Supabase free tier has built-in limits; custom rate limiting adds complexity |
| **Batch Processor** | Single-receipt flow is sufficient for POC |
| **Offline Queue** | Adds significant complexity; POC users can retry manually |

---

## 5. Request Flow — Sequence Diagrams

### 5.1 Happy Path — Successful Scan

```mermaid
sequenceDiagram
    actor User
    participant App as Mobile App
    participant Edge as Edge Function /scan
    participant Storage as Supabase Storage
    participant Gemini as Gemini 2.0 Flash
    participant DB as PostgreSQL
    participant Bus as pg_notify

    User->>App: Photographs receipt
    App->>App: Compress + encode base64
    App->>Edge: POST /scan {image, mime_type}

    Edge->>Edge: Validate JWT → extract user_id
    Edge->>Edge: Validate request (size, format)
    Edge->>Storage: Upload image → receipts/{user_id}/{uuid}.jpg
    Storage-->>Edge: image_url

    Edge->>Gemini: Send image + extraction prompt
    Gemini-->>Edge: Structured JSON {store, date, items[], total, confidence: 0.94}

    Edge->>Edge: Validate JSON schema (zod)
    Edge->>Edge: Score confidence per field
    Edge->>Edge: Tag item categories

    Edge->>DB: INSERT receipts (returns receipt_id)
    Edge->>DB: INSERT receipt_items[] (bulk)
    Edge->>Bus: pg_notify('receipt_processed', {receipt_id, user_id, store_type})

    Edge-->>App: 200 OK {receipt + items + image_url}
    App-->>User: Display structured receipt (< 5s total)

    Bus-->>Bus: [async] Nutrition Service processes items
```

### 5.2 Fallback Path — Low Confidence Triggers Haiku

```mermaid
sequenceDiagram
    participant Edge as Edge Function /scan
    participant Gemini as Gemini 2.0 Flash
    participant Haiku as Claude Haiku 4.5
    participant DB as PostgreSQL

    Edge->>Gemini: Send image + prompt
    Gemini-->>Edge: JSON {confidence: 0.61, low_confidence_fields: [date, total]}

    Note over Edge: confidence < 0.80 — trigger fallback

    Edge->>Haiku: Send image + prompt (same schema)
    Haiku-->>Edge: JSON {confidence: 0.89}

    Edge->>DB: INSERT with model_used='claude-haiku-4-5', fallback_used=true
    Edge-->>App: 200 OK {fallback_triggered: true, low_confidence_fields: []}
```

### 5.3 Full Failure Path — Both Models Fail

```mermaid
sequenceDiagram
    participant App as Mobile App
    participant Edge as Edge Function /scan
    participant Gemini as Gemini 2.0 Flash
    participant Haiku as Claude Haiku 4.5
    participant Storage as Supabase Storage
    participant Sentry as Sentry

    Edge->>Gemini: Send image + prompt
    Gemini-->>Edge: Error / malformed JSON

    Edge->>Haiku: Fallback attempt
    Haiku-->>Edge: Error / confidence < 0.50

    Note over Edge: Both models failed

    Edge->>Storage: Image already stored — keep it
    Edge->>Sentry: Log extraction_failed event
    Edge-->>App: 422 {error: EXTRACTION_FAILED, image_url: ...}

    App-->>App: Show manual entry form
    Note over App: User can type receipt manually
    Note over App: image_url saved for future retry
```

### 5.4 Downstream Async — Nutrition Service Triggered

```mermaid
sequenceDiagram
    participant DB as PostgreSQL
    participant Bus as pg_notify
    participant NutriEdge as Nutrition Edge Function
    participant OFF as Open Food Facts
    participant USDA as USDA FoodData

    DB->>Bus: NOTIFY receipt_processed {receipt_id, store_type: 'grocery'}

    Note over Bus: Only triggers if store_type = grocery

    Bus->>NutriEdge: receipt_id
    NutriEdge->>DB: SELECT receipt_items WHERE receipt_id = ?

    loop For each item
        NutriEdge->>DB: Check food_item_cache
        alt Cache HIT
            DB-->>NutriEdge: Cached nutrients
        else Cache MISS
            NutriEdge->>OFF: Search by item name (AU locale)
            OFF-->>NutriEdge: Nutrient data per 100g
            alt OFF not found
                NutriEdge->>USDA: Search fallback
                USDA-->>NutriEdge: Nutrient data
            end
            NutriEdge->>DB: INSERT food_item_cache
        end
    end

    NutriEdge->>NutriEdge: Calculate weekly totals × household_size
    NutriEdge->>DB: UPSERT nutrition_summaries (week_start)
```

---

## 6. Data Architecture

### Entity Relationship Diagram

```mermaid
erDiagram
    users {
        uuid id PK
        text email
        text auth_provider
        int household_size
        text postcode
        text default_store
        text premium_tier
        bool onboarding_done
        timestamptz created_at
    }

    receipts {
        uuid id PK
        uuid user_id FK
        text store_name
        text store_type
        date purchase_date
        jsonb extracted_data
        decimal total_amount
        decimal gst_amount
        decimal confidence_score
        text model_used
        bool fallback_used
        text image_url
        timestamptz created_at
    }

    receipt_items {
        uuid id PK
        uuid receipt_id FK
        text item_name
        text item_name_normalised
        decimal quantity
        decimal unit_price
        decimal total_price
        text category
        decimal confidence
    }

    nutrition_summaries {
        uuid id PK
        uuid user_id FK
        date week_start
        int household_size
        decimal energy_kj
        decimal protein_g
        decimal carbs_g
        decimal fat_g
        decimal fibre_g
        decimal sugar_g
        decimal iron_mg
        decimal calcium_mg
        decimal vitamin_d_mcg
        decimal folate_mcg
        decimal coverage_pct
        timestamptz calculated_at
    }

    food_item_cache {
        uuid id PK
        text item_name_normalised
        text source
        bool is_estimate
        jsonb nutrients_json
        timestamptz cached_at
    }

    subscriptions {
        uuid id PK
        uuid user_id FK
        text stripe_sub_id
        text tier
        text status
        timestamptz current_period_end
    }

    users ||--o{ receipts : "owns"
    receipts ||--o{ receipt_items : "contains"
    users ||--o| nutrition_summaries : "has weekly"
    users ||--o| subscriptions : "has"
```

### Data Flow Between Services

```
receipts + receipt_items (Scan Service writes)
        │
        ├──▶ nutrition_summaries (Nutrition Service writes, reads receipt_items)
        │
        ├──▶ purchase_history    (Phase 2 — Shopping List Service writes)
        │
        └──▶ price_history       (Phase 2 — Price Service writes)
```

**Rule:** Services own their write tables. No service writes to another service's table.

---

## 7. Infrastructure & Deployment

### POC Infrastructure

```
┌──────────────────────────────────────────────────────────────────┐
│                      POC Infrastructure                           │
│                                                                    │
│  ┌─────────────────┐         ┌───────────────────────────────┐   │
│  │  Mobile Client  │         │         Supabase (Pro)         │   │
│  │                 │         │                                │   │
│  │  React Native   │─HTTPS──▶│  Edge Functions (Deno)         │   │
│  │  Expo SDK 51+   │         │  ├── /scan                     │   │
│  │                 │         │  ├── /scan/:id                 │   │
│  │  iOS + Android  │         │  ├── /profile                  │   │
│  └─────────────────┘         │  └── /nutrition/weekly         │   │
│                               │                                │   │
│                               │  PostgreSQL (shared DB)        │   │
│                               │  Storage (receipt images)      │   │
│                               │  Auth (JWT issuer)             │   │
│                               │  Realtime (pg_notify relay)    │   │
│                               └───────────┬───────────────────┘   │
│                                           │                        │
│                    ┌──────────────────────┼──────────────────┐    │
│                    ▼                      ▼                   ▼    │
│           ┌────────────────┐   ┌──────────────────┐  ┌──────────┐ │
│           │ Gemini 2.0     │   │ Claude Haiku 4.5 │  │  Sentry  │ │
│           │ Flash          │   │ (Anthropic)      │  │  (free)  │ │
│           │ (Google AI)    │   │ fallback only    │  └──────────┘ │
│           │ Free tier      │   └──────────────────┘              │
│           └────────────────┘                                      │
└──────────────────────────────────────────────────────────────────┘
```

### Deployment Environments

| Environment | Purpose | Config |
|-------------|---------|--------|
| `local` | Developer testing | Supabase local CLI, real AI keys |
| `staging` | Pre-release testing | Supabase staging project, AI keys |
| `production` | Live users | Supabase Pro project, AI keys |

### Build & Release Pipeline (POC)

```
Developer pushes to main
        │
        ├──▶ Supabase CLI: supabase functions deploy (auto via GitHub Action)
        │
        └──▶ EAS Build: eas build --profile preview (TestFlight + Play Store Internal)
```

---

## 8. POC Component Inventory

Complete checklist of every piece needed to run the POC end-to-end.

### External Accounts & API Keys

| Service | Purpose | Cost | Action Required |
|---------|---------|------|-----------------|
| **Supabase** | DB + Auth + Edge Functions + Storage | $25/mo (Pro) | Create project at supabase.com |
| **Google AI Studio** | Gemini 2.0 Flash API key | Free (1,500 req/day) | Get key at aistudio.google.com |
| **Anthropic** | Claude Haiku 4.5 fallback | ~$0.10/mo | Get key at console.anthropic.com |
| **Sentry** | Crash reporting | Free | Create project at sentry.io |
| **Apple Developer** | TestFlight + iOS signing | $149/year | enroll.developer.apple.com |
| **Google Play Console** | Android beta | $38 one-time | play.google.com/console |
| **Expo / EAS** | Build + deploy | Free (hobby) | expo.dev |

### Backend Components (Edge Functions)

| Component | File | POC | Notes |
|-----------|------|-----|-------|
| Auth middleware | `lib/auth.ts` | ✅ | Shared across all functions |
| Request validator | `lib/validator.ts` | ✅ | zod schemas |
| Gemini client | `lib/gemini.ts` | ✅ | Primary model |
| Claude Haiku client | `lib/haiku.ts` | ✅ | Fallback model |
| AI orchestrator | `lib/ai-orchestrator.ts` | ✅ | Routes primary → fallback |
| Prompt builder | `lib/prompts.ts` | ✅ | AU-specific extraction prompt |
| Response validator | `lib/schema.ts` | ✅ | Validate AI JSON output |
| Confidence scorer | `lib/confidence.ts` | ✅ | Per-field + overall |
| Category tagger | `lib/categories.ts` | ✅ | Static lookup table |
| DB writer | `lib/db.ts` | ✅ | Supabase client wrapper |
| Event emitter | `lib/events.ts` | ✅ | pg_notify wrapper |
| Error handler | `lib/errors.ts` | ✅ | Typed error responses |
| POST /scan | `functions/scan/index.ts` | ✅ | Main endpoint |
| GET /scan/:id | `functions/scan/[id].ts` | ✅ | Fetch single receipt |
| PATCH /scan/:id/confirm | `functions/scan/confirm.ts` | ⏸ | Phase 2 |
| GET /scans | `functions/scans/index.ts` | ⏸ | Phase 2 |

### Database Objects

| Object | Type | POC | Notes |
|--------|------|-----|-------|
| `users` | Table | ✅ | Created by Auth Service |
| `receipts` | Table | ✅ | Core scan record |
| `receipt_items` | Table | ✅ | Line items |
| `food_item_cache` | Table | ✅ | Created by Nutrition Service |
| `nutrition_summaries` | Table | ✅ | Created by Nutrition Service |
| `subscriptions` | Table | ⏸ | Phase 2 — Stripe integration |
| `purchase_history` | Table | ⏸ | Phase 2 — Shopping List |
| RLS on all tables | Policy | ✅ | Mandatory, not optional |
| `idx_receipts_user_date` | Index | ✅ | Core query pattern |
| `idx_items_receipt` | Index | ✅ | JOIN performance |
| `idx_items_name_norm` | Index | ✅ | Downstream matching |
| `receipt_processed` channel | pg_notify | ✅ | Event bus |
| `receipts/` bucket | Storage | ✅ | User-scoped policies |

### Mobile Client Components

| Component | Package | POC | Notes |
|-----------|---------|-----|-------|
| Camera screen | `expo-camera` | ✅ | Full-screen capture |
| Image picker (gallery) | `expo-image-picker` | ✅ | Fallback for existing photos |
| Image compression | `expo-image-manipulator` | ✅ | Resize before upload |
| Secure token storage | `expo-secure-store` | ✅ | Never AsyncStorage for JWTs |
| Supabase client | `@supabase/supabase-js` | ✅ | API + auth |
| State management | `zustand` | ✅ | Local UI state |
| Server state | `@tanstack/react-query` | ✅ | Fetching, caching, invalidation |
| Crash reporting | `@sentry/react-native` | ✅ | POC needs this for debugging |
| Offline queue | `expo-sqlite` | ⏸ | Phase 2 |
| Push notifications | `expo-notifications` | ⏸ | Phase 2 |

### UI Screens (POC)

| Screen | Route | POC | Description |
|--------|-------|-----|-------------|
| Login / Register | `/auth` | ✅ | Email + password only (POC) |
| Camera | `/scan` | ✅ | Full-screen camera + capture button |
| Processing | `/scan/processing` | ✅ | Loading state while AI processes |
| Scan Result | `/scan/result` | ✅ | Show extracted receipt + items |
| Receipt History | `/receipts` | ✅ | List of past scans |
| Receipt Detail | `/receipts/:id` | ✅ | Full receipt view |
| Profile | `/profile` | ✅ | Household size, postcode, store |
| Nutrition Weekly | `/nutrition` | ✅ | Basic macro summary |

---

## 9. Architecture Decision Records (ADRs)

### ADR-001: Single-Step Vision over Two-Step OCR + LLM

**Status:** Accepted
**Date:** June 2026

**Context:** Original design used Google Cloud Vision for OCR (text extraction from image) followed by a separate Claude API call for structured extraction from that text. This approach costs ~AU$55/month at MVP scale.

**Decision:** Replace both steps with a single multimodal LLM call (Gemini 2.0 Flash). The model reads the image directly and returns structured JSON in one request.

**Consequences:**
- ✅ ~100× cost reduction (free tier covers full POC phase)
- ✅ Simpler pipeline — one external dependency instead of two
- ✅ Lower latency (~2.5s vs ~4s combined)
- ✅ One API key to manage
- ⚠️ Single point of failure (mitigated by Claude Haiku fallback)
- ⚠️ Gemini free tier has 1,500 req/day cap (sufficient for POC; upgrade if needed)

---

### ADR-002: Claude Haiku as Fallback (Not Gemini Pro)

**Status:** Accepted
**Date:** June 2026

**Context:** When Gemini Flash returns low confidence (< 0.80), we need a fallback model. Options were: retry Gemini Flash, upgrade to Gemini Pro, or use a different provider entirely.

**Decision:** Use Claude Haiku 4.5 as fallback.

**Consequences:**
- ✅ Different provider = uncorrelated failures (if Gemini has an outage, Haiku is unaffected)
- ✅ Very low cost ($0.25/1M input tokens) — fallback is used < 10% of the time
- ✅ Claude Haiku has excellent JSON reliability, different strengths to Gemini
- ⚠️ Two API keys to manage (acceptable)
- ❌ Retrying Gemini Flash rejected — if it failed once, same image/model likely fails again

---

### ADR-003: Supabase Edge Functions over Dedicated Server

**Status:** Accepted
**Date:** June 2026

**Context:** Backend needs to be deployed somewhere. Options: Supabase Edge Functions, standalone Deno/Node server (Railway, Fly.io), or AWS Lambda.

**Decision:** Supabase Edge Functions for all backend logic.

**Consequences:**
- ✅ Collocated with Postgres — no network hop for DB queries
- ✅ Single vendor for DB + Auth + Functions + Storage
- ✅ No server to provision or maintain
- ✅ Free tier generous enough for POC
- ⚠️ Deno runtime (not Node.js) — some npm packages unavailable, use JSR alternatives
- ⚠️ 150ms cold start — acceptable at POC scale

---

### ADR-004: pg_notify as Event Bus

**Status:** Accepted
**Date:** June 2026

**Context:** After a receipt is scanned, downstream services (Nutrition, Purchase History) need to be notified. Options: synchronous calls within the scan function, a message queue (Redis, SQS), Supabase Realtime, or pg_notify.

**Decision:** pg_notify for inter-service events at POC scale.

**Consequences:**
- ✅ Native to Postgres — no extra infrastructure
- ✅ Transactional — event only fires if the DB INSERT commits
- ✅ Zero cost, zero setup
- ⚠️ Not persistent — if a listener is down, the event is lost (acceptable at POC scale)
- ⚠️ At 100K+ users: migrate to a proper queue (Upstash, Redis Streams) — not a concern now

---

### ADR-005: Row Level Security on Every Table

**Status:** Accepted — Non-negotiable
**Date:** June 2026

**Context:** HouseSmart stores sensitive financial and health data. Authorization could be done at the application layer (Edge Function checks user_id) or at the database layer (RLS).

**Decision:** RLS mandatory on every table, every query.

**Consequences:**
- ✅ Defense-in-depth — even if Edge Function has a bug, DB won't return wrong user's data
- ✅ Privacy Act 1988 compliance — data isolation is enforced at the lowest level
- ✅ Supabase enforces this automatically for Supabase Auth users via `auth.uid()`
- ⚠️ Edge Functions using SERVICE_ROLE_KEY bypass RLS — must be careful; prefer ANON_KEY + JWT

---

## 10. Non-Functional Requirements

### Performance

| Metric | Target | Measurement Method |
|--------|--------|--------------------|
| Scan end-to-end (P95) | < 5 seconds | Sentry performance transactions |
| Gemini extraction (P95) | < 3 seconds | Edge Function timing |
| DB write (P95) | < 200ms | Supabase dashboard |
| App cold start iOS | < 2 seconds | Manual + automated testing |
| App cold start Android | < 3 seconds | Manual + automated testing |

### Accuracy

| Receipt Type | Target | Measurement |
|-------------|--------|-------------|
| Woolworths | ≥ 92% item-level | Manual test set: 50 receipts |
| Coles | ≥ 92% item-level | Manual test set: 50 receipts |
| ALDI | ≥ 80% item-level | Manual test set: 30 receipts |
| Utilities | ≥ 95% (fewer fields) | Manual test set: 20 bills |

### Availability

| Component | Target |
|-----------|--------|
| Supabase | 99.9% (Pro SLA) |
| Gemini API | Best effort (Google SLA ~99.9%) |
| Full scan pipeline | ≥ 99.5% (includes fallback path) |

### Scalability Thresholds

| User Count | Current Architecture Sufficient? | Change Required |
|------------|----------------------------------|-----------------|
| 0 – 5,000 | ✅ Yes | Nothing |
| 5,000 – 50,000 | ✅ Yes | Upgrade Supabase tier |
| 50,000 – 200,000 | ⚠️ Partially | Add read replica, consider Redis cache |
| 200,000+ | ❌ No | Migrate to dedicated infra, proper message queue |

---

## 11. Error Handling Strategy

### Error Classification

```
VALIDATION_ERROR     → 400  Client sent invalid request (wrong mime type, file too large)
AUTH_ERROR           → 401  Missing or expired JWT
FORBIDDEN            → 403  Valid JWT but wrong user for resource
EXTRACTION_FAILED    → 422  Both AI models failed to extract valid data
STORAGE_ERROR        → 500  Supabase Storage upload failed
DB_ERROR             → 500  Database write failed
AI_TIMEOUT           → 504  AI model did not respond within threshold
```

### Recovery Paths

| Error | User Experience | Backend Action |
|-------|----------------|----------------|
| `EXTRACTION_FAILED` | Show manual entry form, image saved | Log to Sentry, keep image in Storage for retry |
| `STORAGE_ERROR` | Retry automatically (3×) | Alert if persistent |
| `DB_ERROR` | Show generic error, prompt retry | Alert if persistent |
| `AI_TIMEOUT` | Trigger fallback model immediately | Log timeout duration |
| Network offline | Queue locally, show "will sync when online" | Nothing — client handles |

---

## 12. Security Architecture

```
Layer              Control
─────────────────────────────────────────────────────────
Transport          HTTPS everywhere, HSTS headers
Authentication     Supabase Auth JWT (RS256), 1hr expiry + refresh token
Authorisation      Row Level Security on all PostgreSQL tables
API Keys           Only in Edge Function env vars — never shipped in mobile client
Image Storage      Supabase Storage with user-scoped signed URLs
Token Storage      expo-secure-store (iOS Keychain / Android Keystore)
AI Requests        No PII in prompts beyond what is in the image
Data Deletion      CASCADE DELETE — user delete purges all rows + images
Logging            No PII in Sentry events — receipt_id only, never item names
```

---

## 13. Open Questions & Risks

| # | Question / Risk | Impact | Owner | Resolution By |
|---|----------------|--------|-------|---------------|
| 1 | Gemini 2.0 Flash accuracy on ALDI receipts (dense layout, no item names sometimes) | High | Engineering | Test 30 ALDI receipts before POC launch |
| 2 | Gemini free tier: 1,500 req/day — what happens on day we exceed? | Medium | Engineering | Set up billing alert; upgrade to pay-as-you-go ($0.10/1M tokens) |
| 3 | pg_notify reliability: if Nutrition Edge Function is not listening, event is lost | Medium | Engineering | Add retry job via pg_cron: reprocess receipts where nutrition_summary is null |
| 4 | HEIC format (default iPhone format) — does Gemini handle natively? | High | Engineering | Test before POC launch; add client-side HEIC→JPEG conversion if needed |
| 5 | Privacy Act compliance: receipt images stored indefinitely by default | High | Legal/Product | Add 12-month auto-delete policy on Storage bucket via lifecycle rule |
| 6 | Supabase Edge Function 150ms cold start adds to P95 latency | Low | Engineering | Monitor; Supabase Pro has lower cold starts than free tier |

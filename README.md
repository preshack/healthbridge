# HealthBridge

A WhatsApp health assistant written in TypeScript and Fastify. It answers questions in 9 languages (English, Spanish, Chinese, Hindi, Arabic, Vietnamese, Korean, Tagalog, Portuguese), checks drug interactions against FDA data, reads prescriptions and discharge documents from photos/PDFs, finds nearby community health centers, and routes emergency phrases straight to a 911 instruction without invoking an LLM.

## Features

| Feature | How it works |
|---------|--------------|
| Emergency override | Keyword/regex match in 9 languages (`src/data/emergency_keywords.ts`) runs before any AI call and returns a 911 / EMTALA response. |
| Conversational symptom triage | Multi-turn questionnaire (`src/flows/triage.ts`) followed by MedlinePlus Connect guidance with local fallbacks (`src/services/medlineplus.ts`). |
| Drug interaction check | Drug names are normalized with NIH RxNorm (`src/services/rxnorm.ts`) and checked against openFDA FAERS adverse-event counts and drug labels (`src/services/openfda.ts`). |
| Prescription / document reader | Photos and PDFs are processed in `src/services/vision.ts` (text PDFs via `pdf-parse`; images via Koncile when `KONCILE_API_KEY` is set, otherwise a Hugging Face Inference Endpoint). Extracted medications flow through RxNorm/openFDA and K2 Think V2 explanations (`src/flows/medication.ts`). |
| Pill identification | Image analysis through OpenRouter vision (`src/services/openrouter.ts`), verified against FDA data and explained with K2 Think V2 (`src/webhook.ts`). |
| Clinic finder | ZIP code is geocoded with Zippopotam.us, then Haversine distance is used to rank bundled FQHC records (`src/services/fqhc.ts`). The bundled dataset `src/data/fqhc_data.json` contains **20 sample clinics** in NJ, NY, PA, and DC — it is not the full CMS FQHC list. |
| Medication reminders | In-memory reminder flow with a TAKEN acknowledgment and a 3-step escalation definition (`src/flows/reminder.ts`). The current implementation schedules the initial reminder after 60 seconds (demo timing). |
| Language support | 9 languages (`en`, `es`, `zh`, `hi`, `ar`, `vi`, `ko`, `tl`, `pt`) with auto-detection via intent classification and keyword checks. |

## WhatsApp integration

- Inbound and outbound messages use **Baileys** (`@whiskeysockets/baileys`), a WhatsApp Web multi-device client. On first run, scan the QR code at `http://localhost:3000/qr`; credentials are stored in `auth_info_baileys/` (gitignored).
- Meta's Graph API is used only for one optional path: when a webhook payload includes a `media_id` without a buffer, `src/webhook.ts` downloads the full-resolution original with `WHATSAPP_TOKEN`.
- There is **no Twilio integration** and no inbound webhook signature verification; access to the Baileys session is controlled by the linked-device QR pairing.

## AI stack

| Component | Role |
|-----------|------|
| K2 Think V2 (`MBZUAI-IFM/K2-Think-v2` via `https://api.k2think.ai/v1`) | Deep reasoning, explanations, medication analysis (`src/services/k2-think.ts`). |
| OpenRouter (`anthropic/claude-3-haiku`) | Intent detection, fallback chat, vision/pill analysis (`src/services/openrouter.ts`). |
| Koncile API | Preferred async document/image extraction when `KONCILE_API_KEY` is set. |
| Hugging Face Inference Endpoint | Fallback image OCR when `HF_TOKEN` and `HF_ENDPOINT` are set. |

## Data sources

| Source | Used for |
|--------|----------|
| NIH RxNorm (`rxnav.nlm.nih.gov`) | Drug name normalization to RxCUI. |
| openFDA (`api.fda.gov`) | FAERS adverse-event counts and drug label information. |
| NIH MedlinePlus Connect | Symptom guidance, with bundled fallbacks in `src/data/symptom_fallbacks.ts`. |
| Zippopotam.us | ZIP code to latitude/longitude lookup for the clinic finder. |
| Bundled FQHC data | 20 sample clinics in `src/data/fqhc_data.json`. |

## Getting started

Prerequisites: Node.js 18+ and npm.

```bash
git clone https://github.com/preshack/healthbridge.git
cd healthbridge
npm install
cp .env.example .env
# Fill in the values in .env (see table below)
npm run dev
```

`npm run dev` starts the Fastify server with `tsx` and the Baileys WhatsApp client. Open `http://localhost:3000/qr` to scan the pairing QR code. Other endpoints: `/` (status), `/health` (configuration summary), `POST /send` (`{ "to": "...", "message": "..." }`).

Build and run:

```bash
npm run build
npm start
```

There is currently no automated test suite.

## Environment variables

Copy `.env.example` to `.env`. Every variable the code reads is listed below.

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `HMAC_SECRET` | Yes | none | Secret for HMAC-SHA256 phone hashing. The server throws on startup if unset. Generate with `openssl rand -hex 32`. |
| `PORT` | No | `3000` | HTTP port for the Fastify server. |
| `K2_API_KEY` | No | empty | K2 Think V2 API key. Without it, chat falls back to OpenRouter. |
| `K2_BASE_URL` | No | `https://api.k2think.ai/v1` | K2 Think API base URL. |
| `OPENROUTER_API_KEY` | No | empty | OpenRouter API key for intent detection, fallback chat, and image analysis. |
| `KONCILE_API_KEY` | No | empty | Koncile API key. When set, Koncile is used for document extraction and the HF path is skipped. |
| `KONCILE_API_URL` | No | `https://api.koncile.ai` | Koncile API base URL. |
| `HF_TOKEN` | No | empty | Hugging Face token for the fallback vision endpoint. |
| `HF_ENDPOINT` | No | empty | Hugging Face Inference Endpoint URL. Required when `HF_TOKEN` is used. |
| `WHATSAPP_TOKEN` | No | empty | Meta Graph API access token used to download full-resolution media by `media_id`. |

## Project structure

```
healthbridge/
├── src/
│   ├── test-server.ts        # Fastify server + bot startup
│   ├── webhook.ts            # Message routing and media handling
│   ├── prompts.ts            # Prompt templates
│   ├── data/                 # Emergency keywords, messages, rights text, symptom fallbacks, FQHC data
│   ├── flows/                # Emergency, triage, medication, provider, reminder flows
│   ├── services/             # WhatsApp/Baileys, OpenRouter, K2, vision, RxNorm, openFDA, MedlinePlus, FQHC, security, session
│   └── types/                # TypeScript types
├── .env.example
├── package.json
├── tsconfig.json
├── PROMPT_ENGINEERING.md     # Prompt design notes
└── README.md
```

## Security notes

- Phone numbers are hashed with HMAC-SHA256 before being used as session/rate-limit keys (`src/services/security.ts`); raw numbers are kept only in the in-memory session object.
- Rate limiting: 30 messages per 10 minutes per hashed phone.
- Input is sanitized (HTML stripped, max 2000 characters).
- Sessions are in-memory with a 30-minute expiry (`src/services/session.ts`).
- `HMAC_SECRET` is required; there is no built-in fallback secret.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Preshak Bhattarai.

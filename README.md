<!--
  STREET VENDOR DIGITALIZATION AGENT — AURORA GLASS PROJECT README
  ─────────────────────────────────────────────────────────────────
  Dark:  #0b1220 panel · #f5f7ff text · orange #ff9f0a · amber #ffd60a
  Light: #f7f9fc page · #141a24 text · orange #c25600
  Rhythm: hero → badges → live links → problem → features → architecture →
          caching → knowledge → API → stack → quickstart → tests →
          security → impact → project map.
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img alt="Street Vendor Digitalization Agent — multilingual AI agent that turns India's street vendors into digitally visible businesses" src="./assets/hero.svg" width="100%">
</picture>

<br/>

<div align="center">

[![Live App](https://img.shields.io/badge/Live%20App-Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://streetvendordigitalizationagent.netlify.app/agent)
[![API](https://img.shields.io/badge/API-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://street-vendor-digitalization-agent-isog.onrender.com/api/health)
[![IBM watsonx.ai](https://img.shields.io/badge/AI-IBM%20watsonx.ai-054ADA?style=for-the-badge&logo=ibm&logoColor=white)](https://cloud.ibm.com)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-HNSW%20cosine-FF6F00?style=for-the-badge)](https://www.trychroma.com/)
[![PWA](https://img.shields.io/badge/PWA-offline%20ready-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)](https://streetvendordigitalizationagent.netlify.app)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](Dockerfile)

</div>

<br/>

> **AICTE-IBM SkillsBuild Internship 2026 — Problem Statement No. 29** · In association with Edunet Foundation
>
> An AI-powered multilingual agent that transforms India's street vendors into digitally visible businesses through intelligent consultation, government scheme navigation, and digital tool generation.

<div align="center">

### [🚀 Launch the Agent](https://streetvendordigitalizationagent.netlify.app/agent) · [📊 Open the Dashboard](https://streetvendordigitalizationagent.netlify.app/dashboard)

</div>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ the-problem`

India's **5 crore street vendors** are excluded from the digital economy by three compounding barriers:

| Barrier | What it looks like on the ground |
|---|---|
| 🗣️ **Language** | Limited English proficiency blocks every English-only portal and guide |
| 📚 **Fragmented information** | UPI, listings, schemes, and pricing tips scattered across dozens of sources |
| 🏛️ **Bureaucratic complexity** | PM SVANidhi, FSSAI, Udyam, e-Shram — each with its own forms and rules |

**The solution:** a single integrated platform that handles every digitalization need through **natural conversation in 8 Indian languages** — no typing required, no English required.

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ core-features`

<table>
<tr>
<td width="50%" valign="top">

### 🤖 AI Multilingual Consultation
Ask anything about going digital — UPI setup, government schemes, Google listing, SEO tips — and get personalised answers in your language.

**Powered by:** Llama 3.3 70B Instruct + RAG over a curated knowledge base.

</td>
<td width="50%" valign="top">

### 📦 Digital Kit Generator
A complete transformation package: vendor profile, UPI guide, matching schemes, SEO tips, and a print-ready QR business card with your UPI payment link.

</td>
</tr>
<tr>
<td valign="top">

### 🗺️ Interactive Vendor Map
Leaflet.js map of registered vendors across 6 Indian cities with geolocation, city filtering, and business-type filtering.

</td>
<td valign="top">

### ✅ PM SVANidhi Eligibility Checker
Instant eligibility assessment for government working-capital loans based on Certificate of Vending, Letter of Recommendation, and vendor status.

</td>
</tr>
<tr>
<td valign="top">

### 📈 Demand Forecasting
7-day demand predictions across product categories with trend analysis and seasonal adjustments.

</td>
<td valign="top">

### 📊 Analytics Dashboard
Real-time charts: city-wise distribution, business-type breakdown, UPI adoption rates.

</td>
</tr>
<tr>
<td valign="top">

### 🎤 Voice Input
Speak your query in any supported language via the Web Speech API — designed for low-literacy users.

</td>
<td valign="top">

### 🔒 Production-grade Security
Rate limiting, XSS protection, input sanitisation, CORS configuration, security headers.

</td>
</tr>
</table>

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ architecture`

```mermaid
flowchart LR
    subgraph FE["Frontend — Netlify CDN"]
        PWA["PWA · HTML5 + CSS3 + ES6<br/>Leaflet map · Chart.js · Web Speech"]
    end

    subgraph BE["Backend — Render · Docker"]
        API["FastAPI · 27 routes<br/>Pydantic validation"]
        RAG["RAG pipeline<br/>ChromaDB HNSW · multilingual-e5-large"]
        CACHE["3-tier cache<br/>demo responses · TTL LRU"]
        TOOLS["Tools<br/>QR · forecast · scheme check · geocode"]
    end

    subgraph AI["IBM watsonx.ai — Sydney"]
        LLM["Llama 3.3 70B Instruct"]
        EMB["multilingual-e5-large embeddings"]
    end

    PWA -->|"HTTPS / JSON"| API
    API --> CACHE
    CACHE -->|"miss"| RAG
    RAG --> EMB
    RAG --> LLM
    API --> TOOLS
```

### Request flow

```mermaid
flowchart TD
    Q["👤 User query"] --> L["🔍 Language detection"]
    L --> C{"📋 Cache hit?"}
    C -->|"yes — 0 tokens"| R["✅ Cached response"]
    C -->|"no"| D["📄 Document retrieval"]
    D --> P["✍️ Prompt construction"]
    P --> G["🤖 Llama 3.3 70B generation"]
    G --> S["💾 Cache + return"]
    S --> O["👤 Response"]
```

### 3-tier token optimisation

| Tier | Mechanism | Token cost | Savings |
|---|---|---|---|
| 🥇 | Demo response cache (pre-computed, 8 languages) | **Zero** | 100% |
| 🥈 | Query result cache (TTL-based LRU, 1,000 entries) | **Zero** | 100% |
| 🥉 | Fresh RAG pipeline (embed → retrieve → generate) | ~45 tokens | Baseline |

> 💡 **Result:** 70–80% reduction in API consumption versus naive RAG — roughly **170 queries/day** inside the free-tier budget (5K embed / 10K generate tokens daily).

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ knowledge-base`

**24 curated documents across 6 categories:**

| Category | Docs | Coverage |
|---|---|---|
| 🏛️ Government schemes | 6 | PM SVANidhi · MSME Udyam · Mudra · FSSAI · e-Shram · Digital India |
| 💳 UPI setup | 4 | PhonePe · Paytm · Google Pay · BHIM step-by-step guides |
| 🌐 Online listing | 5 | Google Business · Swiggy/Zomato · Meesho/GlowRoad · WhatsApp Business |
| 🔍 Local SEO | 1 | Hyperlocal SEO strategy for Indian vendors |
| 🤝 Customer engagement | 2 | Festival pricing · QR branding · loyalty programs |
| 🏙️ City data | 6 | Pune · Mumbai · Chennai · Bangalore · Surat · Delhi |

### Languages supported

| Language | Code | Script | Language | Code | Script |
|---|---|---|---|---|---|
| English | `en` | Latin | Telugu | `te` | Telugu |
| हिन्दी Hindi | `hi` | Devanagari | ಕನ್ನಡ Kannada | `kn` | Kannada |
| मराठी Marathi | `mr` | Devanagari | ગુજરાતી Gujarati | `gu` | Gujarati |
| தமிழ் Tamil | `ta` | Tamil | বাংলা Bengali | `bn` | Bengali |

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ api`

**27 REST routes** on FastAPI. The core set:

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/query` | RAG-based multilingual Q&A |
| `POST` | `/api/generate-kit` | Full digital kit with QR business card |
| `POST` | `/api/qr` | UPI QR code generation |
| `GET` | `/api/vendors` · `POST /api/vendors` | List / register vendors |
| `GET` | `/api/analytics` | Dashboard statistics |
| `GET` | `/api/forecast` | 7-day demand forecast |
| `POST` | `/api/scheme-check` | PM SVANidhi eligibility |
| `GET` | `/api/schemes` | Government schemes list |
| `GET` | `/api/geocode` | OpenStreetMap Nominatim geocoding |
| `GET` | `/api/cities` | Supported cities |
| `GET` | `/api/recommendations` | Personalised recommendations |
| `GET` | `/api/health` | System health status |
| `GET` | `/api/monitoring/tokens` | Token usage statistics |
| `POST` | `/api/build-index` | Rebuild the vector index (self-heals on dimension mismatch) |

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ stack`

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | HTML5, CSS3, JavaScript (ES6+) | Zero-framework PWA — loads on 3G |
| Mapping | Leaflet.js + OpenStreetMap | Vendor geolocation |
| Charts | Chart.js | Analytics visualisation |
| Voice | Web Speech API | Multilingual voice input |
| Backend | Python 3.11 + FastAPI + Pydantic 2.x | REST API + validation |
| Vector DB | ChromaDB (HNSW cosine) | Document retrieval |
| Generation | Llama 3.3 70B Instruct (watsonx.ai) | Answers + kits |
| Embeddings | multilingual-e5-large | 384-dim multilingual vectors |
| Geocoding | OpenStreetMap Nominatim | Location services |
| Offline | IndexedDB + service worker | PWA offline support |
| Hosting | Netlify (frontend) · Render (backend) | Split deployment |
| Container | Docker + docker-compose | Reproducible deployment |

<div align="center">
<img src="https://skillicons.dev/icons?i=python,fastapi,html,css,js,docker,git,github" height="40" alt="Python, FastAPI, HTML, CSS, JS, Docker, Git">
</div>

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ quickstart`

```bash
git clone https://github.com/Veeresh-Math/Street-Vendor-Digitalization-Agent.git
cd Street-Vendor-Digitalization-Agent

pip install -r requirements.txt
cp .env.example .env            # add IBM watsonx.ai credentials

uvicorn backend.main:app --reload --port 8000
```

**Docker:**

```bash
docker-compose up --build
```

Then open `frontend/index.html` or run the bundled `run.bat` helper.

<details>
<summary><b>Tests — 62 unit tests with pytest</b></summary>

```bash
pytest tests/ -v
```

Covers API endpoints, the RAG pipeline, QR generation, vendor management, forecasting, the scheme checker, geocoding, and monitoring.

</details>

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ security`

| Feature | Implementation |
|---|---|
| 🚦 Rate limiting | 30 requests / minute per IP |
| 🛡️ XSS protection | HTML entity escaping on all inputs |
| ✅ Input sanitisation | Pydantic validators + regex UPI validation |
| 🔐 CORS | Controlled cross-origin access |
| 📋 Security headers | `X-Frame-Options`, `X-Content-Type-Options`, `X-XSS-Protection` |
| 🔑 Secrets | Credentials only via environment variables — never committed |

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ impact`

| Metric | Value |
|---|---|
| 🏪 Street vendors in India | **5 Crore+** |
| 🗣️ Languages supported | **8** |
| 🏛️ Government schemes covered | **6** |
| 🏙️ Cities with specific data | **6** |
| 📚 Knowledge documents | **24** |
| 🔌 API endpoints | **27** |
| 🧪 Unit tests | **62** |
| 💰 Token savings | **70–80%** |

<br/>

## `$ project-map`

```
Street-Vendor-Digitalization-Agent/
├── backend/
│   ├── main.py              # FastAPI app + 27 routes
│   ├── models.py            # Pydantic schemas
│   ├── ibm_client.py        # watsonx.ai SDK client
│   ├── rag_pipeline.py      # RAG pipeline with 3-tier caching
│   ├── rag_query_cache.py   # TTL LRU query cache
│   ├── knowledge_base.py    # 24 curated domain documents
│   ├── demo_responses.py    # Pre-computed answers (8 languages)
│   ├── qr_generator.py      # QR codes + business cards
│   ├── geocoder.py          # Nominatim geocoding
│   ├── vendor_store.py      # Vendor registry + persistence
│   ├── forecast.py          # Demand forecasting
│   ├── scheme_checker.py    # PM SVANidhi eligibility logic
│   └── monitoring.py        # Request logging + token stats
├── frontend/
│   ├── index.html           # Landing page
│   ├── agent.html           # Chat + digital kit
│   ├── dashboard.html       # Analytics
│   ├── css/                 # Design system + responsive styles
│   ├── js/                  # chat · kit · vendor-map · dashboard · voice · offline · scheme-checker · geo
│   ├── manifest.json        # PWA manifest
│   └── service-worker.js    # Offline caching
├── tests/                   # 62 pytest unit tests
├── static/generated/        # QR output (runtime)
├── Dockerfile · docker-compose.yml
├── render.yaml · netlify.toml
├── requirements.txt
└── README.md
```

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

<div align="center">

### 🏆 Key Achievements

✅ **70–80% token savings** via 3-tier caching · ✅ **8 Indian languages** with native scripts · ✅ **Zero-framework frontend** · ✅ **Self-healing vector index** · ✅ **Production-grade security** · ✅ **Split cloud deployment**

<sub>Built for **AICTE-IBM SkillsBuild Internship 2026 — Problem Statement 29** · Powered by IBM watsonx.ai Llama 3.3 70B + multilingual-e5-large + ChromaDB</sub>

<sub>Designed &amp; built by <strong>Veeresh Math</strong> · 2026 · Aurora Glass system</sub>

</div>

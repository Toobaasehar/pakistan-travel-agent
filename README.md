# 🇵🇰 Pakistan Travel Agent — Complete v1.1

An AI-powered intelligent trip planner and travel assistant for Pakistan tourism. Featuring real, verified destinations across all 4 provinces (Punjab, Sindh, Khyber Pakhtunkhwa, Balochistan), Gilgit-Baltistan, Azad Kashmir, and Islamabad Capital Territory.

Includes a modern interactive web UI, OpenStreetMap integration, an intelligent tool-calling agent, a ML-based budget/clustering layer, and user accounts (wishlist + saved trips).

---

## 🌟 Key Features

- **Comprehensive Travel Database**: 376+ destinations across all 156+ districts with coordinates, budget estimates, best seasons, and real Wikipedia photos.
- **AI Agent Intelligence**: Tool-calling agent (Groq / Claude / rule-based fallback) that searches destinations, plans multi-day itineraries, and calculates live budgets.
- **Direct Distance & Route Planner**: Point-to-point road distance (km), driving hours, motorway/highway breakdown (M-2, M-11, M-15 Hazara Motorway, N-35 Karakoram Highway, Babusar Pass), and night stay advice.
- **Bilingual & Roman Urdu Support**: Automatically detects Roman Urdu prompts (e.g., *"sialkot se hunza kitni door ha"*) and replies naturally in fluent, polite Roman Urdu.
- **Real-Time Streaming Chat (SSE) & Conversational Memory**: Word-by-word streaming responses (`/chat/stream`) with clean client-side markdown formatting (no raw `#` or `*` symbols).
- **Medical SOS Hub & Live Hospital Navigation**: Province & District cascading filters covering 24/7 DHQ hospitals across Pakistan, with instant "📍 Live Location" Google Maps navigation.
- **ML Layer**: Random Forest budget prediction with explainability and KMeans clustering for "similar destinations."
- **Live Market Pricing**: Region-aware hotel tiers, route-based transport pricing (Haversine distance between cities), seasonal multipliers, and multi-currency conversion.
- **User Accounts & Social Reviews**: Email and phone registration, JWT auth, cloud wishlist, saved trips, and verified traveler reviews.
- **Dual Interface**:
  - **FastAPI Web App**: Single-page UI with Browse, Plan, Map, AI Chat, Wishlist, and Medical SOS Hub.
  - **Streamlit App**: Lightweight data-driven exploration dashboard.
- **Automated Testing Suite**: 38 comprehensive tests covering tools, ML modules, auth, and API endpoints.

---

## 📁 Project Structure

```text
pakistan-travel-agent/
├── main.py                ← FastAPI application: REST endpoints (/chat, /plan-trip, /auth/*), CORS, static UI
├── database.py             ← SQLAlchemy database connection and session management (SQLite)
├── models.py                ← Database models (Destination, DestinationImage, User, UserWishlist, SavedTrip)
├── auth.py                   ← Password hashing, JWT issuing/decoding, FastAPI auth dependencies
├── destinations_data.py       ← Core destination records and initial dataset
├── city_coordinates.py         ← City-center lat/long lookup, used by seeding and route-distance pricing
├── recommendations.py           ← Budget-tiered hotel/restaurant/shopping recommendations
├── live_pricing.py                ← Formula-based live pricing engine (hotels, transport, food, activities, FX)
├── seed.py                         ← Database initialization & data seeding script
├── tools.py                         ← Core agent tools: search, details, cost estimation, itinerary builder
├── agent.py                          ← AI agent runner (Groq / Claude / rule-based simulation fallback)
├── run.py                             ← One-click FastAPI launcher (auto-opens browser)
├── app_streamlit.py                    ← Streamlit UI dashboard (talks to the FastAPI backend over HTTP)
├── check_status.py                      ← Debug script: inspect stored image URLs
├── review_models.py                      ← Pydantic schemas for the reviews feature
├── reviews.py                             ← Review data access (SQLAlchemy, uses models.Review)
├── review_routes.py                        ← FastAPI router: POST/DELETE require login, GET is public
├── review_ui.py                             ← Streamlit "Reviews" tab (login-gated writing, open browsing)
├── scripts/
│   └── fetch_real_images.py                   ← Pulls real destination photos from Wikipedia (see setup step 4)
├── test_all.py                           ← Full automated test suite (unit & integration tests)
├── requirements.txt                       ← Project dependencies
├── .env.example                            ← Environment variables template
├── ml/
│   ├── predict_budget.py                    ← ML budget inference + multi-currency conversion
│   ├── explain_budget.py                     explainability for the budget model
│   ├── similar_destinations.py                ← KMeans-based "similar destinations" lookup
│   ├── train_budget_model.py                   ← Trains budget_model.joblib
│   ├── train_clustering.py                       ← Trains clustering_model.joblib
│   ├── budget_model.joblib                         ← Trained regression pipeline (generated)
│   └── clustering_model.joblib                      ← Trained clustering bundle (generated)
├── static/
│   ├── index.html                                    ← Frontend single-page app (Browse, Plan, Map, Chat)
│   └── hero.jpg                                        ← Banner asset
└── data/                                                ← Curated per-district attraction JSON files, one file per city/district, grouped by province/territory folder
    ├── AzadKashmir/            (10 districts)  bagh, bhimber, hattian_bala, haveli, kotli, mirpur, muzaffarabad, neelum_valley, rawalakot, sudhanoti
    ├── Balochistan/            (33 districts)  awaran, barkhan, bolan, chagai, chaman, dera_bugti, duki, gwadar, harnai, jaffarabad, jhal_magsi, kalat, kech, kharan, khuzdar, killa_abdullah, kohlu, lasbela, loralai, mastung, musakhel, nasirabad, nushki, panjgur, pishin, qila_saifullah, quetta, sherani, sibi, sohbatpur, washuk, zhob, ziarat
    ├── GilgitBaltistan/        (10 districts)  astore, diamer, ghanche, ghizer, gilgit, hunza, kharmang, nagar, shigar, skardu
    ├── Islamabad/              (6 files)       islamabad (city overview) + zone_i, zone_ii, zone_iii, zone_iv, zone_v
    ├── KhyberPakhtunkhwa/      (42 districts)  abbottabad, allai, bajaur, bannu, battagram, buner, central_dir, charsadda, chitral, dera_ismail_khan, dir, hangu, haripur, karak, khyber, kohat, kolai_palas, kurram, lakki_marwat, lower_chitral, lower_dir, lower_kohistan, lower_south_waziristan, malakand, mansehra, mardan, mohmand, north_waziristan, nowshera, orakzai, paharpur, peshawar, shangla, swabi, swat, tank, torghar, upper_chitral, upper_dir, upper_kohistan, upper_south_waziristan, upper_swat
    ├── Punjab/                 (36 districts)  attock, bahawalnagar, bahawalpur, bhakkar, chakwal, chiniot, dera_ghazi_khan, faisalabad, gujranwala, gujrat, hafizabad, jhang, jhelum, kasur, khanewal, khushab, lahore, layyah, lodhran, mandi_bahauddin, mianwali, multan, muzaffargarh, nankana_sahib, narowal, okara, pakpattan, rahim_yar_khan, rajanpur, rawalpindi, sahiwal, sargodha, sheikhupura, sialkot, toba_tek_singh, vehari
    └── Sindh/                  (24 districts)  badin, dadu, ghotki, hyderabad, jacobabad, jamshoro, karachi, kashmore, khairpur, larkana, matiari, mirpurkhas, naushahro_feroze, nawabshah, qambar_shahdadkot, sanghar, shikarpur, sujawal, sukkur, tando_allahyar, tando_muhammad_khan, tharparkar, thatta, umerkot
```

> **Coverage note:** every province and territory in Pakistan — Punjab, Sindh, KPK, Balochistan, Gilgit-Baltistan, Azad Kashmir, and Islamabad Capital Territory — now has a JSON file per district, **161 district-level files in total**, seeded via `seed.py`'s `load_city_attractions()`. Every district listed above has a matching entry in `city_coordinates.py`, so `seed.py` won't silently skip any of them (it only skips — with a printed warning — a city JSON whose name isn't found there).

---

## 🖥️ Running the Application

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Configure environment variables
```bash
cp .env.example .env
```
Then edit `.env` and set, at minimum:

| Variable | Required? | Notes |
|---|---|---|
| `JWT_SECRET_KEY` | **Yes** | App now refuses to start without it (no hardcoded fallback). Generate one with: `python -c "import secrets; print(secrets.token_hex(32))"` |
| `GROQ_API_KEY` / `ANTHROPIC_API_KEY` | No | Optional. Without either, the agent runs in rule-based Simulation Mode automatically. |

### 3. Initialize & seed the database
```bash
python seed.py
```
This creates `travel.db`, inserts the curated base destinations from `destinations_data.py`, and imports every city/district JSON file under `data/` — 376+ destinations in total across 161+ cities & districts.

### 4. (Optional) Fetch real destination images
By default, newly seeded destinations get a placeholder image. To replace placeholders with real photos pulled automatically from Wikipedia:
```bash
python scripts/fetch_real_images.py
```
This only touches destinations that still have a placeholder image — it won't overwrite any images you've already curated manually (use `--all` to force a re-fetch of everything, or `--limit 20` to test on a small batch first). Requires internet access. See the script's docstring for the licensing caveat: Wikipedia images are generally reusable, but the exact license varies per image, so spot-check before using any commercially — the same "needs verification" convention used elsewhere in this project's data.

### 5. (Optional) Train the ML models
Only needed if `ml/*.joblib` files aren't already present, or after re-seeding with substantially different data:
```bash
python ml/train_budget_model.py
python ml/train_clustering.py
```

### 6. Run it

**Option 1 — FastAPI web app (recommended)**
```bash
python run.py
# or: uvicorn main:app --reload
```
Open: http://127.0.0.1:8000

**Option 2 — Streamlit dashboard**
```bash
streamlit run app_streamlit.py
```
Open: http://localhost:8501
> The Streamlit app talks to the FastAPI backend over HTTP for all account actions (login, register, delete account) — start `python run.py` first, or set `BACKEND_URL` in your environment if the API isn't running on the default `http://127.0.0.1:8000`.

**Option 3 — Terminal AI agent**
```bash
python agent.py
```

---

## 🧪 Running Tests

```bash
python test_all.py
```
Covers database integrity, tool functions, the mock-agent parser, the ML budget/clustering modules, all FastAPI endpoints, and the full registration → login → wishlist → saved-trips flow.

---

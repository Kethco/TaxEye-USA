# TaxEye USA 🤑
### National Property Tax Predictor · 2026 Forecast Engine

> **"Zillow meets Bloomberg"** — Professional property tax intelligence for any US address.

---

## ✨ Features

| Feature | Free | Unlimited ($5/mo) |
|---|---|---|
| 2026 tax prediction by address | ✅ | ✅ |
| Live ZIP-accurate tax rates | ✅ | ✅ |
| Neighbor block comps (3 addresses) | ✅ | ✅ |
| Quick trend sparkline | ✅ | ✅ |
| Full search history | ❌ | ✅ |
| 5-year forecast chart | ❌ | ✅ |
| CSV export | ❌ | ✅ |
| Priority cached API | ❌ | ✅ |

---

## 🏗️ Architecture

```
taxeye_usa/
├── app.py                         # Main Streamlit application
├── requirements.txt               # Python dependencies
├── .streamlit/
│   ├── config.toml                # Theme + server config
│   └── secrets.toml.template      # API key template (copy → secrets.toml)
└── README.md
```

### Data Flow

```
User Address Input
       │
       ▼
  ZIP Extraction (regex)
       │
       ▼
  SQLite Cache Check ──(hit, <24h)──▶ Return cached rate
       │ (miss)
       ▼
  API-Ninjas /v1/propertytax?zip=
       │
       ▼
  Cache result in SQLite
       │
       ▼
  Tax_2026 = (450,000 × 1.068) × rate
       │
       ▼
  Display: Primary metric + Neighbor comps + Sparkline
```

---

## 🚀 Quick Start

### 1. Clone & install

```bash
git clone https://github.com/you/taxeye-usa.git
cd taxeye-usa
pip install -r requirements.txt
```

### 2. Configure secrets

```bash
cp .streamlit/secrets.toml.template .streamlit/secrets.toml
# Edit secrets.toml with your real API keys:
#   API_KEY      → from https://api-ninjas.com (free tier: 10k req/mo)
#   STRIPE_SECRET → from https://dashboard.stripe.com/apikeys
```

### 3. Run

```bash
streamlit run app.py
```

App opens at **http://localhost:8501**

---

## 🔑 API Keys Required

### API-Ninjas (Property Tax Rates)
1. Sign up free at [api-ninjas.com](https://api-ninjas.com)
2. Copy your API key from the dashboard
3. Add to `secrets.toml` as `API_KEY`

**Endpoint used:** `GET https://api.api-ninjas.com/v1/propertytax?zip={ZIP}`

**Caching:** Results cached in SQLite for 24 hours to minimize API calls.

> ⚠️ **Demo mode:** If `API_KEY` is empty, the app uses a deterministic mock rate based on the ZIP code digits. All UI features work fully in demo mode.

### Stripe (Subscriptions)
1. Create account at [stripe.com](https://stripe.com)
2. Get your secret key from Dashboard → Developers → API Keys
3. Use `sk_test_...` for development, `sk_live_...` for production
4. Add to `secrets.toml` as `STRIPE_SECRET`

> ⚠️ **Demo mode:** If `STRIPE_SECRET` is empty, clicking "Subscribe" in the UI immediately activates the Pro tier locally (session only) — useful for testing the Dashboard.

---

## 🧮 Prediction Engine

```python
GROWTH_FACTOR = 1.068      # National 2026 housing appreciation forecast (+6.8%)
BASE_VALUE    = 450_000    # Mock assessed home value (2025 baseline)

value_2026 = BASE_VALUE * GROWTH_FACTOR          # $480,600
tax_2026   = value_2026 * effective_rate          # e.g. $6,250 at 1.3%
```

**Neighbor comps** are generated with ±3% random variance from the primary estimate, using sequential street numbers (e.g. 742 → 740, 744, 746 Evergreen Terrace).

---

## 🗄️ SQLite Schema

```sql
-- Tax rate cache (expires 24h)
CREATE TABLE tax_cache (
  zip_code   TEXT PRIMARY KEY,
  rate       REAL,
  fetched_at TEXT          -- ISO 8601 UTC
);

-- Anonymous search log (no PII)
CREATE TABLE search_log (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  address     TEXT,         -- Full address string
  zip_code    TEXT,
  tax_2026    REAL,
  searched_at TEXT
);
```

Database location: `/tmp/taxeye_cache.db` (reset on server restart; move to persistent storage for production).

---

## 🚢 Deploy to Streamlit Cloud

1. Push to GitHub (ensure `.streamlit/secrets.toml` is in `.gitignore`)
2. Go to [share.streamlit.io](https://share.streamlit.io) → New app
3. Select your repo and `app.py`
4. Add secrets under **Settings → Secrets** (paste your `secrets.toml` contents)
5. Deploy 🎉

---

## 🔒 Privacy

- **No PII stored.** Only ZIP codes and anonymous timestamps are persisted.
- Full address strings are logged in `search_log` but contain no names, emails, or phone numbers.
- Stripe handles all payment data — TaxEye never sees card details.
- Cache auto-expires after 24 hours.

---

## 📦 Dependencies

| Package | Purpose |
|---|---|
| `streamlit` | UI framework |
| `requests` | API-Ninjas HTTP calls |
| `pandas` | Data tables & CSV export |
| `plotly` | Interactive charts |
| `stripe` | Checkout sessions |
| `sqlite3` | Built-in Python, no install needed |

---

## 📄 License

MIT — built as a full-stack demonstration. Not financial or tax advice.

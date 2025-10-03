# AI-Driven Expense Tracker & Financial Advisor (Flask + SQLite)

Responsive personal finance dashboard with AI features:
- **NLP transaction categorization** (rules + TF-IDF + SGD classifier seed)
- **Monthly financial health score**
- **Simple expense forecasting** (linear trend on monthly totals)
- **GPT-powered advice** (optional via `OPENAI_API_KEY`)

## Tech Stack
- Frontend: HTML, CSS, JS (Bootstrap 5, Chart.js)
- Backend: Flask
- DB: SQLite (SQLAlchemy)
- AI: scikit-learn (categorization + forecasting), OpenAI (advice, optional)

## Project Structure
```
ai_expense_tracker/
├─ app/
│  ├─ __init__.py
│  ├─ extensions.py
│  ├─ models.py
│  ├─ forms.py
│  ├─ auth/
│  │  └─ routes.py
│  ├─ main/
│  │  └─ routes.py
│  ├─ api/
│  │  └─ routes.py
│  ├─ services/
│  │  ├─ ai_categorizer.py
│  │  ├─ forecaster.py
│  │  ├─ scoring.py
│  │  └─ advisor.py
│  ├─ templates/...
│  └─ static/...
├─ config.py
├─ requirements.txt
├─ .env.example
├─ run.py
└─ README.md
```

## Quickstart
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate

pip install -r requirements.txt

# Setup env
cp .env.example .env    # or set environment variables
python run.py           # starts Flask dev server at http://127.0.0.1:5000

# First steps in the app:
# 1) Register a user
# 2) Add transactions (income and expenses)
# 3) (Optional) Set monthly budgets
# Dashboard shows: trend chart, category breakdown, budgets, health score, AI advice
```

## Environment Variables
- `SECRET_KEY`: Flask secret
- `SQLALCHEMY_DATABASE_URI`: e.g., `sqlite:///instance/app.db`
- `OPENAI_API_KEY`: optional; enables GPT advice
- `APP_TITLE`: UI title

## Notes
- Categorization is hybrid: quick keyword rules, then ML fallback with a tiny seed dataset. Improve by training on your own data and re-saving the model.
- Forecasting is a simple linear-trend baseline. Replace with your preferred model (Prophet/ARIMA/GBMs) if needed.
- Health score blends savings rate, budget adherence, and volatility. Tune weights in `services/scoring.py`.
- UI is responsive and supports light/dark via `data-bs-theme="dark"` + `prefers-color-scheme`.

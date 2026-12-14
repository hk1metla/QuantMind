# QuantMind: Web Dashboard (frontend)

A self-contained dashboard for the QuantMind explainable-AI portfolio advisor.
It shows the **real output of the trained RL agent** (not mock data): every
number, chart and explanation comes from the locked result payload in `data.js`.

## Open it

Two ways, both reading the same payload:

- **With the backend** (full features): from `../quantmind_prototype`, run
  `uvicorn serve:app --port 8000` and open http://localhost:8000/.
- **Without a server**: double-click **`index.html`**, or run
  `python -m http.server 8080` in this folder. No build step and no
  `npm install`; everything is vendored or plain HTML/CSS/JS, so it works offline.

> Deep links: `index.html#recommendations`, `#explainability`, `#assistant`,
> `#performance`, `#build`.

## Views
- **Dashboard**: KPI cards (value, Sharpe, CAGR, drawdown), equity curve vs
  buy-and-hold and best asset, current allocation donut, allocation over time.
- **Recommendations**: current holdings with action badges and an expandable
  *"Why"* showing the top Shapley drivers per asset, plus the plain-English rationale.
- **Explainability**: global feature importance (mean |Shapley value|) and a
  plain explanation of the method.
- **AI Assistant**: questions answered from the real results. With the backend
  running, answers come from the audited LLM layer (`POST /api/chat`); opened as
  a plain file, it falls back to local rule-based answers.
- **Performance**: metrics table vs baselines, risk/return scatter, Sharpe and
  Sortino bars.
- **Build a portfolio**: enter an amount and an as-of date and get a suggested
  split from the locked policy (`POST /api/recommend`, needs the backend).

`index.html?build=B` is the comparison build used in the user study: the same
dashboard with every explanation surface removed.

## Design
- Dark fintech design system in `styles.css`: dual-accent brand, tabular
  numerals, a "Larger text" toggle, and colours checked for WCAG contrast
  (`run_contrast_check.py`).
- Charts via Chart.js, vendored locally in `vendor/` (~205 KB, works offline).
- System font stack, so there is no web-font dependency.

## Data
`data.js` is generated from the locked artifacts by:

```bash
cd ../quantmind_prototype
python export_frontend_data.py   # writes ../frontend/data.js
```

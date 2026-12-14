# QuantMind

**An explainable AI financial advisor.** A reinforcement-learning agent manages a
five-stock S&P 500 portfolio. Every decision it makes comes with a Shapley-value
explanation and a plain-English rationale that is checked automatically before a
user sees it. Everything is served through a web dashboard built for
non-technical investors.

![QuantMind dashboard](docs/dashboard.png)

## What is in it

| Part | What it does |
|---|---|
| **PPO portfolio agent** | Stable-Baselines3 PPO on a custom Gymnasium environment with transaction costs, a 40% per-asset cap and a reward with no look-ahead. Trained once on 2015 to 2021 and locked. |
| **Shapley attribution, from scratch** | A NumPy sampling estimator (no `shap` library) that explains each allocation in terms of its input features. Tested against the closed form and the efficiency axiom. |
| **FinBERT sentiment with a placebo control** | News headlines scored with FinBERT under a pre-close cut-off so no future news leaks in. A placebo run with shuffled dates tests whether the sentiment actually carries information. |
| **Audited LLM rationale** | A local LLM (Llama 3.2 1B through Ollama) may only rephrase the drivers it is given. An automatic audit rejects rationales that invent numbers or mention drivers that were not supplied, and falls back to a safe template sentence. |
| **Backend and dashboard** | FastAPI serves the portfolio, explanations, chat and a live *Build a portfolio* endpoint. The dashboard also runs with no server at all. |
| **User study** | Two builds of the same dashboard, with explanations shown (A) and hidden (B), compared on usability and trust. |

![Recommendations with Shapley drivers](docs/recommendations.png)

## Results

Out-of-sample test period: 2022-01-04 to 2024-12-30 (751 trading days). Every
number below is read from the locked files in `quantmind_prototype/results/`.

| Strategy | Total return | CAGR | Sharpe | Sortino | Max drawdown |
|---|---:|---:|---:|---:|---:|
| PPO, served model (seed 42) | 49.4% | 14.4% | 0.91 | 1.34 | -13.7% |
| PPO, mean of 5 seeds | 28.3% | 8.5% | 0.55 | 0.81 | -19.4% |
| PPO + sentiment, mean of 5 seeds | 53.7% | 15.3% | 0.90 | 1.33 | -15.8% |
| Buy and hold, equal weight (1/N) | 41.6% | 12.4% | 0.81 | 1.19 | -12.9% |
| Markowitz (fitted on training data) | 45.7% | 13.5% | 0.72 | 1.06 | -30.3% |
| 12-1 momentum | 28.1% | 8.7% | 0.75 | 0.85 | -15.6% |
| Random policy, mean of 100 | -13.4% | -4.7% | -0.29 | -0.43 | -20.3% |

What the evaluation shows, including the parts that did not work:

- **Returns.** The served model beats equal-weight buy-and-hold on Sharpe
  (0.91 vs 0.81), with a deflated Sharpe of 0.76 after accounting for 10 trials.
  Averaged over all five seeds, though, the price-only agent does not beat
  buy-and-hold (pooled Sharpe difference -0.26, 95% CI -0.54 to 0.03).
- **Sentiment.** Adding sentiment lifts the mean Sharpe to 0.90, but the placebo
  with shuffled dates reaches 0.87. The gain therefore cannot be credited to
  information in the news.
- **Explanation faithfulness.** Deleting features in the order the Shapley
  values rank them cuts the agent's weight on a holding faster than deleting
  them in random order (area between curves +0.046, 95% CI 0.035 to 0.058, over
  120 decisions). This matches
  a from-scratch LIME baseline run with the same budget, and the two agree on
  2.3 of the top 3 drivers on average.
- **Rationale audit.** Across 100 decisions, 83% of LLM rationales pass the audit
  (70% on the first try); the other 17% fall back to the template. The most
  common failure is naming a driver that was not supplied.
- **User study (10 + 10 participants).** Trust rose by 0.55 points with
  explanations and did not change without them (95% CI for the difference
  0.20 to 0.90, permutation p = 0.017). Usability (SUS) was 62.0 vs 51.3, a
  difference that is not significant. The sample is small, so treat these
  results as a direction rather than proof.
- **Correctness.** All 10 design-property tests pass: no look-ahead, valid
  weights, the position cap, exact costs, Shapley accuracy and efficiency,
  sentiment leakage, and the audit's behaviour.

## Repository layout

```
QuantMind/
├── frontend/                 dashboard (HTML/CSS/JS, Chart.js vendored, data.js payload)
├── docs/                     screenshots
└── quantmind_prototype/
    ├── src/                  environment, training, Shapley, sentiment, audit, rationale, live advice
    ├── tests/                22 tests, including the 10 design-property tests
    ├── data/                 cached prices and news sentiment
    ├── models/               trained PPO policy
    ├── results/              locked result files and figures
    ├── study/                user-study materials (no participant data)
    ├── serve.py              FastAPI backend
    └── run_*.py              one script per experiment
```

## Quick start

Python 3.11 or newer (tested on 3.12 and 3.13).

```bash
git clone https://github.com/hk1metla/QuantMind.git
cd QuantMind/quantmind_prototype
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m pytest                   # 22 tests, about 10 seconds
uvicorn serve:app --port 8000      # then open http://localhost:8000/
```

On a machine without a GPU you can save several GB by installing the CPU build
of PyTorch before the requirements:
`pip install torch==2.12.0 --index-url https://download.pytorch.org/whl/cpu`

**No server?** Open `frontend/index.html` directly, or run
`python -m http.server 8080` inside `frontend/`. Everything except the live
*Build a portfolio* screen works offline.

**LLM rationales** need [Ollama](https://ollama.com) with `ollama pull llama3.2:1b`.
Without it the chat uses the audited template sentence.

Every experiment script, the extended 30-asset universe and the user-study
tooling are documented in [`quantmind_prototype/README.md`](quantmind_prototype/README.md).

## Research record

The accompanying preprint is archived on Zenodo:
[**QuantMind: An Explainable AI Financial Advisor Combining Reinforcement Learning, Shapley Attribution, Sentiment Analysis, and Audited Natural-Language Rationales**](https://doi.org/10.5281/zenodo.25178429).

If you use this repository or discuss its results, please cite the archived
preprint and the exact repository revision used. Citation metadata is provided
in [`CITATION.cff`](CITATION.cff).

## Data and third-party code

- Prices come from Yahoo Finance through `yfinance`, and news headlines from the
  FNSPID dataset. Both are cached in `quantmind_prototype/data/` for
  reproducibility and remain subject to their providers' terms.
- Chart.js (MIT licence) is vendored in `frontend/vendor/`.

## Disclaimer

This is a research prototype backtested on historical data. It is not financial
advice, has no live market feed, and has not been peer reviewed.

## Author

**Shahzaib Naeem** · [github.com/hk1metla](https://github.com/hk1metla)

## Licence

Released under the MIT Licence. See [LICENSE](LICENSE).

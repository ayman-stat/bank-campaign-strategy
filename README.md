# Retail Bank Campaign Strategy

**Response propensity and contact policy** · Banking / Marketing

[![ci](https://github.com/ayman-stat/bank-campaign-strategy/actions/workflows/ci.yml/badge.svg)](https://github.com/ayman-stat/bank-campaign-strategy/actions/workflows/ci.yml) · [Research notebooks](ds/README.md) · [Model card](ds/model_card.md) · [Architecture](docs/architecture.md) · [Case study](https://mohamedaymanstat.vercel.app/case-studies/retail-bank-campaign-strategy) · [Portfolio](https://mohamedaymanstat.vercel.app) · [CV](https://mohamedaymanstat.vercel.app/resume.pdf)

**Business question:** Which clients should a bank call in a term-deposit campaign, and when should it stop calling?

| Data | Out-of-time result | Validation lesson |
| :--- | :--- | :--- |
| 41,188 contacts, May 2008 - Nov 2010 | Out-of-time AUC 0.751 (95% CI 0.726-0.776), logistic champion, tied with tuned LightGBM (0.754); previous-outcome rule 0.651 | Same untuned LightGBM: random 5-fold CV 0.80 vs 0.72 on Jun-Nov 2010 |

**Recommendation:** keep the five-call cap (gains in 10 of 12 cost scenarios in a walk-forward back-test), use the score only to order calls within a list (within-list AUC 0.57), and prove both with a randomised 80/20 holdout.

> **Evidence type: public data.** UCI Bank Marketing (41,188 phone contacts, May 2008 - Nov 2010). Propensity is not a treatment effect, and the contact-cap and policy results are retrospective back-tests, not experiments. No private client data is used, and no deployment is claimed.

[![Campaign overview — report preview](docs/img/01-campaign-overview.png)](docs/img/01-campaign-overview.png)

**Explore:** [Key findings](#key-findings) · [Research workflow](#research-workflow) · [Research evidence](#research-evidence) · [Dashboard gallery](#dashboard-gallery) · [Reproduce the report](#reproduce-the-report) · [Engineering checks](#engineering-checks)

## Decision context

Prioritise outbound contacts while controlling contact costs and respecting customer preferences. Before changing who is eligible for calls, validate on a future campaign, enforce opt-outs and contact limits, and run a randomised policy test. See the [architecture and reproducibility guide](docs/architecture.md) and the [model card](ds/model_card.md).

## Key findings

- Conversion rose from 5% in 2008 to 52% in 2010 while the 3-month Euribor fell from 4.6% to 0.8% (annual averages). Over the same years the bank made 2,058 contacts instead of 27,690, and far more of them were to clients contacted before, so the data cannot separate the economy from list selection.
- Students and retirees convert at 2-3x the campaign average; blue-collar clients at 0.6x. Much of that gap is timing: within a single period the lift shrinks, because those groups were called more in the high-conversion months ([notebook 01](ds/notebooks/01_eda.ipynb)).
- A retrospective five-call cap would exclude 15% of observed calls while retaining 96% of observed subscriptions; a prospective test is needed.
- Clients who said yes to a previous campaign convert at 65%.

## Semantic model and business intelligence

- Field parameter `Segment by` (8 dimensions) driving a lift chart and scorecard.
- What-if table `Attempt Cap` with an exact simulation of calls saved and subscriptions lost, plus a trade-off curve that ignores the slicer (visual interactions).
- DAX user-defined function `Lift`; measures documented in display folders.

## Research workflow

Three notebooks add what the report does not have: a propensity model validated out of time, and a contact policy priced in money. Full results, figures and the model card: [ds/README.md](ds/README.md).

- [01 · EDA](ds/notebooks/01_eda.ipynb): the rise in conversion came with a 20-fold smaller, warmer call list; segment lifts shrink within a period; call duration is excluded because it is known only after the call.
- [02 · Propensity model](ds/notebooks/02_propensity_model.ipynb): the same untuned LightGBM scores AUC 0.80 under random cross-validation and 0.72 on the later months (Jun-Nov 2010); the champion (logistic regression with macro inputs) scores 0.751 out of time, tied with a tuned LightGBM (0.754).
- [03 · Contact policy](ds/notebooks/03_contact_policy.ipynb): the cap at five calls is reproduced (15% fewer calls, 96% of subscriptions) and is the policy that holds up across cost assumptions; a randomised holdout design to prove it.

## Research evidence

| Validation comparison | Contact policy scenarios |
| :---: | :---: |
| [![Validation comparison](ds/figures/02-cv-vs-oot.png)](ds/figures/02-cv-vs-oot.png) | [![Contact policy scenarios](ds/figures/03-policy-value.png)](ds/figures/03-policy-value.png) |

## Dashboard gallery

| Page | Preview |
|---|---|
| 1. Campaign overview | <img src="docs/img/01-campaign-overview.png" width="420"> |
| 2. Segment lift | <img src="docs/img/02-segment-lift.png" width="420"> |
| 3. Contact strategy simulator | <img src="docs/img/03-contact-strategy-simulator.png" width="420"> |
| 4. Timing & macro | <img src="docs/img/04-timing-macro.png" width="420"> |
| 5. About & method | <img src="docs/img/05-about-method.png" width="420"> |

## Data

- [UCI Bank Marketing (bank-additional-full)](https://archive.ics.uci.edu/dataset/222/bank+marketing): 41,188 contacts, May 2008 - Nov 2010 (Moro, Rita & Cortez, 2014). Licence: CC BY 4.0.

The derived CSVs in `data/` are built by `etl/build_data.py` and keep the source licence above; they are not covered by the MIT licence in `LICENSE`, which applies to the code.

## Reproduce the report

1. Open `BankCampaignStrategy.pbip` in Power BI Desktop (October 2026 or later; PBIR and DAX user-defined functions).
2. Refresh. The model reads `data/*.csv` straight from this GitHub repo (parameter `DataSource` = GitHub), so no setup or gateway is needed.
3. To rebuild everything from source:

```bash
pip install pandas numpy
python etl/build_data.py      # source data -> data/*.csv
python build/model.py         # writes the TMDL semantic model (add --local to read data/ from this folder)
python build/report.py        # writes the PBIR report
```

The report and model are generated from code (`build/`, using a shared design toolkit), so every visual, measure and page is reviewable in a diff.

## Engineering checks

```bash
python -m pip install -r requirements-ci.txt
ruff check ds tests
pytest -q
```

These synthetic-data checks do not regenerate the datasets, execute all research notebooks, or validate the Power BI report in Desktop. For the full data-science workflow, follow [ds/README.md](ds/README.md).

## Limitations

- The file has no year column: the ETL rebuilds it from the date-ordered rows and asserts the documented range.
- Call duration is known only after a call ends, so it is reported as an outcome and never used for targeting.

## Related projects

- [experiment-stats](https://github.com/ayman-stat/experiment-stats): Python package for reading A/B tests and holdouts
- [churn-scoring-service](https://github.com/ayman-stat/churn-scoring-service): a churn model run as a monitored service
- [CVM Command Centre](https://github.com/ayman-stat/cvm-experiments): churn, e-mail experiment and promotion targeting
- [Telecom Churn & Subscriber Value](https://github.com/ayman-stat/telecom-churn-value): churn and retention-offer economics
- [Card Portfolio & Risk](https://github.com/ayman-stat/card-portfolio-risk): credit scorecard and fraud review
- [Retail Network Performance](https://github.com/ayman-stat/retail-network): store sales forecasting and promotions
- [Olist Marketplace Performance](https://github.com/ayman-stat/olist-marketplace): late-delivery risk and model drift

---

## Work with me

Mohamed Ayman, Senior Data Scientist: customer analytics, experimentation and applied statistics. Open to senior roles (remote, or relocating to KSA, UAE or Qatar), part-time contracts and scoped projects.

[Hire me](https://mohamedaymanstat.vercel.app/hire) · [Consulting services](https://mohamedaymanstat.vercel.app/services) · [Case study](https://mohamedaymanstat.vercel.app/case-studies/retail-bank-campaign-strategy) · [Portfolio](https://mohamedaymanstat.vercel.app) · [CV (PDF)](https://mohamedaymanstat.vercel.app/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/mohamed-ghareb/) · [GitHub](https://github.com/ayman-stat)

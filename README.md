# Cats vs Dogs: US Pet Ownership by State

*Consumer analytics · Geographic comparison*

Pet ownership across 49 US states (AVMA survey): more households own dogs, but are there more cats? Where does each pet win?

**[Open the interactive dashboard](https://mgonella-alt.github.io/cats-vs-dogs-us-states/)** · [Findings deck (PDF)](deck/cats-vs-dogs-us-states-findings.pdf) · [PowerPoint](deck/cats-vs-dogs-us-states-findings.pptx)

![Dashboard screenshot](images/dashboard.png)

## At a glance

| Pet households | Dogs | Cats | States where cats win |
|---|---|---|---|
| **65.8m** | **69.3m** | **73.1m** | **9 of 49** |

## Key findings

- More households own dogs, yet cats slightly outnumber dogs (73.1m vs 69.3m) because cat owners keep about 2 each vs 1.6 dogs.
- Cats win on household share in only 9 states: Connecticut, Maine, Massachusetts, New Hampshire, New York, Oregon, Pennsylvania, Vermont, Washington.
- Dogs lead most in the South (+11.3 pts); the Northeast is the only region where cats edge ahead (1.2 pts).
- Pet ownership ranges from 22% (District of Columbia) to 71% (Vermont) of households.
- District of Columbia is a clear outlier (low ownership in both), consistent with dense urban housing.

## Data & method

- Mapped each state to its US Census region (all matched).
- Gap = % dog-owning households − % cat-owning households, per state.
- Animals per household = total population ÷ owning households, aggregated by region.
- Region filter recomputes the KPIs and state charts.

**Source:** catsvdogs.xlsx (AVMA pet ownership data)

## Dashboard features

- KPI cards, 5 charts and a **census region filter** that recomputes everything
- Hover tooltips, a table view for every chart, light/dark mode
- Colour-blind-safe palette, no dual axes, values formatted for reading

## Repository contents

```
index.html                 interactive dashboard (self-contained, Chart.js)
data/                      raw data used
analysis/                  Python: cleaning, metrics and dashboard build
deck/                      findings deck (.pptx and .pdf)
images/dashboard.png       screenshot
```

## Reproduce

```bash
pip install -r analysis/requirements.txt
python analysis/build.py      # rebuilds index.html from data/
```

## Tools

Python (pandas, NumPy) · Chart.js · PowerPoint (native, editable charts) · GitHub Pages

---
Michael Gonella · Data Analytics Portfolio

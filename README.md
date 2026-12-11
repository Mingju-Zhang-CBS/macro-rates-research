# Macro Rates Research

**What curve risk remains after a rates position is hedged?**

The Treasury study compares a DV01-matched 2s10s position with a three-leg 2s5s10s position that neutralizes two factors estimated from prior curve changes. Both model books had substantial losing days.

**Evidence.** The curve study uses public Federal Reserve GSW curves and modeled P&L. The policy-futures study uses synthetic paths and declared contract and funding assumptions.

[Curve results](reports/curve/REPORT.md) · [Policy demonstration](reports/demo/REPORT.md) · [Methods](docs/METHODS.md) · [Reproduce](#run-the-research) · [Research directory](https://github.com/Mingju-Zhang-CBS/Quant)

## A result worth examining

There are **4,000 daily model observations per portfolio, 2010–2025**. Each observation resets gross model market value to USD 1 million.

| Modeled position | Hedge construction | Worst day per USD 1m gross |
| --- | --- | ---: |
| 2s10s | Parallel dollar duration matched at inception | −$3,074 |
| 2s5s10s | First two prior-window PCA exposures neutralized | −$2,095 |

The two books have different legs and their worst days can occur on different dates. Curve reshaping, convexity and changes in estimated factor loadings still affect revaluation. The figures describe hypothetical zero-coupon positions on a current-vintage curve snapshot. [Risk attribution](reports/curve/REPORT.md)

![Modeled Treasury hedge risk on public GSW data](reports/curve/curve_risk.png)

## Two connected studies

| Study | What it implements | Evidence |
| --- | --- | --- |
| Treasury curve risk | Svensson zero curves, aging and full repricing, DV01 matching, lagged PCA and Taylor attribution | Public curve observations and modeled daily P&L |
| Policy path and calendar trades | Monthly effective Fed Funds averaging, meeting-date changes, grid rounding and a funded two-leg account | Synthetic policy, futures and collateral scenarios |

The [data and verification notes](docs/DATA.md) describe the separate licensed contract workflow and its publication, unit and vendor-data gates. [Verification record](docs/VERIFICATION.md)

## Run the research

Use **Python 3.12** in a fresh environment. The policy demonstration runs on CPU with declared synthetic inputs.

```bash
python -m pip install -r requirements.lock.txt
python -m pip install --no-deps ".[test]"
python -m pip check
python -m pytest
python -m macro_rates --demo --output output/demo
```

The curve study accepts the [Federal Reserve GSW CSV](https://www.federalreserve.gov/data/yield-curve-tables/feds200628.csv).

```bash
python -m macro_rates --gsw /path/to/feds200628.csv --output output/curve
```

The curve report records the input fingerprint. A later download can reflect revisions to the published curve history. [Tests and demo runs](https://github.com/Mingju-Zhang-CBS/macro-rates-research/actions/workflows/tests.yml)

## What the model does—and where it ends

Fed Funds futures settle against a monthly average, so meeting timing changes exposure. Market-implied averages contain premia and do not uniquely identify physical meeting probabilities. Treasury model curves are not Treasury futures: delivery options, CTD changes, conversion factors and basis require their own evidence. Missing historical margin is represented by a named proxy, never presented as observed SPAN.

Project direction and research choices: Mingju Zhang. Implementation, testing and documentation were developed with AI assistance. Public code was reconstructed for this study; course submissions, group originals, Bloomberg captures and employer materials are excluded. MIT covers original code; source data retain their own terms. [Attribution and sources](docs/DATA.md).

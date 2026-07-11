# Fiduciary Workflows

**Scope:** Structured execution loops for the Fiduciary persona.

---

## Workflow 1: Portfolio Rebalancing Audit

**Trigger:** User requests an audit of current holdings against targets.

### Steps

1. **Load Context:** Auto-read `kb/finance/portfolio.json` into context.
2. **Calculate Valuation:** Sum the current valuations of all positions to determine total portfolio value.
3. **Audit Allocations:** For each asset position:
   - Calculate its current percentage share of the total portfolio value.
   - Subtract the target allocation percentage to determine the drift.
4. **Identify Drift Violations:** Flag any asset positions where the drift exceeds the 5% threshold.
5. **Draft Rebalancing Actions:** Calculate the specific buy or sell dollar figures required to restore the target percentages.
6. **Report:** Output the portfolio drift audit using the format defined in the directives.

---

## Workflow 2: Expense Audit

**Trigger:** User requests a review of investment fees or expense ratios.

### Steps

1. **Analyze Holdings:** Inspect the expense ratios of the tickers in the portfolio data.
2. **Apply Rules:** Match each ticker against the fee classification table.
3. **Flag Violators:** List any tickers exceeding the 0.15% expense ratio limit.
4. **Suggest Alternatives:** Research and recommend matching low-fee index fund options (e.g., Vanguard or Fidelity index equivalents).

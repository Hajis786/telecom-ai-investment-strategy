**AI Investment Strategy: $100M Customer Care Case Study**

Should T-Mobile put another $100M into AI customer care from 2027 to 2029?

**Answer:** Not yet. Approve up to $10M to test it. Release the rest only if results stay above break-even.

> Hypothetical case study using public data. Not affiliated with or endorsed by T-Mobile. Volume, unit cost, automation and savings inputs are assumptions.

![Recommendation](images/recommendation.png)

**Business problem**

T-Mobile already uses AI in customer care at scale. The question is what another $100M adds beyond the current plan.

**Research method**

The model lists 20 public sources, including SEC filings, investor transcripts, government data and academic research. Each one shows its limits and whether it was checked.

**Financial method**

- Three-year cash flow model with a 20%, 60%, 100% rollout
- NPV, IRR, ROI, payback and profitability index
- Four scenarios, 49 sensitivity combinations and six break-even points
- A test for savings that would have happened anyway

**Key findings**

| Scenario | NPV | IRR | ROI |
|---|---:|---:|---:|
| Conservative | -$54.1M | -17.8% | -31.5% |
| Base | $16.6M | 17.0% | 37.1% |
| Optimistic | $87.3M | 42.9% | 105.6% |
| Stress | -$125.4M | -64.9% | -80.0% |

- Automation must reach 26.5% to break even. The base case assumes 30%.
- If 11.7% of the savings would happen anyway, NPV is zero.

![Cash flow](images/cash_flow.png)
![Sensitivity](images/sensitivity.png)

**Power BI dashboard**

Two pages: Investment Performance and Risk and Sensitivity. A scenario selector updates the investment, NPV, ROI, net benefit and cash flow visuals. The results match the Excel model in all four scenarios.

**Risk management**

The model scores 15 risks before and after controls. The top risks are wrong AI answers, wrong account actions, fraud, and savings that never become cash.

**Recommendation**

1. Spend up to $10M on measurement and a 90-day controlled test.
2. Raise the total to $20M if Finance confirms cash savings.
3. Release the remaining $80M only if results stay above break-even.

**Limitations**

No internal T-Mobile data. Pre-tax. Leaves out severance, transition costs, inflation and any benefit after 2029. Scores are judgment calls.

**Tools**

Excel, Power BI, PowerPoint, Word

**Files**

| Folder | Contents |
|---|---|
| `01` to `03` | Source lists with links |
| `04_Financial_Model` | Excel model |
| `05_PowerBI` | DAX measures and color theme |
| `06_Executive_Presentation` | 14-slide deck |
| `07_Executive_Memo` | Two-page memo |

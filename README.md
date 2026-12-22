# OpenAFM

An open-source financial management toolkit for investment appraisal, financial analysis and ACCA students.

## v0.1 — Investment Appraisal

The first release is a browser-based investment appraisal calculator.

### Features
- Net present value (NPV), using the selected discount rate
- Internal rate of return (IRR), estimated numerically
- Simple payback period, including fractional-year interpolation
- Profitability index (positive discounted inflows / initial investment)
- Editable annual net cash flows after tax
- Terminal proceeds and working capital recovery in the final year
- Discount factors and present values by year
- Currency display (INR, GBP, USD, EUR)
- Responsive layout; calculations run locally in the browser

### Run locally
No build tools or dependencies are required.

1. Clone or download this repository.
2. Open `index.html` in a modern browser.
3. Enter the initial investment, discount rate and annual net cash flows.
4. Review the appraisal results and cash-flow schedule.

### Calculation conventions
- Initial investment is entered as a positive number and treated as a time-zero outflow.
- Annual cash flows are entered as net cash flows after tax at each year-end.
- Scrap/terminal proceeds and working capital recovery are added to the final year's cash flow.
- NPV includes the time-zero investment: `NPV = -Initial investment + Σ(CFₜ / (1 + r)ᵗ)`.
- IRR is the rate that makes NPV equal to zero. The current implementation searches for a single bracketed root; unusual cash-flow patterns can have multiple IRRs or no usable root.
- Payback is undiscounted simple payback, not discounted payback.
- Profitability index is calculated as the present value of positive future cash flows divided by the initial investment. It is a simplified convention; for non-conventional cash flows, interpret it with care.

### Limitations
This is an educational first version. It does not yet build operating cash flows from revenue, tax, capital allowances, inflation, foreign exchange, or working-capital schedules. It also does not model mid-year cash flows, replacement chains, or modified IRR.

## Roadmap
- [x] Investment appraisal calculator v0.1
- [ ] Discounted payback and MIRR
- [ ] Tax, capital allowance and working-capital schedule builder
- [ ] Sensitivity and scenario analysis
- [ ] WACC and CAPM tools
- [ ] AFM-style worked examples and explanations

## Contributing
Issues and pull requests are welcome. Please include a clear description and, where relevant, example inputs and expected outputs.

## Disclaimer
OpenAFM is an educational tool, not financial, investment, tax or accounting advice. Verify all inputs, assumptions and calculations before using outputs in real decisions.

## License
MIT — see [LICENSE](LICENSE).

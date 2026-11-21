# Reading a 10-K closely enough to rebuild it

**Personal project** · Sept 2026 · PG&E Corporation (NYSE: PCG), fiscal year 2025

**[Open the eight-page dashboard](assets/PGE_10K_Dashboard.html)** (one file, works offline, no install)

| | |
|---|---|
| **Result** | A 25-sheet data model and an eight-page dashboard over FY2025, with a ten-year revenue history and every figure carrying its source |
| **My role** | Chose the questions, read the filing, defined every measure and where it comes from, designed the pages, directed the AI-written code, checked each number back to the filing |
| **Tools** | Excel (25 sheets with native charts), Power BI project (TMDL semantic model and report layout), HTML and JavaScript |

## The problem

I wanted to know whether I could take a filing apart and put it back together without losing anything. Not summarise it. Rebuild it: every line of the income statement, the cash flow, the balance sheet, the capital plan, the wildfire exposure, and then show what the numbers mean for the company.

The catch is that a 10-K is not a story. It is a set of tables plus notes that quietly change what the tables mean. Read the top of the page and you get one answer. Read the note under it and you get another.

## What I noticed

Three things decide whether a pack like this is worth anything.

1. **A number without a page reference is a rumour.** If I cannot point at the page or the filing tag, it does not go in.
2. **A gap is information.** Where a concept was not tagged in a given year, leaving the cell empty tells the reader something true. Filling it with an estimate destroys that.
3. **The interesting part is usually the note.** The headline says net income rose. The note says interest expense is now bigger than net income. Only one of those explains the next five years.

## What I built

```mermaid
flowchart LR
    A[FY2025 Form 10-K<br/>filed 12 Feb 2026] --> C[Data model<br/>25 sheets]
    B[SEC XBRL<br/>company facts] --> C
    C --> D[HTML dashboard<br/>8 pages, offline]
    C --> E[Excel workbook<br/>native charts]
    C --> F[Power BI project<br/>TMDL model + report]
```

1. **One sheet per subject, not one big table.** Income statement, annual P&L, revenue history, margins, EPS, cash flow, balance sheet, rate base, capital plan, load growth, regulation, rate mechanics, competition, wildfire, risk register, scenarios, sensitivity, market, quality of earnings, timeline, governance, price history, sources. Twenty-four data sheets plus a read-me.
2. **A source and a reliability tag on every figure.** Each number is marked as coming from the filing, from the SEC XBRL feed, or from a model I ran. Nothing is left ambiguous.
3. **Three front ends over one model.** The HTML dashboard is the reference for how it should look. The Excel workbook is the data model. The Power BI project imports it and rebuilds the same eight pages, so the pack is not tied to one tool.
4. **A method page that states its own limits.** The scenario prices and the sensitivity grid are arithmetic, not forecasts, and the page says so. Market ratios are computed from the 20 November 2026 close, not reported by the company.

## What the numbers said

| Measure | FY2025 | Change |
|---|---|---|
| Operating revenue | $24.94B | +2.1% |
| Net income | $2.70B | +7.6%, fourth straight profitable year |
| Diluted EPS | $1.18 | +2.6% |
| Operating cash flow | $8.72B | +8.5% |
| Capital spending (cash) | $11.79B | +13.7% |
| Long-term debt | $57.39B | +7.1% |

Two findings did the real work.

**The profit is regulated, not earned in a market.** Net income is an authorised return applied to an approved rate base. The 2027 general rate case asks the CPUC to lift rate base from $54.0B in 2026 to $85.4B in 2030. If that is granted, earnings grow without a single new customer. If it is cut, nothing else in the plan holds.

**Growth is bought with debt.** Capital spending of $13.4B on an accrual basis against $8.7B of operating cash flow. The gap is borrowed. Interest expense of $3.03B is now larger than the entire net income figure, and interest cover sits at 1.57x.

The ten-year revenue series runs from $17.67B in 2016 to $24.94B in 2025, with the 2019 bankruptcy visible in the flat years before it. Where the electric and gas split was not tagged before 2023, those cells are empty rather than split by assumption.

## Result

- A pack where every figure can be traced to a page of the filing or a tag in the SEC feed, and the untraceable ones are labelled as models.
- The same model rendered three ways, so it survives whichever tool the reader has.
- The ten-year history has holes where the data has holes. No gap was filled by guessing.

## What I'd do next

- Add a second company in the same model, so the comparison is structural rather than a separate pack.
- Move the source tags from a text note into a column, so a reader can filter the dashboard to filing-only figures.
- Rebuild the sensitivity grid as a proper scenario table with named assumptions, instead of a price multiple grid.

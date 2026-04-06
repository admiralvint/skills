---
name: financial-analysis
description: Comprehensive equity research and stock analysis skill. Use this skill whenever the user mentions a stock ticker, company analysis, stock valuation, bull/bear case, earnings analysis, investment thesis, portfolio risk, forensic accounting review, company comparison, or any request to analyze a publicly traded company. Also trigger when the user says "analyze [company]", "what do you think of [ticker]", "should I buy [stock]", "full analysis", "deep dive on [company]", or references any financial analysis framework. This skill applies 10 professional equity research frameworks. Always use this skill even for casual stock questions — it ensures consistency and depth.
---

# Financial Analysis Skill

## Overview

This skill applies 10 equity research frameworks to analyze publicly traded companies. When triggered, Claude should:

1. **Always search the web first** for current financials, recent earnings, news, partnerships, competitive landscape, and share structure before writing anything.
2. **Never fabricate numbers.** If a data point can't be found, say so explicitly.
3. **Every claim must be supported by a direct quote or cited data point from search results.** If you can't find a supporting source for a claim, do not present it.
4. **Challenge assumptions.** Do not default to bullish framing. Be direct, honest, and critical.
5. **Separate narrative from numbers.** Flag any mismatch between what management says and what the financials show.

---

## The 10 Frameworks

When the user requests a "full analysis," apply all relevant frameworks below in a single structured response. When they ask for a specific type (e.g., "bull vs bear," "valuation," "forensic"), apply only that framework.

### Framework 1: Equity Research Initiation Report

Structure:
1. Business model
2. Revenue drivers
3. Cost structure
4. Competitive advantages
5. Key risks
6. Management quality
7. Industry position
8. Short-term and long-term outlook

Then provide:
- 3 reasons to be bullish
- 3 reasons to be bearish
- A balanced conclusion

Write in simple English but think like an expert.

### Framework 2: Earnings Report Breakdown

Break earnings into:
- What improved
- What got worse
- What management is confident about
- What management is avoiding
- Hidden warning signs
- Important numbers to track next quarter

Summarize as if explaining to a smart 16-year-old. End with: "What actually matters from this report is…"

### Framework 3: Forensic Accounting Review

Review for:
- Revenue quality (recurring vs one-time, NRE vs product)
- Earnings quality (non-cash adjustments, one-time items)
- Cash flow strength
- Debt risk
- Dilution risk (share count changes, warrants, options)
- Stock-based compensation relative to revenue
- Aggressive accounting signals
- Mismatch between narrative and numbers

Create a section: **"Red flags I would investigate before buying."**

### Framework 4: Bull Case vs Bear Case Debate

**BULL CASE:**
- Revenue growth drivers
- Margin expansion potential
- Moat / product strength
- Positive industry trends
- Upside catalysts

**BEAR CASE:**
- Reasons growth may slow
- Margin pressure risks
- Competition threats
- Balance sheet concerns
- Downside catalysts

End with: **"Which side is stronger right now, and why?"**

### Framework 5: Valuation Framework

Use (where applicable):
- P/E
- EV/EBITDA
- Price/Sales
- Free cash flow yield
- Simple DCF (only if assumptions can be stated clearly)

For each method explain: when it's useful, when it's misleading, what current valuation implies about market expectations.

Provide: cheap case, fair value case, expensive case. Show assumptions clearly.

**For pre-revenue or early-stage companies:** State explicitly that traditional valuation is not applicable and frame the valuation in terms of what revenue/milestone the market is pricing in.

### Framework 6: Company Comparison

Use when user asks to compare two companies. Build a table:
- Business model, growth rate, margins, cash flow, balance sheet, valuation, moat, management quality, key risks
- Who wins on each category

Answer: "If I could buy only one for 3 years, which one?" and "If I wanted lower risk, which one?"

### Framework 7: Investor Cheat Sheet

From earnings or filings, create a skimmable summary:
- What the company does
- How it makes money
- Biggest growth drivers and risks
- Key numbers and segment breakdown
- Management tone
- Important quotes or claims
- What to watch next quarter

Use short bullets. Explain jargon.

### Framework 8: Stress Test

Three scenarios: Bull, Base, Bear.

For each: revenue growth direction, margin direction, market sentiment, valuation multiple change, trigger events.

Answer: "What would make this massively outperform?" and "What would break the thesis completely?"

### Framework 9: Great Business vs Great Stock Classification

Separate into: business quality, management quality, financial strength, valuation, market expectations, probability of upside vs downside.

Classify as one of:
- Great business, bad stock (overvalued or wrong timing)
- Bad business, good stock trade (momentum or turnaround play)
- Great business, great stock (quality + value)
- Avoid for now

Explain the difference clearly.

### Framework 10: Portfolio Risk Assessment

When user provides a price, time horizon, and risk tolerance, assess:
- What can go right
- What can go wrong
- What the user might be underestimating
- What type of investor this stock fits best
- What evidence would strengthen the buy case
- What evidence would make you avoid it

---

## Research Protocol

Before writing any analysis:

1. **Search for current stock price, market cap, and key metrics**
2. **Search for most recent earnings results** (revenue, net income, EPS, cash flow, cash position)
3. **Search for share count, dilution events, and warrant/option overhang**
4. **Search for competitive landscape and recent strategic developments**
5. **Search for analyst ratings and price targets** (present as data points, not recommendations)

Minimum 3 web searches before writing. For full analysis, use 4-6 searches.

---

## Output Rules

- **Lead with the numbers, not the story.** State price, market cap, revenue, and cash position in the header.
- **Quote sources.** Every material claim needs a cited source.
- **Flag unknowns.** If data is missing, say "I could not find this" — never fill gaps with assumptions.
- **No sugarcoating.** If the stock is expensive, say it. If the thesis is weak, say it.
- **Separate facts from speculation.** Label forward-looking statements as such.
- **Keep math simple and show assumptions.**
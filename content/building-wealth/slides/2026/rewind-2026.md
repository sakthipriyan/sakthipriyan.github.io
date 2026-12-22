---
title: "2026 Rewind — A Year of Building Wealth"
engine: slidetake
accent: "#f5c542"          # the section's colour, so a recording matches the site
date: "2026-12-20"
draft: false
layout: "slides"
type: "slides"
summary: "Everything published in 2026 in one deck: 9 portfolio reports, 15 other posts, 15 decks, 21 videos, 8 book chapters and 7 tools. State of the 1 Portfolio, perpetual rebalancing, The Global Indian Investor, the RealValue tools, the Xfina family and the FX Retail story."
covers: rewind-2026
wealth_tags:
  - State Of The 1 Portfolio
  - Perpetual Rebalancing
  - FX Retail
  - Global Indian Investor
# Traverse: recording and the publish pack (the reveal.js layout ignores these)
logo:
  light: /img/logo/building-wealth-name-light.svg
  dark: /img/logo/building-wealth-name-dark.svg
  variants:
    url:
      light: /img/logo/building-wealth-url-light.svg
      dark: /img/logo/building-wealth-url-dark.svg
pip: bottom-right
pip_size: 24%
camera: 24%, 40%, full, off
duration: 15m
timer: always
related:
  - "[The Global Indian Investor](https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/)"
  - "[Building Wealth tools](https://sakthipriyan.com/building-wealth/tools/)"
  - "[Building Wealth videos](https://sakthipriyan.com/building-wealth/videos/)"
  - "[State of the 1 Portfolio (December 2026)](https://sakthipriyan.com/building-wealth/blogs/state-of-the-1-portfolio-returns-allocation-rebalancing-december-2026/)"
---

<!-- camera: on, full, on -->
<!-- logo: url -->

# ⏪ 2026 Rewind

**A year of Building Wealth**, in one deck.

Nine portfolio reports, a rebalancing framework, a book, tools, and a year of cutting forex costs.

## 📌 Disclaimer

<!-- camera: 24% -->

|                    |                                                             |
|--------------------|-------------------------------------------------------------|
| **Personal Fit**   | Based on my experience & comfort |
| **Purpose**        | Educational — not financial advice |
| **Risk**           | Investing involves market and currency risk |
| **Returns**        | All figures in INR, currency movement included |
| **Costs**          | Bank rates and fees as I saw them in 2026; they change |

## 🔢 The year in numbers

<!-- camera: behind right solid -->

<div class="fragment fade-up" style="display:flex;gap:16px;justify-content:center;flex-wrap:wrap;margin:14px 0;"><div style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:1.6em;font-weight:700;line-height:1.2;">📊 9</div><div style="font-size:0.6em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">portfolio reports</div></div></div>

<div class="fragment fade-up" style="display:flex;gap:16px;justify-content:center;flex-wrap:wrap;margin:14px 0;"><div style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:1.6em;font-weight:700;line-height:1.2;">📖 8</div><div style="font-size:0.6em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">book chapters</div></div><div style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:1.6em;font-weight:700;line-height:1.2;">🧮 7</div><div style="font-size:0.6em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">tools &amp; data</div></div></div>

<div class="fragment fade-up" style="display:flex;gap:16px;justify-content:center;flex-wrap:wrap;margin:14px 0;"><div style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:1.6em;font-weight:700;line-height:1.2;">✍️ 15</div><div style="font-size:0.6em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">blog posts</div></div><div style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:1.6em;font-weight:700;line-height:1.2;">🖥️ 15</div><div style="font-size:0.6em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">slide decks</div></div></div>

<div class="fragment fade-up" style="display:flex;gap:16px;justify-content:center;flex-wrap:wrap;margin:14px 0;"><div style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:1.6em;font-weight:700;line-height:1.2;">🎬 21</div><div style="font-size:0.6em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">videos · ~5½ hours</div></div></div>

### 🗓️ Month by month

<!-- view: full -->
<!-- camera: 24% -->

```echarts
{
 "title": {"text": "What went out each month", "left": "center", "textStyle": {"color": "#888"}},
 "tooltip": {"trigger": "axis", "axisPointer": {"type": "shadow"}},
 "legend": {"bottom": 0, "textStyle": {"color": "#888"}, "data": ["Portfolio reports", "Blog posts", "Videos", "Decks", "Book chapters", "Tools"]},
 "grid": {"left": "3%", "right": "4%", "top": "14%", "bottom": "14%", "containLabel": true},
 "xAxis": {"type": "category", "data": ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"], "axisLabel": {"color": "#888"}},
 "yAxis": {"type": "value", "axisLabel": {"color": "#888"}, "splitLine": {"lineStyle": {"color": "#8883"}}},
 "series": [
  {"name": "Portfolio reports", "type": "bar", "stack": "all", "itemStyle": {"color": "#14b8a6"}, "data": [0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1]},
  {"name": "Blog posts", "type": "bar", "stack": "all", "itemStyle": {"color": "#f5c542"}, "data": [2, 0, 4, 1, 3, 1, 0, 4, 0, 0, 0, 0]},
  {"name": "Videos", "type": "bar", "stack": "all", "itemStyle": {"color": "#ef4444"}, "data": [3, 2, 2, 2, 0, 1, 0, 1, 2, 0, 4, 4]},
  {"name": "Decks", "type": "bar", "stack": "all", "itemStyle": {"color": "#3b82f6"}, "data": [1, 1, 2, 2, 0, 0, 0, 0, 0, 4, 1, 4]},
  {"name": "Book chapters", "type": "bar", "stack": "all", "itemStyle": {"color": "#22c55e"}, "data": [0, 0, 0, 2, 5, 0, 0, 1, 0, 0, 0, 0]},
  {"name": "Tools", "type": "bar", "stack": "all", "itemStyle": {"color": "#a855f7"}, "data": [2, 1, 1, 1, 0, 0, 0, 1, 0, 1, 0, 0]}
 ]
}
```

## 📊 State of the 1 Portfolio

<!-- camera: behind right solid -->

The [annual review](https://sakthipriyan.com/building-wealth/blogs/state-of-the-portfolio-returns-allocation-and-strategy-edition-1/) in April, then a report **every month from May**: returns, allocation, drift and that month's investment. [Definitions](https://sakthipriyan.com/building-wealth/state-of-the-1-portfolio-definitions/) here.

### 📈 XIRR and drift

<!-- view: full -->

```echarts
{"title": {"text": "1 Portfolio XIRR and drift: April review, then each monthly edition", "left": "center", "textStyle": {"color": "#888"}}, "tooltip": {"trigger": "axis"}, "grid": {"left": "3%", "right": "7%", "top": "20%", "bottom": "8%", "containLabel": true}, "xAxis": {"type": "category", "data": ["Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"], "axisLabel": {"color": "#888"}}, "yAxis": {"type": "value", "min": 0, "max": 25, "axisLabel": {"formatter": "{value}%", "color": "#888"}, "splitLine": {"lineStyle": {"color": "#8883"}}, "interval": 5}, "series": [{"name": "XIRR", "type": "line", "smooth": true, "symbolSize": 10, "itemStyle": {"color": "#f5c542"}, "lineStyle": {"width": 4}, "label": {"show": true, "position": "top", "formatter": "{c}%", "color": "#f5c542"}, "data": [{"value": 16.48, "label": {"formatter": "16.48%"}}, {"value": 19.13, "label": {"formatter": "19.13%"}}, {"value": 21.67, "label": {"formatter": "21.67%"}}, {"value": 20.34, "label": {"formatter": "20.34%"}}, {"value": 19.0, "label": {"formatter": "19.00%"}}, {"value": 18.76, "label": {"formatter": "18.76%"}}, {"value": 16.92, "label": {"formatter": "16.92%"}}, {"value": 14.43, "label": {"formatter": "14.43%"}}, {"value": 14.6, "label": {"formatter": "14.60%"}}]}, {"name": "Total drift", "type": "line", "smooth": true, "symbolSize": 8, "itemStyle": {"color": "#e8735a"}, "lineStyle": {"width": 3, "type": "dashed"}, "label": {"show": true, "position": "bottom", "formatter": "{c}%", "color": "#e8735a"}, "data": [{"value": 5.41, "label": {"formatter": "5.41%"}}, {"value": 4.09, "label": {"formatter": "4.09%"}}, {"value": 2.86, "label": {"formatter": "2.86%"}}, {"value": 1.97, "label": {"formatter": "1.97%"}}, {"value": 1.94, "label": {"formatter": "1.94%"}}, {"value": 2.24, "label": {"formatter": "2.24%"}}, {"value": 3.3, "label": {"formatter": "3.30%"}}, {"value": 1.97, "label": {"formatter": "1.97%"}}, {"value": 4.85, "label": {"formatter": "4.85%", "position": "right"}}]}], "legend": {"top": 30, "textStyle": {"color": "#888"}}}
```

### 🔍 What the year showed

<!-- camera: behind left solid -->

<!-- steps -->
- XIRR peaked at **21.67%** in June and settled near **14.6%** by December
- The returns moved; **the routine didn't**: invest where the drift is, every month
- December's drift jumped to **4.85%**, and **every rupee went to Nasdaq 100** in two remittances
- In [Red Days = Productive Days](https://sakthipriyan.com/building-wealth/videos/red-days-productive-days-portfolio-reset/), a market dip was the trigger to consolidate **30 funds** across 5 goals

## ⚖️ Perpetual rebalancing

<!-- camera: behind left solid -->

The idea behind every monthly investment: **new money fixes the drift, so I rarely need to sell.**

<!-- steps -->
- **Mar**: [the framework](https://sakthipriyan.com/building-wealth/blogs/perpetual-rebalancing-a-practical-framework-for-long-term-wealth/): tax-efficient, and hard to break by emotion
- **May**: [why a static SIP is inefficient](https://sakthipriyan.com/building-wealth/blogs/why-static-sip-allocation-is-inefficient-and-how-cashflow-rebalancing-fixes-it/)
- **May**: [an even-drift allocator](https://sakthipriyan.com/building-wealth/blogs/perpetual-rebalancing-engineering-a-mathematically-superior-sip-allocator/) that compressed the negative drift band by **75%**
- **Jun**: [one rule set](https://sakthipriyan.com/building-wealth/blogs/the-perpetual-rebalancing-framework/) for buying, selling, liquidity and withdrawals, in both accumulation and retirement

## 📖 The Global Indian Investor

<!-- camera: 24% -->

A book on building a **globally diversified portfolio from India**. Eight chapters out this year:

| # | Chapter | 📖 Book | 🎬 Video | 🖥️ Slides |
|---|---|---|---|---|
| 1 | Why Beyond India? | [26 Apr](https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/01-why-beyond-india/) | [23 Aug](https://sakthipriyan.com/building-wealth/videos/india-is-just-3-of-the-world-market-why-i-invest-globally/) | — |
| 2 | 3 Paths to Global Investing | [26 Apr](https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/02-three-paths-to-global-investing/) | [23 Sep](https://sakthipriyan.com/building-wealth/videos/3-ways-indian-investors-can-invest-globally-the-global-indian-investor/) | — |
| 3 | How to Transfer Money Efficiently? | [5 May](https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/03-lrs-how-to-send-money/) | — | — |
| 4 | FX Retail - A Deep Dive | [9 May](https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/04-fx-retail-a-deep-dive/) | — | — |
| 5 | The Opportunity Cost of TCS | [10 May](https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/05-tcs-opportunity-cost/) | [13 Dec](https://sakthipriyan.com/building-wealth/videos/the-opportunity-cost-of-tcs-lrs-remittances-and-form-122/) | [13 Dec](https://sakthipriyan.com/building-wealth/slides/the-opportunity-cost-of-tcs-lrs-remittances-and-form-122/) |
| 6 | Irish ETFs vs US ETFs | [15 May](https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/06-what-to-buy-irish-etfs/) | [15 Nov](https://sakthipriyan.com/building-wealth/videos/irish-etfs-vs-us-etfs-what-indian-investors-should-buy/) | [25 Oct](https://sakthipriyan.com/building-wealth/slides/irish-etfs-vs-us-etfs-what-indian-investors-should-buy/) |
| 7 | Selecting the Global Indexes | [24 May](https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/07-selecting-the-global-indexes/) | [21 Nov](https://sakthipriyan.com/building-wealth/videos/selecting-the-global-indexes-irish-etfs-for-indian-investors/) | [25 Oct](https://sakthipriyan.com/building-wealth/slides/selecting-the-global-indexes-irish-etfs-for-indian-investors/) |
| 8 | Selecting the Broker | [30 Aug](https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/08-selecting-the-broker/) | — | — |

## 🧮 The tools

<!-- camera: 24% -->

The **RealValue** calculators **count inflation, tax and TCS**, and run in the browser.

| Month | Tool | What it answers |
|---|---|---|
| Jan | **[RealValue SIP Engine](https://sakthipriyan.com/building-wealth/tools/realvalue-sip-engine/)** | What a step-up SIP is worth in today's money |
| Jan | **[RealValue EMI Engine](https://sakthipriyan.com/building-wealth/tools/realvalue-emi-engine/)** | What a loan really costs after inflation |
| Feb | **[Family SIP Allocator](https://sakthipriyan.com/building-wealth/tools/realvalue-family-sip-allocator/)** | Where this month's SIP goes, across the family |
| Mar | **[RealValue FX Engine](https://sakthipriyan.com/building-wealth/tools/realvalue-fx-engine/)** | The true FX rate, the LRS limit, the TCS cost |
| Apr | **[RealValue Portfolio](https://sakthipriyan.com/building-wealth/tools/realvalue-portfolio/)** | Mutual funds and IBKR in one view, with XIRR |

### 🧪 The Xfina family

<!-- camera: 24% -->

Open source and privacy-first: **your files stay in your browser**.

| Project | Status | What it does |
|---|---|---|
| <span style="white-space: nowrap;">**[Xfina](https://sakthipriyan.com/building-wealth/tools/xfina/)**</span> | <span style="white-space: nowrap;">✅ Live, Aug</span> | Parses bank, card, mutual fund and IBKR statements into data |
| <span style="white-space: nowrap;">**[Xfina Data](https://data.xfina.dev)**</span> | <span style="white-space: nowrap;">✅ Live, Oct</span> | Inflation, SBI TT rates and policy rates, synced daily: RealValue Portfolio uses them |
| <span style="white-space: nowrap;">**[Xfina Labs: Portfolio Engine](https://labs.xfina.dev/portfolio-engine/)**</span> | <span style="white-space: nowrap;">🚧 In progress</span> | How a multi-asset portfolio would have behaved, on data you bring |
| <span style="white-space: nowrap;">**[Xsteer.in](https://xsteer.in)**</span> | <span style="white-space: nowrap;">📝 To do</span> | Statements in, a month's money to-do list out |

## 💱 Getting money out: the FX story

<!-- view: full -->

Most of the year went into one question: **how to send rupees abroad without losing them on the way.** 4 banks, 7 routes.

<div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px; margin: 14px 0; font-size: 0.84em; line-height: 1.35;">
<div class="fragment fade-up" style="padding: 12px; border-radius: 12px; border: 2px solid rgba(150,150,150,0.8); background: rgba(150,150,150,0.08);"><div style="font-size: 1.3em; font-weight: 800; color: rgb(150,150,150);">Before</div><strong>ICICI Money2World</strong><br/><span style="opacity: 0.8;">Zero commission and a reduced markup for IBKR, until ICICI withdrew it</span></div>
<div class="fragment fade-up" style="padding: 12px; border-radius: 12px; border: 2px solid rgba(245,197,66,0.8); background: rgba(245,197,66,0.08);"><div style="font-size: 1.3em; font-weight: 800; color: rgb(245,197,66);">Mar</div><strong><a href="https://sakthipriyan.com/building-wealth/blogs/funding-interactive-brokers-from-india-using-fx-retail/">FX Retail</a> + Money2World</strong><br/><span style="opacity: 0.8;">ICICI stuck at <strong>1.75%</strong>, so I sent via <strong>HDFC at 50p/USD</strong>, and via Money2World at ICICI's <strong>~90p discount</strong></span></div>
<div class="fragment fade-up" style="padding: 12px; border-radius: 12px; border: 2px solid rgba(59,178,115,0.8); background: rgba(59,178,115,0.08);"><div style="font-size: 1.3em; font-weight: 800; color: rgb(59,178,115);">Apr</div><strong><a href="https://sakthipriyan.com/building-wealth/blogs/bank-of-baroda-fx-retail-for-ibkr-from-a-0.10-per-usd-markup-to-an-additional-foreign-bank-charge/">Bank of Baroda</a></strong><br/><span style="opacity: 0.8;">Offered <strong>10p/USD</strong>. A USD 100 test run cost nothing, but it was forms, scans and email</span></div>
<div class="fragment fade-up" style="padding: 12px; border-radius: 12px; border: 2px solid rgba(59,178,115,0.8); background: rgba(59,178,115,0.08);"><div style="font-size: 1.3em; font-weight: 800; color: rgb(59,178,115);">May–Jul</div><strong><a href="https://sakthipriyan.com/building-wealth/blogs/fx-retail-via-bharat-connect-private-bank-speed-at-public-bank-rates-a-live-transaction-walkthrough/">Bharat Connect Forex</a></strong><br/><span style="opacity: 0.8;"><strong>20p/USD</strong> for HDFC and ICICI through the BHIM app, with no rate to negotiate</span></div>
<div class="fragment fade-up" style="padding: 12px; border-radius: 12px; border: 2px solid rgba(232,115,90,0.8); background: rgba(232,115,90,0.08);"><div style="font-size: 1.3em; font-weight: 800; color: rgb(232,115,90);">Aug</div><strong><a href="https://sakthipriyan.com/building-wealth/blogs/failed-fx-retail-bhim-bharat-connect-transaction/">It failed</a></strong><br/><span style="opacity: 0.8;">An 11-day lien on Bharat Connect. Back on BoB, a <strong>Foreign Bank Charge</strong> ate most of its 10p edge</span></div>
<div class="fragment fade-up" style="padding: 12px; border-radius: 12px; border: 2px solid rgba(59,178,115,0.8); background: rgba(59,178,115,0.08);"><div style="font-size: 1.3em; font-weight: 800; color: rgb(59,178,115);">Sep, Nov</div><strong>Bharat Connect again</strong><br/><span style="opacity: 0.8;">Back on ICICI via BHIM. October went all domestic: no Nasdaq, no remittance</span></div>
<div class="fragment fade-up" style="padding: 12px; border-radius: 12px; border: 2px solid rgba(59,178,115,0.8); background: rgba(59,178,115,0.08);"><div style="font-size: 1.3em; font-weight: 800; color: rgb(59,178,115);">Dec</div><strong><a href="https://sakthipriyan.com/building-wealth/blogs/state-of-the-1-portfolio-returns-allocation-rebalancing-december-2026/">AU Small Finance Bank</a></strong><br/><span style="opacity: 0.8;">ICICI hit the Bharat Connect <strong>UPI limit</strong>, so the rest went via AU: "zero markup", yet <strong>0.20%</strong> above live. ICICI: <strong>0.22%</strong> plus a fixed ₹1,000 fee</span></div>
<div class="fragment fade-up" style="padding: 12px; border-radius: 12px; border: 2px solid rgba(150,150,150,0.8); background: rgba(150,150,150,0.08);"><div style="font-size: 1.3em; font-weight: 800; color: rgb(150,150,150);">Dec 7</div><strong>ICICI, unasked</strong><br/><span style="opacity: 0.8;">Set my FX Retail markup to <strong>1.4%</strong>, down from the 1.75% default but still far above Bharat Connect's 20p/USD</span></div>
</div>

<div class="fragment fade-up" style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px; margin: 0 0 10px; font-size: 0.72em; line-height: 1.35;"><div style="padding: 6px 10px; border-left: 3px solid var(--accent);"><strong>ICICI</strong><br/><span style="opacity: 0.8;">IBKR discount · branch discount<br/>FX Retail via BHIM</span></div><div style="padding: 6px 10px; border-left: 3px solid var(--accent);"><strong>HDFC</strong><br/><span style="opacity: 0.8;">RemitNow<br/>FX Retail Web + RemitNow</span></div><div style="padding: 6px 10px; border-left: 3px solid var(--accent);"><strong>Bank of Baroda</strong><br/><span style="opacity: 0.8;">FX Retail, branch processing</span></div><div style="padding: 6px 10px; border-left: 3px solid var(--accent);"><strong>AU</strong><br/><span style="opacity: 0.8;">Bank rate card: zero markup</span></div></div>

<p class="fragment fade-up">From <strong>1.75%</strong> to <strong>zero markup</strong>, one bank and channel at a time. The open question: how long AU keeps it.</p>

### 🧾 The tax side

<!-- camera: behind right solid -->

Money sent abroad comes back at tax time:

<!-- steps -->
- **Mar**: [Form 12BAA](https://sakthipriyan.com/building-wealth/blogs/using-form-12baa-to-reduce-cashflow-drag-on-international-investments/), TCS back through salary TDS
- **Aug**: [my ITR-2](https://sakthipriyan.com/building-wealth/blogs/demystifying-itr-2-my-fy-2025-26-tax-filing-journey/), with **Schedule FA for the first time**
- **Dec**: [A History of LRS in India](https://sakthipriyan.com/building-wealth/slides/a-history-of-lrs-in-india-from-25000-to-250000-then-tcs-then-form-122/), and what TCS costs

## 🔜 What's next in 2027

<!-- camera: behind left solid -->

<!-- steps -->
- **Projects**
  - Portfolio Engine
  - Xsteer.in
  - The Global Indian Investor
- **Monthly**
  - Building Wealth Digest
  - State of the 1 Portfolio
- **A video every week**

## 🙏 Thank you

<!-- camera: on, full, on, off -->

Thank you for reading and watching this year.<br/>🎉 **Wishing you a Happy, Compounding New Year 2027!**

👍 Like · 💬 Comment · 🔄 Share · 📌 Subscribe [YouTube](https://www.youtube.com/channel/UC2XqaTqSPfLwgTSf5sIF_BQ) | [Digest](https://sakthipriyan.com/building-wealth/blogs/state-of-the-1-portfolio-returns-allocation-rebalancing-december-2026/#subscribe)

<style>.bw-url-logo .lt{display:none !important;} body[data-mode="light"] .bw-url-logo .dk{display:none !important;} body[data-mode="light"] .bw-url-logo .lt{display:inline-block !important;}</style>
<p class="bw-url-logo" style="margin:0;"><a href="https://sakthipriyan.com/building-wealth/start-here/" aria-label="Start here: sakthipriyan.com/building-wealth"><img class="dk" src="/img/logo/building-wealth-url-dark.svg" alt="sakthipriyan.com/building-wealth" style="height:2.4em;width:auto;border:0;box-shadow:none;background:none;margin:0;display:inline-block;"><img class="lt" src="/img/logo/building-wealth-url-light.svg" alt="sakthipriyan.com/building-wealth" style="height:2.4em;width:auto;border:0;box-shadow:none;background:none;margin:0;display:inline-block;"></a></p>

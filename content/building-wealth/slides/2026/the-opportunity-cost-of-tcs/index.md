---
title: "The Opportunity Cost of TCS — LRS Remittances and Form 122"
engine: slidetake
accent: "#f5c542"          # the section's colour, so a recording matches the site
date: "2026-12-13"
draft: false
layout: "slides"
type: "slides"
summary: "TCS on LRS is refundable, but it locks up capital. One year of ₹2 lakh monthly remittances shows the cost, as a share of the capital invested: 1.49% via an ITR refund, 2.87% if the refund is late, and just 0.32% with Form 122."
js_tools:
 - gsap
covers: tcs-opportunity-cost
wealth_tags:
  - TCS
  - LRS
  - Form 122
  - Form 12baa
  - Taxation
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
duration: 12m
timer: always
related:
  - "[Book chapter: The Opportunity Cost of TCS](https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/05-tcs-opportunity-cost/)"
  - "[Chapter 3: LRS, how to send money](https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/03-lrs-how-to-send-money/)"
  - "[Chapter 4: FX Retail, a deep dive](https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/04-fx-retail-a-deep-dive/)"
  - "[RealValue FX Engine](https://sakthipriyan.com/building-wealth/tools/realvalue-fx-engine/)"
---

<!-- camera: on, full, on -->
<!-- logo: url -->

<h2 class="title-scramble">The Opportunity Cost of TCS</h2>
<h4 class="subtitle-fade2" style="color: var(--r-heading-color, var(--text))" data-gsap='{"from": {"opacity": 0, "y": 30}, "duration": 1, "delay": 2}'>📖 <a href="https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/" target="_blank">The Global Indian Investor</a> · <a href="https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/05-tcs-opportunity-cost/" target="_blank">Chapter 5</a></h4>
<br/>
<h4 class="subtitle-fade" data-gsap='{"from": {"opacity": 0, "y": 30}, "duration": 1, "delay": 2.5}'>TCS is refundable. The wait is what costs you.</h4>
<h4 class="subtitle-fade2" data-gsap='{"from": {"opacity": 0, "y": 30}, "duration": 1, "delay": 3}'>Dec 13, 2026</h4>
<br/>
<style>.bw-url-logo .lt{display:none !important;} body[data-mode="light"] .bw-url-logo .dk{display:none !important;} body[data-mode="light"] .bw-url-logo .lt{display:inline-block !important;}</style>
<p data-gsap='{"from": {"opacity": 0, "y": 20}, "duration": 0.8, "delay": 3.5}' class="bw-url-logo" style="margin:0;"><a href="https://sakthipriyan.com/building-wealth/" aria-label="sakthipriyan.com/building-wealth"><img class="dk" src="/img/logo/building-wealth-url-dark.svg" alt="sakthipriyan.com/building-wealth" style="height:2.4em;width:auto;border:0;box-shadow:none;background:none;margin:0;display:inline-block;"><img class="lt" src="/img/logo/building-wealth-url-light.svg" alt="sakthipriyan.com/building-wealth" style="height:2.4em;width:auto;border:0;box-shadow:none;background:none;margin:0;display:inline-block;"></a></p>

--

### Disclaimer
<!-- camera: on, off, on -->

|                    |                                                             |
|--------------------|-------------------------------------------------------------|
| **Personal Fit**   | Based on my experience & comfort                     |
| **Purpose**        | Educational — not financial advice                    |
| **Assumptions**    | 16% return, ₹2 lakh a month: your numbers will differ |
| **Rules**          | Verify tax/regulatory details with a professional                        |
| **Responsibility** | Make decisions aligned with your goals                     |

---

### 🤔 My First Instinct

<!-- camera: behind bottom -->

> <span style="font-size: 1.4em;"><strong>20% TCS? I'll just stay below ₹10 lakh a year.</strong></span>

<p class="fragment fade-up">Then I computed the numbers. It was not as bad as it looked, <strong>once Form 122 entered the picture</strong>.</p>

---

### 💰 What TCS on LRS Is

**Tax Collected at Source**, taken by the bank when you remit for **investment** under LRS

<div style="display: flex; gap: 24px; justify-content: center; margin: 28px 0;">
<div class="fragment fade-up" style="flex: 1; min-width: 0; max-width: 400px; padding: 24px 16px; border-radius: 16px; border: 3px solid #3bb273; background: rgba(59,178,115,0.12);">
<div style="font-size: 2.6em; font-weight: 800; white-space: nowrap; color: #3bb273; line-height: 1.1;">0%</div>
<div style="font-size: 0.85em; font-weight: 700; white-space: nowrap;">on the first ₹10 lakh</div>
<div style="font-size: 0.65em; opacity: 0.75;">for investment, each financial year</div>
</div>
<div class="fragment fade-up" style="flex: 1; min-width: 0; max-width: 400px; padding: 24px 16px; border-radius: 16px; border: 3px solid #e8735a; background: rgba(232,115,90,0.12);">
<div style="font-size: 2.6em; font-weight: 800; white-space: nowrap; color: #e8735a; line-height: 1.1;">20%</div>
<div style="font-size: 0.85em; font-weight: 700; white-space: nowrap;">above ₹10 lakh</div>
<div style="font-size: 0.65em; opacity: 0.75;">on the amount above ₹10 lakh, across all banks</div>
</div>
</div>

<p class="fragment fade-up"><strong>Not an extra tax:</strong> an advance, credited against your income tax for the year.</p>

--

### 💰 What TCS Is / An Interest-Free Loan

<!-- camera: behind solid -->

- <!-- .element: class="fragment fade-up" --> The bank deducts TCS <strong>the moment you remit</strong>
- <!-- .element: class="fragment fade-up" --> It sits with the government as a <strong>tax credit</strong>
- <!-- .element: class="fragment fade-up" --> That money <strong>can't be invested</strong> until you get it back
- <!-- .element: class="fragment fade-up" --> The returns it would have earned: <strong>the opportunity cost</strong>

> <!-- .element: class="fragment fade-up" --> In effect, a <strong>temporary interest-free loan</strong> from global investors to the government.

---

### 🔁 Two Ways to Get It Back

```d2
vars: {
  d2-config: {
    pad: 20
  }
}

grid-columns: 1

classes: {
  n: {
    style: {
      border-radius: 6
      stroke-width: 1
      font-size: 16
    }
  }
  group: {
    grid-gap: 40
    style: {
      border-radius: 8
      stroke-width: 2
      font-size: 18
    }
  }
}

ITR: "① Refund via ITR: wait for the year to close" {
  class: group
  grid-columns: 3
  style.stroke: "#e8735a"

  Paid: "TCS collected\nApr 2025 – Mar 2026" { class: n }
  Filed: "ITR filed\nJul 2026" { class: n }
  Refund: "Refund credited\nOct 2026, or later" { class: n; style.stroke: "#e8735a"; style.stroke-width: 2 }

  Paid -> Filed -> Refund
}

F122: "② Form 122 (was Form 12BAA): adjust against salary TDS" {
  class: group
  grid-columns: 4
  style.stroke: "#3bb273"

  Paid: "TCS collected\nwith each remittance" { class: n }
  Form: "Form 122 to employer\nbefore payroll" { class: n }
  TDS: "Lower TDS\nin the same year's salary" { class: n; style.stroke: "#3bb273"; style.stroke-width: 2 }
  Rest: "Anything left\nclaimed in ITR" { class: n }

  Paid -> Form -> TDS -> Rest
}
```

<p>Form 122 is for the <strong>salaried</strong>: back through the <strong>next few payrolls</strong>, not 12–18 months.</p>

---

### 📊 One Year of Remittances

<!-- view: full -->

**~₹2 lakh** on the first working day of every month · Apr 2025 – Mar 2026 · FX Retail at 20p/USD + ₹1,000 fee · Form 12BAA in FY 2025-26

```echarts
{
 "legend": {"top": 0, "textStyle": {"fontSize": 15}},
 "grid": {"left": 10, "right": 10, "top": 44, "bottom": 10, "containLabel": true},
 "xAxis": {"type": "category", "axisTick": {"show": false},
  "axisLabel": {"fontSize": 16, "fontWeight": "bold"},
  "data": ["Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec", "Jan", "Feb", "Mar"]},
 "yAxis": {"type": "value", "max": 215, "axisLabel": {"fontSize": 14, "formatter": "₹{value}k"},
  "splitLine": {"lineStyle": {"type": "dashed", "opacity": 0.3}}},
 "series": [
  {"name": "Converted to USD", "type": "bar", "stack": "m", "barWidth": "62%", "color": "#3bb273",
   "data": [198.06, 198.04, 198.02, 198.07, 198.02, 166.29, 165.04, 165.05, 165.11, 165.30, 165.10, 165.09]},
  {"name": "TCS (20%)", "type": "bar", "stack": "m", "color": "#e8735a",
   "label": {"show": true, "position": "inside", "fontSize": 13, "fontWeight": "bold", "color": "#fff", "formatter": "₹{c}k"},
   "data": [{"value": 0, "label": {"show": false}}, {"value": 0, "label": {"show": false}}, {"value": 0, "label": {"show": false}}, {"value": 0, "label": {"show": false}}, {"value": 0, "label": {"show": false}},
    31.8, 33.1, 33.1, 33.1, 33.1, 33.1, 33.1]},
  {"name": "FX charges + GST", "type": "bar", "stack": "m", "color": "#9aa0a6",
   "label": {"show": true, "position": "top", "fontSize": 14, "fontWeight": "bold", "color": "inherit"},
   "data": [
    {"value": 1.91, "label": {"formatter": "$2,317"}}, {"value": 1.92, "label": {"formatter": "$2,342"}},
    {"value": 1.91, "label": {"formatter": "$2,314"}}, {"value": 1.91, "label": {"formatter": "$2,312"}},
    {"value": 1.90, "label": {"formatter": "$2,260"}}, {"value": 1.80, "label": {"formatter": "$1,886"}},
    {"value": 1.79, "label": {"formatter": "$1,858"}}, {"value": 1.79, "label": {"formatter": "$1,859"}},
    {"value": 1.79, "label": {"formatter": "$1,848"}}, {"value": 1.60, "label": {"formatter": "$1,838"}},
    {"value": 1.78, "label": {"formatter": "$1,796"}}, {"value": 1.78, "label": {"formatter": "$1,810"}}]}
 ]
}
```

<p>Past ₹10 lakh in September: the same ₹2 lakh buys <strong>~$450 less</strong> each month. Over the year, <strong>₹2.30 lakh of TCS</strong>: the biggest outflow, bigger than every fee.</p>

---

### ⏳ The Opportunity Cost / How Long TCS Stays Locked

<!-- view: full -->

TCS still locked, month by month · **16%** return: 12% S&P 500 + 4% INR depreciation

```echarts
{
 "legend": {"top": 0, "textStyle": {"fontSize": 15}, "data": ["Form 122 (Mar 2026)", "Refund via ITR (Oct 2026)", "Delayed refund (Jul 2027)"]},
 "grid": {"left": 10, "right": 30, "top": 44, "bottom": 10, "containLabel": true},
 "xAxis": {"type": "time", "min": "2025-04-01", "max": "2027-09-30",
  "axisLabel": {"fontSize": 14, "formatter": "{MMM} {yyyy}"}, "splitLine": {"show": false}},
 "yAxis": {"type": "value", "max": 3, "axisLabel": {"fontSize": 14, "formatter": "₹{value}L"},
  "splitLine": {"lineStyle": {"type": "dashed", "opacity": 0.3}}},
 "series": [
  {"name": "Delayed refund (Jul 2027)", "type": "line", "step": "end", "symbol": "none", "color": "#b8452f",
   "lineStyle": {"width": 3, "type": "dashed"}, "areaStyle": {"opacity": 0.12},
   "data": [["2025-04-01", 0], ["2025-09-01", 0.318], ["2025-10-01", 0.649], ["2025-11-03", 0.980], ["2025-12-01", 1.311],
    ["2026-01-02", 1.642], ["2026-02-02", 1.973], ["2026-03-02", 2.304],
    {"value": ["2027-07-31", 2.304], "symbol": "circle", "symbolSize": 10,
     "label": {"show": true, "position": "top", "fontSize": 16, "fontWeight": "bold", "color": "#b8452f", "formatter": "Refund Jul 2027\n₹62,186 lost"}},
    ["2027-07-31", 0],
    ["2027-09-30", 0]]},
  {"name": "Refund via ITR (Oct 2026)", "type": "line", "step": "end", "symbol": "none", "color": "#e8735a",
   "lineStyle": {"width": 3}, "areaStyle": {"opacity": 0.22},
   "data": [["2025-04-01", 0], ["2025-09-01", 0.318], ["2025-10-01", 0.649], ["2025-11-03", 0.980], ["2025-12-01", 1.311],
    ["2026-01-02", 1.642], ["2026-02-02", 1.973],
    {"value": ["2026-03-02", 2.304], "symbol": "circle", "symbolSize": 10,
     "label": {"show": true, "position": "top", "distance": 8, "fontSize": 16, "fontWeight": "bold", "color": "#fff", "backgroundColor": "#e8735a", "padding": [4, 8], "borderRadius": 4, "textBorderWidth": 0, "formatter": "₹2.30 lakh locked"}},
    {"value": ["2026-10-31", 2.304], "symbol": "circle", "symbolSize": 10,
     "label": {"show": true, "position": "top", "fontSize": 16, "fontWeight": "bold", "color": "#e8735a", "formatter": "Refund Oct 2026\n₹32,353 lost"}},
    ["2026-10-31", 0],
    ["2027-09-30", 0]]},
  {"name": "Form 122 (Mar 2026)", "type": "line", "step": "end", "symbol": "none", "color": "#3bb273",
   "lineStyle": {"width": 4}, "areaStyle": {"opacity": 0.45}, "z": 5,
   "data": [["2025-04-01", 0], ["2025-09-01", 0.318], ["2025-09-30", 0.273], ["2025-10-01", 0.604], ["2025-10-31", 0.503],
    ["2025-11-03", 0.834], ["2025-11-30", 0.667], ["2025-12-01", 0.998], ["2025-12-31", 0.749],
    {"value": ["2026-01-02", 1.080], "symbol": "circle", "symbolSize": 10,
     "label": {"show": true, "position": "top", "distance": 8, "fontSize": 16, "fontWeight": "bold", "color": "#fff", "backgroundColor": "#3bb273", "padding": [4, 8], "borderRadius": 4, "textBorderWidth": 0, "formatter": "₹1.08 lakh locked"}},
    ["2026-01-31", 0.720], ["2026-02-02", 1.051], ["2026-02-28", 0.525], ["2026-03-02", 0.856],
    {"value": ["2026-03-31", 0.856], "symbol": "circle", "symbolSize": 10,
     "label": {"show": true, "position": "right", "fontSize": 16, "fontWeight": "bold", "color": "#3bb273", "formatter": "All back by Mar 2026\n₹6,934 lost"}},
    ["2026-03-31", 0],
    ["2027-09-30", 0]]}
 ]
}
```

<p>ITR refund: September's TCS waits <strong>14 months</strong>, <strong>23</strong> if late. Form 122: never more than <strong>₹1.08 lakh</strong> locked, <strong>all back by March</strong>.</p>

--

### ⏳ The Opportunity Cost / Total Cost, Three Ways

<!-- view: full -->

What it costs to move ₹21.69 lakh abroad in a year, as a % of the amount invested

```echarts
{
 "legend": {"top": 0, "textStyle": {"fontSize": 15}, "data": ["TCS opportunity cost", "FX charges", "GST on charges"]},
 "title": [
  {"text": "4.11%", "left": "83%", "top": "40%", "textAlign": "center",
   "textStyle": {"fontSize": 30, "fontWeight": "bold", "color": "#b8452f"}},
  {"text": "Delayed refund", "subtext": "TCS opportunity cost: 2.87%\n₹62,186 lost", "left": "83%", "top": "72%", "textAlign": "center", "itemGap": 6,
   "textStyle": {"fontSize": 20, "fontWeight": "bold"}, "subtextStyle": {"fontSize": 16}},
  {"text": "2.74%", "left": "50%", "top": "40%", "textAlign": "center",
   "textStyle": {"fontSize": 30, "fontWeight": "bold", "color": "#e8735a"}},
  {"text": "Refund via ITR", "subtext": "TCS opportunity cost: 1.49%\n₹32,353 lost", "left": "50%", "top": "72%", "textAlign": "center", "itemGap": 6,
   "textStyle": {"fontSize": 20, "fontWeight": "bold"}, "subtextStyle": {"fontSize": 16}},
  {"text": "1.57%", "left": "17%", "top": "40%", "textAlign": "center",
   "textStyle": {"fontSize": 30, "fontWeight": "bold", "color": "#3bb273"}},
  {"text": "Form 122", "subtext": "TCS opportunity cost: 0.32%\n₹6,934 lost", "left": "17%", "top": "72%", "textAlign": "center", "itemGap": 6,
   "textStyle": {"fontSize": 20, "fontWeight": "bold"}, "subtextStyle": {"fontSize": 16}}
 ],
 "series": [
  {"name": "Form 122", "type": "pie", "radius": ["36%", "56%"], "center": ["17%", "45%"],
   "itemStyle": {"borderRadius": 5, "borderWidth": 3, "borderColor": "transparent"},
   "label": {"show": false}, "labelLine": {"show": false},
   "data": [
    {"name": "TCS opportunity cost", "value": 6934, "itemStyle": {"color": "#e8735a"}},
    {"name": "FX charges", "value": 21881, "itemStyle": {"color": "#9aa0a6"}},
    {"name": "GST on charges", "value": 5177, "itemStyle": {"color": "#f5c542"}}
   ]},
  {"name": "Refund via ITR", "type": "pie", "radius": ["36%", "56%"], "center": ["50%", "45%"],
   "itemStyle": {"borderRadius": 5, "borderWidth": 3, "borderColor": "transparent"},
   "label": {"show": false}, "labelLine": {"show": false},
   "data": [
    {"name": "TCS opportunity cost", "value": 32353, "itemStyle": {"color": "#e8735a"}},
    {"name": "FX charges", "value": 21881, "itemStyle": {"color": "#9aa0a6"}},
    {"name": "GST on charges", "value": 5177, "itemStyle": {"color": "#f5c542"}}
   ]},
  {"name": "Delayed refund", "type": "pie", "radius": ["36%", "56%"], "center": ["83%", "45%"],
   "itemStyle": {"borderRadius": 5, "borderWidth": 3, "borderColor": "transparent"},
   "label": {"show": false}, "labelLine": {"show": false},
   "data": [
    {"name": "TCS opportunity cost", "value": 62186, "itemStyle": {"color": "#e8735a"}},
    {"name": "FX charges", "value": 21881, "itemStyle": {"color": "#9aa0a6"}},
    {"name": "GST on charges", "value": 5177, "itemStyle": {"color": "#f5c542"}}
   ]}
 ]
}
```

<p>Waiting for the ITR refund, TCS costs <strong>more than the FX conversion itself</strong>. With Form 122 it shrinks to a fifth: <strong>FX charges become two-thirds</strong> of the cost.</p>

<small>FX charges ₹21,881 + GST ₹5,177 are the same in all three. Computed with the <a href="https://sakthipriyan.com/building-wealth/tools/realvalue-fx-engine/" target="_blank">RealValue FX Engine</a>: try your own numbers.</small>

---

### 🛠️ Form 122 in Practice / Payroll

<!-- camera: behind solid -->

Few employees remit under LRS, so payroll teams may not have seen it before.

- <!-- .element: class="fragment fade-up" --> I had to <strong>walk the payroll team through it</strong>: some hesitation at first
- <!-- .element: class="fragment fade-up" --> Form 122 is a <strong>self-declaration</strong>: no extra proof such as a tax credit statement is generally needed
- <!-- .element: class="fragment fade-up" --> I shared the <strong>guidelines, the bank's TCS PDFs and my tracking sheet</strong>
- <!-- .element: class="fragment fade-up" --> After the first month: <strong>routine, like clockwork</strong>

--

### 🛠️ Form 122 in Practice / My Monthly Routine

Every month I remit and TCS is collected, the same six steps

<div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 18px; margin-top: 28px; font-size: 0.72em; text-align: left;">
<div style="padding: 16px 18px; border-radius: 12px; border: 2px solid rgba(232,115,90,0.7); background: rgba(232,115,90,0.08);"><div style="font-size: 1.6em;">🏦</div><strong>1 · Remit</strong><br/>The bank collects TCS and sends a <strong>debit advice PDF</strong></div>
<div style="padding: 16px 18px; border-radius: 12px; border: 2px solid rgba(232,115,90,0.7); background: rgba(232,115,90,0.08);"><div style="font-size: 1.6em;">📥</div><strong>2 · File the proof</strong><br/>Advice PDF, and any extra TCS document, into <strong>Transactions</strong></div>
<div style="padding: 16px 18px; border-radius: 12px; border: 2px solid rgba(245,197,66,0.8); background: rgba(245,197,66,0.08);"><div style="font-size: 1.6em;">📊</div><strong>3 · Update the tracker</strong><br/>A new row, and the <strong>running total</strong> of TCS paid</div>
<div style="padding: 16px 18px; border-radius: 12px; border: 2px solid rgba(245,197,66,0.8); background: rgba(245,197,66,0.08);"><div style="font-size: 1.6em;">📝</div><strong>4 · Fill Form 122</strong><br/>Downloaded from the <a href="https://www.incometaxindia.gov.in/w/form-no.-122" target="_blank">Income Tax site</a>, a <strong>self-declaration</strong></div>
<div style="padding: 16px 18px; border-radius: 12px; border: 2px solid rgba(59,178,115,0.8); background: rgba(59,178,115,0.08);"><div style="font-size: 1.6em;">✉️</div><strong>5 · Email payroll</strong><br/>The new total, with <strong>Form 122 and the PDFs attached</strong></div>
<div style="padding: 16px 18px; border-radius: 12px; border: 2px solid rgba(59,178,115,0.8); background: rgba(59,178,115,0.08);"><div style="font-size: 1.6em;">💸</div><strong>6 · Verify the tax sheet</strong><br/>Check payroll has the <strong>updated TCS</strong> and the <strong>new TDS</strong> computed from it</div>
</div>

--

### 🛠️ Step 1 · Remit

<!-- view: full -->

🏦 Send the money. The bank collects TCS and sends a **debit advice PDF**, with **the TCS collected** on its own line.

<!-- steps -->

![HDFC Bank · account statement, the TCS CHARGES debit](advice-hdfc.png)

![Bank of Baroda · LRS advice, TCS collected 20 Percent](advice-bob.png)

![ICICI Bank · debit advice, Tax Collected at Source@20%](advice-icici.png)

![AU Small Finance Bank · debit advice, Tax Collected at Source (TCS)](advice-au.png)

--

### 🛠️ Step 2 · File the Proof

📥 The advice PDF, and any extra TCS document, goes into **Transactions**

<div style="display: flex; gap: 16px; justify-content: center; margin: 28px 0; font-size: 0.75em;">
<div style="padding: 10px 18px; border-radius: 10px; border: 2px solid rgba(245,197,66,0.8);">🗂️ <strong>Tax year 2026-27</strong></div>
<div style="align-self: center; opacity: 0.6;">→</div>
<div style="padding: 10px 18px; border-radius: 10px; border: 2px solid rgba(232,115,90,0.9); background: rgba(232,115,90,0.12);">📁 <strong>Transactions</strong></div>
<div style="padding: 10px 18px; border-radius: 10px; border: 2px solid rgba(154,160,166,0.8);">📁 Form 122</div>
<div style="padding: 10px 18px; border-radius: 10px; border: 2px solid rgba(154,160,166,0.8);">📊 TCS Paid sheet</div>
</div>

- One folder per **tax year**, three things inside
- Files named `YYYY-MM-DD-…pdf`, so they **sort by date**
- Some banks send the TCS on a **separate document**: file that too

--

### 🛠️ Step 3 · Update the Tracker

📊 A new row in the **TCS Paid sheet**, and the **running total** for the year

| Bank | Transaction | Additional docs | Form 122 | TCS paid | Total TCS paid |
|---|---|---|---|---|---|
| Bank of Baroda | `2026-08-12` advice | | `2026-08-14` form | **A** | **A** |
| ICICI Bank | `2026-09-01` debit advice | `2026-09-01` additional TCS | `2026-09-28` form | **B** | **A + B** |
| ICICI Bank | `2026-11-02` debit advice | | `2026-11-24` form | **C** | **A + B + C** |
| ICICI Bank | `2026-12-01` debit advice | | | **D** | **A + … + D** |
| AU Small Finance Bank | `2026-12-04` debit advice | | `2026-12-11` form | **E** | **A + … + E** |

<!-- steps -->
- Payroll only needs **the last column**: the running total

--

### 🛠️ Step 4 · Fill Form 122

<!-- view: full -->

📝 Download it from the [Income Tax site](https://www.incometaxindia.gov.in/w/form-no.-122), fill it, sign it: a **self-declaration**, saved into **Form 122**

<!-- steps -->

![Part A · particulars of the employee](form-122-p1.png)

![Part C, item 4 · TCS collected, one row per bank, with the total](form-122-p2.png)

![Declaration · signed and dated](form-122-p3.png)

![Annexure · left blank](form-122-p4.png)

--

### 🛠️ Step 5 · Email Payroll

<!-- view: full -->

<div style="max-width: 1100px; margin: 36px auto 0; text-align: left; font-size: 1.25em; border: 2px solid rgba(154,160,166,0.6); border-radius: 12px; overflow: hidden;">
<div style="padding: 10px 18px; background: rgba(154,160,166,0.12);"><strong>Subject:</strong> Form 122 - TCS Declaration for Tax Year 2026-27<br/><span style="opacity: 0.75;">📎 YYYY-MM-DD-DEBIT_ADVICE.pdf · 📎 YYYY-MM-DD-form-no-122.pdf</span></div>
<div style="padding: 14px 18px; line-height: 1.5;">
Hi,<br/><br/>
I have updated the sheet with this month's entry.<br/>
Total TCS Paid: <strong style="color: #3bb273;">₹ ‹running total›</strong><br/><br/>
<strong>Please update the TCS paid amount to the figure above for my monthly TDS calculations.</strong><br/><br/>
Attaching the Form 122 and the documentation for the additional TCS of <strong style="color: #e8735a;">₹ ‹this month›</strong> paid this month.
</div>
</div>

--

### 🛠️ Step 6 · Verify the Tax Sheet

<!-- view: full -->

💸 Payroll replies with the **revised tax sheet**: check **TCS Deduction** matches the tracker's running total, and the **TDS** for the remaining months is recomputed from it.

![Income Tax Computation · Tax Paid Till Date, the TCS Deduction row](income-tax-report.png)


--

### 🛠️ Once a Year · Check Form 26AS

🗓️ Before filing the ITR, open **Form 26AS** on the income tax portal: every bank's TCS should be there, against your PAN

| Name of collector | TAN | TCS collected | Matches tracker? |
|---|---|---|---|
| Bank of Baroda | `XXXX•••••X` | **A** | ✅ |
| ICICI Bank | `XXXX•••••X` | **B + C + D** | ✅ |
| AU Small Finance Bank | `XXXX•••••X` | **E** | ✅ |
| **Total** | | **A + … + E** | ✅ same as payroll's TCS |

<!-- steps -->
- **Missing or short?** The bank hasn't filed its TCS return: ask the bank
- Only what's in 26AS can be **claimed in the ITR**
---

### 🎯 My Takeaways

<!-- camera: behind solid -->

- <!-- .element: class="fragment fade-up" --> <strong>Form 122</strong> was the key enabler of my global investing
- <!-- .element: class="fragment fade-up" --> <strong>Don't cap yourself at ₹10 lakh</strong> out of fear of TCS: <a href="https://sakthipriyan.com/building-wealth/tools/realvalue-fx-engine/" target="_blank">compute it first</a>
- <!-- .element: class="fragment fade-up" --> Not salaried? <strong>Count TCS in your advance tax</strong>: even better

> <!-- .element: class="fragment fade-up" --> TCS is not the real problem. <strong>Delayed recovery is.</strong>

---

<!-- camera: on, full, on, off -->
<!-- logo: url -->

<div>
<h3 data-gsap='{"from": {"opacity": 0, "y": -50, "scale": 1.5}, "duration": 0.8, "delay": 1.2}'>
<strong>Found this useful? 🙂</strong>
</h3>
</div>

<div style="font-size: 1.3em; margin: 16px 0;">
<p data-gsap='{"from": {"opacity": 0, "x": -100}, "duration": 0.6, "delay": 2}'>📖 <a href="https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/" target="_blank">The Global Indian Investor</a> · <a href="https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/05-tcs-opportunity-cost/" target="_blank">Chapter 5</a></p>
<p data-gsap='{"from": {"opacity": 0, "scale": 0}, "duration": 0.6, "delay": 2.6, "ease": "back.out(2)"}'>👍 Like · 💬 Comment · 🔄 Share · 📌 Subscribe <a href="https://www.youtube.com/channel/UC2XqaTqSPfLwgTSf5sIF_BQ" target="_blank">YouTube</a> | <a href="https://sakthipriyan.com/building-wealth/books/the-global-indian-investor/05-tcs-opportunity-cost/#subscribe" target="_blank">Digest</a></p>
</div>

<h3 data-gsap='{"from": {"opacity": 0, "scale": 3, "rotation": 360}, "duration": 1.5, "delay": 3.4, "ease": "elastic.out(1, 0.3)"}'>
<strong>✨ Thank You 🙏</strong>
</h3>

<style>.bw-url-logo .lt{display:none !important;} body[data-mode="light"] .bw-url-logo .dk{display:none !important;} body[data-mode="light"] .bw-url-logo .lt{display:inline-block !important;}</style>
<p data-gsap='{"from": {"opacity": 0, "y": 20}, "duration": 0.8, "delay": 4.4}' class="bw-url-logo" style="margin:12px 0 0;"><a href="https://sakthipriyan.com/building-wealth/" aria-label="sakthipriyan.com/building-wealth"><img class="dk" src="/img/logo/building-wealth-url-dark.svg" alt="sakthipriyan.com/building-wealth" style="height:2.4em;width:auto;border:0;box-shadow:none;background:none;margin:0;display:inline-block;"><img class="lt" src="/img/logo/building-wealth-url-light.svg" alt="sakthipriyan.com/building-wealth" style="height:2.4em;width:auto;border:0;box-shadow:none;background:none;margin:0;display:inline-block;"></a></p>

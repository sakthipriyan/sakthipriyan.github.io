---
title: "State of the 1 Portfolio — December 2026"
engine: slidetake
accent: "#f5c542"          # the section's colour, so a recording matches the site
date: "2026-12-05"
draft: false
layout: "slides"
type: "slides"
summary: "December 2026 State of the 1 Portfolio in a few slides: returns, a sharp jump in drift, a month that sent everything to Nasdaq 100 in two remittances, what each one cost and took, and the allocation history."
js_tools:
  - gsap
  - echarts
covers: st1p-2026-12
wealth_tags:
  - Asset Allocation
  - Rebalancing
  - State Of The 1 Portfolio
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
duration: 8m
timer: always
related:
  - "[Blog: State of the 1 Portfolio (December 2026)](https://sakthipriyan.com/building-wealth/blogs/state-of-the-1-portfolio-returns-allocation-rebalancing-december-2026/)"
  - "[State of the 1 Portfolio (November 2026)](https://sakthipriyan.com/building-wealth/blogs/state-of-the-1-portfolio-returns-allocation-rebalancing-november-2026/)"
  - "[State of the 1 Portfolio — Definitions](https://sakthipriyan.com/building-wealth/state-of-the-1-portfolio-definitions/)"
  - "[Perpetual rebalancing](https://sakthipriyan.com/building-wealth/tags/perpetual-rebalancing/)"
  - "[RealValue Family SIP Allocator](https://sakthipriyan.com/building-wealth/tools/realvalue-family-sip-allocator/)"
---

<!-- camera: on, full, on -->
<!-- logo: url -->

<h2 class="title-scramble">State of the 1 Portfolio — Dec 2026</h2>
<h4 class="subtitle-fade2" style="color: var(--r-heading-color, var(--text))" data-gsap='{"from": {"opacity": 0, "y": 30}, "duration": 1, "delay": 2}'>📊 5 December 2026</h4>
<br/>
<h4 class="subtitle-fade" data-gsap='{"from": {"opacity": 0, "y": 30}, "duration": 1, "delay": 2.5}'>Returns, allocation and this month's rebalancing</h4>
<br/>
<p data-gsap='{"from": {"opacity": 0, "y": 20}, "duration": 1, "delay": 3}'  style="font-size:0.8em;"><img src="/img/logo/building-wealth-icon.svg" alt="" style="height:1.1em;width:1.1em;vertical-align:-0.2em;margin:0 0.3em 0 0;border:0;box-shadow:none;background:none;display:inline;"><a href="https://sakthipriyan.com/building-wealth/">sakthipriyan.com/building-wealth</a></p>

---

### Disclaimer
<!-- camera: off, on -->

|                    |                                                             |
|--------------------|-------------------------------------------------------------|
| **Personal Fit**   | Based on my experience & comfort                     |
| **Purpose**        | Educational — not financial advice                    |
| **Risk**           | Investing involves market and currency risk                     |
| **Returns**        | All figures in INR, currency movement included                     |
| **Responsibility** | Make decisions aligned with your goals                     |

---

### 📸 Snapshot

<p style="font-size:0.6em;opacity:0.8;">Nov&nbsp;30 EOD · Global multi-asset passive: <a href="/building-wealth/books/the-global-indian-investor/02-three-paths-to-global-investing/">Indian mutual funds</a> + <a href="/building-wealth/books/the-global-indian-investor/06-what-to-buy-irish-etfs/">Irish ETFs</a></p>

<div style="display:flex;gap:16px;justify-content:center;flex-wrap:wrap;margin:14px 0;"><div style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">XIRR</div><div style="font-size:1.35em;font-weight:700;color:#22c55e;line-height:1.2;">14.60% ▲</div><div style="font-size:0.5em;opacity:0.75;">was 14.43%</div></div><div style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">Total drift</div><div style="font-size:1.35em;font-weight:700;color:#ef4444;line-height:1.2;">4.85% ▲</div><div style="font-size:0.5em;opacity:0.75;">was 1.97%</div></div><div style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">New investment</div><div style="font-size:1.35em;font-weight:700;color:#22c55e;line-height:1.2;">1.57% ▲</div><div style="font-size:0.5em;opacity:0.75;">was 1.39%</div></div></div>

<div style="display:flex;gap:16px;justify-content:center;flex-wrap:wrap;margin:14px 0;"><div style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">Equity</div><div style="font-size:1.35em;font-weight:700;color:#22c55e;line-height:1.2;">85.20% ▲</div><div style="font-size:0.5em;opacity:0.75;">target 85% · was 83.80%</div></div><div style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">India</div><div style="font-size:1.35em;font-weight:700;color:#ef4444;line-height:1.2;">48.98% ▲</div><div style="font-size:0.5em;opacity:0.75;">target 45% · was 44.21%</div></div><div style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">US</div><div style="font-size:1.35em;font-weight:700;color:#ef4444;line-height:1.2;">36.22% ▼</div><div style="font-size:0.5em;opacity:0.75;">target 40% · was 39.59%</div></div></div>

<p class="fragment fade-up"><strong>Nasdaq 100</strong> −0.41% → <strong style="color:#ef4444">−3.78%</strong> · <strong>Nifty 50</strong> +0.77% → <strong style="color:#ef4444">+3.16%</strong></p>

---

### 📈 Performance
<!-- camera: on, off, on -->

<div id="st1p-dec-performance" class="echarts-container" data-chart='{
 "title": [
  {
   "text": "1 Portfolio Performance",
   "left": "center",
   "top": 0,
   "textStyle": {
    "color": "#888",
    "fontSize": 16,
    "fontWeight": 600
   }
  },
  {
   "text": "Market Value",
   "left": "center",
   "top": "37%",
   "textStyle": {
    "fontSize": 15,
    "fontWeight": 600,
    "color": "#888"
   }
  },
  {
   "text": "Growth Share",
   "left": "center",
   "top": "57%",
   "textStyle": {
    "fontSize": 15,
    "fontWeight": 600,
    "color": "#888"
   }
  }
 ],
 "tooltip": {
  "trigger": "item"
 },
 "color": [
  "#2563EB",
  "#F97316",
  "#F59E0B",
  "#10B981",
  "#047857",
  "#64748B",
  "#D4AF37"
 ],
 "legend": {
  "bottom": 0,
  "left": "center",
  "orient": "horizontal",
  "data": [
   "Nasdaq 100",
   "Nifty 50",
   "Next 50",
   "Midcap 150",
   "Smallcap 250",
   "Debt",
   "Gold"
  ],
  "textStyle": {
   "color": "#888"
  }
 },
 "series": [
  {
   "name": "Growth Contribution",
   "type": "pie",
   "radius": [
    "36%",
    "58%"
   ],
   "center": [
    "50%",
    "52%"
   ],
   "startAngle": 180,
   "clockwise": false,
   "label": {
    "show": true,
    "position": "outside",
    "formatter": "{b} ({c}%)",
    "color": "#888"
   },
   "data": [
    {
     "name": "Nasdaq 100",
     "value": 46.58
    },
    {
     "name": "Nifty 50",
     "value": 16.91
    },
    {
     "name": "Next 50",
     "value": 5.91
    },
    {
     "name": "Midcap 150",
     "value": 4.74
    },
    {
     "name": "Smallcap 250",
     "value": 3.44
    },
    {
     "name": "Debt",
     "value": 4.52
    },
    {
     "name": "Gold",
     "value": 17.91
    },
    {
     "name": "__placeholder__",
     "value": 100.01,
     "itemStyle": {
      "color": "transparent"
     },
     "label": {
      "show": false
     },
     "tooltip": {
      "show": false
     },
     "labelLine": {
      "show": false
     }
    }
   ]
  },
  {
   "name": "Market Value Allocation",
   "type": "pie",
   "radius": [
    "36%",
    "58%"
   ],
   "center": [
    "50%",
    "48%"
   ],
   "startAngle": 180,
   "clockwise": true,
   "label": {
    "show": true,
    "position": "outside",
    "formatter": "{b} ({c}%)",
    "color": "#888"
   },
   "data": [
    {
     "name": "Nasdaq 100",
     "value": 36.22
    },
    {
     "name": "Nifty 50",
     "value": 23.16
    },
    {
     "name": "Next 50",
     "value": 10.44
    },
    {
     "name": "Midcap 150",
     "value": 10.46
    },
    {
     "name": "Smallcap 250",
     "value": 4.92
    },
    {
     "name": "Debt",
     "value": 5.79
    },
    {
     "name": "Gold",
     "value": 9.01
    },
    {
     "name": "__placeholder__",
     "value": 100.0,
     "itemStyle": {
      "color": "transparent"
     },
     "label": {
      "show": false
     },
     "tooltip": {
      "show": false
     },
     "labelLine": {
      "show": false
     }
    }
   ]
  }
 ]
}'></div>

--

### 📈 Performance / Drift

<div id="st1p-dec-drift" class="echarts-container" data-chart='{
 "title": {
  "text": "1 Portfolio Drift",
  "left": "center",
  "top": 0,
  "textStyle": {
   "color": "#888",
   "fontSize": 16,
   "fontWeight": 600
  }
 },
 "tooltip": {
  "trigger": "axis",
  "axisPointer": {
   "type": "shadow"
  }
 },
 "grid": {
  "left": "15%",
  "right": "15%",
  "bottom": "10%",
  "top": "16%",
  "containLabel": true
 },
 "xAxis": {
  "type": "value",
  "name": "Drift %",
  "nameLocation": "middle",
  "nameGap": 30,
  "nameTextStyle": {
   "color": "#888"
  },
  "axisLabel": {
   "color": "#888"
  },
  "splitLine": {
   "lineStyle": {
    "color": "#666"
   }
  }
 },
 "yAxis": {
  "type": "category",
  "data": [
   "Gold",
   "Debt",
   "Smallcap 250",
   "Midcap 150",
   "Next 50",
   "Nifty 50",
   "Nasdaq 100"
  ],
  "axisLabel": {
   "color": "#888"
  }
 },
 "series": [
  {
   "name": "Drift",
   "type": "bar",
   "label": {
    "show": true,
    "formatter": "{c}%",
    "color": "#888"
   },
   "data": [
    {
     "value": -0.99,
     "itemStyle": {
      "color": "#D4AF37"
     },
     "label": {
      "position": "right"
     }
    },
    {
     "value": 0.79,
     "itemStyle": {
      "color": "#64748B"
     },
     "label": {
      "position": "left"
     }
    },
    {
     "value": -0.08,
     "itemStyle": {
      "color": "#047857"
     },
     "label": {
      "position": "right"
     }
    },
    {
     "value": 0.46,
     "itemStyle": {
      "color": "#10B981"
     },
     "label": {
      "position": "left"
     }
    },
    {
     "value": 0.44,
     "itemStyle": {
      "color": "#F59E0B"
     },
     "label": {
      "position": "left"
     }
    },
    {
     "value": 3.16,
     "itemStyle": {
      "color": "#F97316"
     },
     "label": {
      "position": "left"
     }
    },
    {
     "value": -3.78,
     "itemStyle": {
      "color": "#2563EB"
     },
     "label": {
      "position": "right"
     }
    }
   ]
  }
 ]
}'></div>

--

### 📈 Performance / XIRR

<div id="st1p-dec-xirr" class="echarts-container" data-chart='{
 "title": {
  "text": "XIRR by Asset Class",
  "left": "center",
  "textStyle": {
   "color": "#888"
  }
 },
 "tooltip": {
  "trigger": "axis",
  "axisPointer": {
   "type": "shadow"
  }
 },
 "legend": {
  "bottom": 0,
  "textStyle": {
   "color": "#888"
  },
  "data": [
   "Oct 30",
   "Nov 30"
  ]
 },
 "grid": {
  "left": "3%",
  "right": "8%",
  "bottom": "12%",
  "containLabel": true
 },
 "xAxis": {
  "type": "value",
  "axisLabel": {
   "formatter": "{value}%",
   "color": "#888"
  },
  "splitLine": {
   "lineStyle": {
    "color": "#666"
   }
  }
 },
 "yAxis": {
  "type": "category",
  "data": [
   "Gold",
   "Debt",
   "Smallcap 250",
   "Midcap 150",
   "Next 50",
   "Nifty 50",
   "Nasdaq 100"
  ],
  "axisLabel": {
   "color": "#888"
  }
 },
 "series": [
  {
   "name": "Oct 30",
   "type": "bar",
   "itemStyle": {
    "color": "#64748B"
   },
   "label": {
    "show": true,
    "position": "right",
    "formatter": "{c}%",
    "color": "#888",
    "fontSize": 11
   },
   "data": [
    "29.10",
    "6.61",
    "14.22",
    "1.37",
    "5.73",
    "1.82",
    "27.95"
   ]
  },
  {
   "name": "Nov 30",
   "type": "bar",
   "itemStyle": {
    "color": "#f5c542"
   },
   "label": {
    "show": true,
    "position": "right",
    "formatter": "{c}%",
    "color": "#888",
    "fontSize": 11
   },
   "data": [
    "22.78",
    "6.86",
    "23.01",
    "14.23",
    "18.15",
    "8.48",
    "21.83"
   ]
  }
 ]
}'></div>

<div style="display:flex;gap:16px;justify-content:center;flex-wrap:wrap;margin:14px 0;"><div class="fragment fade-up" style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">Nasdaq 100 + Gold</div><div style="font-size:1.35em;font-weight:700;color:var(--text);line-height:1.2;">45.23%</div><div style="font-size:0.5em;opacity:0.75;">of the portfolio</div></div><div class="fragment fade-up" style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">…of the gains</div><div style="font-size:1.35em;font-weight:700;color:var(--text);line-height:1.2;">64.49%</div><div style="font-size:0.5em;opacity:0.75;">was 87.97%</div></div><div class="fragment fade-up" style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">Gold drift</div><div style="font-size:1.35em;font-weight:700;color:#ef4444;line-height:1.2;">−0.99%</div><div style="font-size:0.5em;opacity:0.75;">underweight for the first time</div></div></div>

---

### 🎯 Monthly Investment

<p style="font-size:0.6em;opacity:0.8;">Using <a href="/building-wealth/tags/perpetual-rebalancing/">perpetual rebalancing</a></p>

<div style="display:flex;gap:16px;justify-content:center;flex-wrap:wrap;margin:14px 0;"><div style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">Top-up</div><div style="font-size:1.35em;font-weight:700;color:var(--text);line-height:1.2;">1.57%</div><div style="font-size:0.5em;opacity:0.75;">of the portfolio</div></div><div class="fragment fade-up" style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">Goes to</div><div style="font-size:1.35em;font-weight:700;color:#22c55e;line-height:1.2;">100%</div><div style="font-size:0.5em;opacity:0.75;">Nasdaq 100, a first</div></div><div class="fragment fade-up" style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">Total drift</div><div style="font-size:1.35em;font-weight:700;color:#22c55e;line-height:1.2;">4.85% → 4.08%</div><div style="font-size:0.5em;opacity:0.75;">−0.77%</div></div></div>

<div style="display:flex;gap:16px;justify-content:center;flex-wrap:wrap;margin:14px 0;"><div class="fragment fade-up" style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">Water level</div><div style="font-size:1.35em;font-weight:700;color:var(--text);line-height:1.2;">−2.80%</div><div style="font-size:0.5em;opacity:0.75;">Nasdaq 100 alone</div></div><div class="fragment fade-up" style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">Gold</div><div style="font-size:1.35em;font-weight:700;color:#ef4444;line-height:1.2;">−0.99% → −1.12%</div><div style="font-size:0.5em;opacity:0.75;">waits</div></div><div class="fragment fade-up" style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">Nifty 50</div><div style="font-size:1.35em;font-weight:700;color:#22c55e;line-height:1.2;">+3.16% → +2.80%</div><div style="font-size:0.5em;opacity:0.75;">diluted</div></div></div>

--

### 🎯 Monthly Investment / Drift Correction
<!-- camera: on, off, on -->

<div id="st1p-dec-correction" class="echarts-container" data-chart='{
 "title": {
  "text": "Drift Correction aka Monthly Investment",
  "left": "center",
  "textStyle": {
   "color": "#888"
  }
 },
 "tooltip": {
  "trigger": "axis",
  "axisPointer": {
   "type": "shadow"
  }
 },
 "legend": {
  "data": [
   "Pre Drift",
   "Post Drift",
   "Improvement",
   "Improvement (Evaporated)",
   "Worsening",
   "New Water Level"
  ],
  "bottom": 0,
  "textStyle": {
   "color": "#888"
  }
 },
 "grid": {
  "left": "3%",
  "right": "4%",
  "bottom": "15%",
  "containLabel": true
 },
 "xAxis": {
  "type": "category",
  "data": [
   "Nasdaq 100",
   "Nifty 50",
   "Next 50",
   "Midcap 150",
   "Smallcap 250",
   "Debt",
   "Gold"
  ],
  "axisLabel": {
   "interval": 0,
   "rotate": 30,
   "color": "#888"
  }
 },
 "yAxis": {
  "type": "value",
  "name": "Drift (%)",
  "min": -4.0,
  "max": 4.0,
  "axisLabel": {
   "formatter": "{value}%",
   "color": "#888"
  },
  "nameTextStyle": {
   "color": "#888"
  },
  "splitLine": {
   "lineStyle": {
    "color": "#666"
   }
  }
 },
 "series": [
  {
   "name": "Pre Drift",
   "type": "bar",
   "data": [],
   "itemStyle": {
    "color": "#3b82f6"
   }
  },
  {
   "name": "Post Drift",
   "type": "bar",
   "data": [],
   "itemStyle": {
    "color": "#1e40af"
   }
  },
  {
   "name": "Improvement",
   "type": "bar",
   "data": [],
   "itemStyle": {
    "color": "#22c55e"
   }
  },
  {
   "name": "Improvement (Evaporated)",
   "type": "bar",
   "data": [],
   "itemStyle": {
    "color": "#22c55e",
    "opacity": 0.4,
    "decal": {
     "symbol": "rect",
     "color": "rgba(0,0,0,0.2)",
     "dashArrayX": [
      1,
      0
     ],
     "dashArrayY": [
      2,
      4
     ],
     "rotation": 0.785
    }
   }
  },
  {
   "name": "Worsening",
   "type": "bar",
   "data": [],
   "itemStyle": {
    "color": "#ef4444",
    "opacity": 0.4,
    "decal": {
     "symbol": "rect",
     "color": "rgba(0,0,0,0.2)",
     "dashArrayX": [
      1,
      0
     ],
     "dashArrayY": [
      2,
      4
     ],
     "rotation": 0.785
    }
   }
  },
  {
   "name": "New Water Level",
   "type": "line",
   "data": [],
   "itemStyle": {
    "color": "#1e40af"
   },
   "lineStyle": {
    "type": "dashed",
    "color": "#1e40af",
    "width": 2
   },
   "markLine": {
    "symbol": "none",
    "silent": true,
    "label": {
     "show": false
    },
    "lineStyle": {
     "type": "dashed",
     "color": "#1e40af",
     "width": 2
    },
    "data": [
     {
      "yAxis": -2.8
     }
    ]
   }
  },
  {
   "name": "Empty",
   "type": "bar",
   "barWidth": "70%",
   "stack": "main",
   "data": [
    -2.8,
    0,
    0,
    0,
    -0.08,
    0,
    -0.99
   ],
   "itemStyle": {
    "color": "transparent"
   },
   "tooltip": {
    "show": false
   }
  },
  {
   "name": "Neg Delta",
   "type": "bar",
   "barWidth": "70%",
   "stack": "main",
   "data": [
    {
     "value": -0.98,
     "itemStyle": {
      "color": "#22c55e"
     }
    },
    0,
    0,
    0,
    {
     "value": -0.08,
     "itemStyle": {
      "color": "#ef4444",
      "opacity": 0.4,
      "decal": {
       "symbol": "rect",
       "color": "rgba(0,0,0,0.2)",
       "dashArrayX": [
        1,
        0
       ],
       "dashArrayY": [
        2,
        4
       ],
       "rotation": 0.785
      }
     }
    },
    0,
    {
     "value": -0.13,
     "itemStyle": {
      "color": "#ef4444",
      "opacity": 0.4,
      "decal": {
       "symbol": "rect",
       "color": "rgba(0,0,0,0.2)",
       "dashArrayX": [
        1,
        0
       ],
       "dashArrayY": [
        2,
        4
       ],
       "rotation": 0.785
      }
     }
    }
   ],
   "tooltip": {
    "show": false
   }
  },
  {
   "name": "Neg Base",
   "type": "bar",
   "barWidth": "70%",
   "stack": "main",
   "data": [
    {
     "value": -0.22,
     "itemStyle": {
      "color": "#3b82f6"
     }
    },
    {
     "value": -4.0,
     "itemStyle": {
      "color": "#1e40af"
     }
    },
    {
     "value": -4.0,
     "itemStyle": {
      "color": "#1e40af"
     }
    },
    {
     "value": -4.0,
     "itemStyle": {
      "color": "#1e40af"
     }
    },
    {
     "value": -3.84,
     "itemStyle": {
      "color": "#1e40af"
     }
    },
    {
     "value": -4.0,
     "itemStyle": {
      "color": "#1e40af"
     }
    },
    {
     "value": -2.88,
     "itemStyle": {
      "color": "#1e40af"
     }
    }
   ],
   "tooltip": {
    "show": false
   }
  },
  {
   "name": "Pos Base",
   "type": "bar",
   "barWidth": "70%",
   "stack": "main",
   "data": [
    0,
    {
     "value": 2.8,
     "itemStyle": {
      "color": "#1e40af"
     }
    },
    {
     "value": 0.28,
     "itemStyle": {
      "color": "#1e40af"
     }
    },
    {
     "value": 0.3,
     "itemStyle": {
      "color": "#1e40af"
     }
    },
    0,
    {
     "value": 0.7,
     "itemStyle": {
      "color": "#1e40af"
     }
    },
    0
   ],
   "tooltip": {
    "show": false
   }
  },
  {
   "name": "Pos Delta",
   "type": "bar",
   "barWidth": "70%",
   "stack": "main",
   "data": [
    0,
    {
     "value": 0.36,
     "itemStyle": {
      "color": "#22c55e",
      "opacity": 0.4,
      "decal": {
       "symbol": "rect",
       "color": "rgba(0,0,0,0.2)",
       "dashArrayX": [
        1,
        0
       ],
       "dashArrayY": [
        2,
        4
       ],
       "rotation": 0.785
      }
     }
    },
    {
     "value": 0.16,
     "itemStyle": {
      "color": "#22c55e",
      "opacity": 0.4,
      "decal": {
       "symbol": "rect",
       "color": "rgba(0,0,0,0.2)",
       "dashArrayX": [
        1,
        0
       ],
       "dashArrayY": [
        2,
        4
       ],
       "rotation": 0.785
      }
     }
    },
    {
     "value": 0.16,
     "itemStyle": {
      "color": "#22c55e",
      "opacity": 0.4,
      "decal": {
       "symbol": "rect",
       "color": "rgba(0,0,0,0.2)",
       "dashArrayX": [
        1,
        0
       ],
       "dashArrayY": [
        2,
        4
       ],
       "rotation": 0.785
      }
     }
    },
    0,
    {
     "value": 0.09,
     "itemStyle": {
      "color": "#22c55e",
      "opacity": 0.4,
      "decal": {
       "symbol": "rect",
       "color": "rgba(0,0,0,0.2)",
       "dashArrayX": [
        1,
        0
       ],
       "dashArrayY": [
        2,
        4
       ],
       "rotation": 0.785
      }
     }
    },
    0
   ],
   "tooltip": {
    "show": false
   }
  },
  {
   "name": "Pre Drift",
   "type": "line",
   "data": [
    -3.78,
    3.16,
    0.44,
    0.46,
    -0.08,
    0.79,
    -0.99
   ],
   "itemStyle": {
    "color": "#3b82f6"
   },
   "lineStyle": {
    "opacity": 0
   },
   "symbol": "none"
  },
  {
   "name": "Post Drift",
   "type": "line",
   "data": [
    -2.8,
    2.8,
    0.28,
    0.3,
    -0.16,
    0.7,
    -1.12
   ],
   "itemStyle": {
    "color": "#1e40af"
   },
   "lineStyle": {
    "opacity": 0
   },
   "symbol": "none"
  },
  {
   "name": "Improvement",
   "type": "line",
   "data": [
    0.98,
    "-",
    "-",
    "-",
    "-",
    "-",
    "-"
   ],
   "itemStyle": {
    "color": "#22c55e"
   },
   "lineStyle": {
    "opacity": 0
   },
   "symbol": "none"
  },
  {
   "name": "Worsening",
   "type": "line",
   "data": [
    "-",
    "-",
    "-",
    "-",
    0.08,
    "-",
    0.13
   ],
   "itemStyle": {
    "color": "#ef4444"
   },
   "lineStyle": {
    "opacity": 0
   },
   "symbol": "none"
  }
 ]
}'></div>

---

### 🔁 Drift Correction History
<!-- camera: on, off, on -->

<div id="st1p-dec-history" class="echarts-container" data-chart='{
 "title": {
  "text": "Historical Capital Allocation & Total Post Drift",
  "left": "center",
  "textStyle": {
   "color": "#888"
  }
 },
 "tooltip": {
  "trigger": "axis",
  "axisPointer": {
   "type": "shadow"
  }
 },
 "legend": {
  "bottom": 0,
  "textStyle": {
   "color": "#888"
  },
  "data": [
   "Nasdaq 100",
   "Nifty 50",
   "Next 50",
   "Midcap 150",
   "Smallcap 250",
   "Debt",
   "Gold",
   "Total Post Drift"
  ]
 },
 "grid": {
  "left": "3%",
  "right": "4%",
  "bottom": "15%",
  "containLabel": true
 },
 "xAxis": {
  "type": "category",
  "axisLabel": {
   "color": "#888"
  },
  "data": [
   "Apr 26",
   "May 26",
   "Jun 26",
   "Jul 26",
   "Aug 26",
   "Sep 26",
   "Oct 26",
   "Nov 26",
   "Dec 26"
  ]
 },
 "yAxis": [
  {
   "type": "value",
   "name": "Allocation %",
   "max": 100,
   "nameTextStyle": {
    "color": "#888"
   },
   "axisLabel": {
    "formatter": "{value}%",
    "color": "#888"
   },
   "splitLine": {
    "lineStyle": {
     "color": "#666"
    }
   }
  },
  {
   "type": "value",
   "name": "Total Drift %",
   "nameTextStyle": {
    "color": "#888"
   },
   "axisLabel": {
    "formatter": "{value}%",
    "color": "#888"
   },
   "splitLine": {
    "show": false
   }
  }
 ],
 "color": [
  "#2563EB",
  "#F97316",
  "#F59E0B",
  "#10B981",
  "#047857",
  "#64748B",
  "#D4AF37",
  "#E11D48"
 ],
 "series": [
  {
   "name": "Nasdaq 100",
   "type": "bar",
   "stack": "total",
   "data": [
    65.0,
    53.79,
    12.44,
    59.01,
    85.02,
    46.25,
    0.0,
    42.78,
    100.0
   ]
  },
  {
   "name": "Nifty 50",
   "type": "bar",
   "stack": "total",
   "data": [
    10.71,
    25.76,
    77.44,
    8.31,
    4.87,
    40.53,
    54.96,
    0.0,
    0.0
   ]
  },
  {
   "name": "Next 50",
   "type": "bar",
   "stack": "total",
   "data": [
    10.71,
    9.09,
    6.59,
    16.34,
    0.0,
    9.3,
    19.84,
    16.53,
    0.0
   ]
  },
  {
   "name": "Midcap 150",
   "type": "bar",
   "stack": "total",
   "data": [
    9.29,
    9.09,
    3.54,
    16.34,
    10.11,
    3.92,
    25.2,
    22.41,
    0.0
   ]
  },
  {
   "name": "Smallcap 250",
   "type": "bar",
   "stack": "total",
   "data": [
    4.29,
    2.27,
    0.0,
    0.0,
    0.0,
    0.0,
    0.0,
    18.27,
    0.0
   ]
  },
  {
   "name": "Debt",
   "type": "bar",
   "stack": "total",
   "data": [
    0.0,
    0.0,
    0.0,
    0.0,
    0.0,
    0.0,
    0.0,
    0.0,
    0.0
   ]
  },
  {
   "name": "Gold",
   "type": "bar",
   "stack": "total",
   "data": [
    0.0,
    0.0,
    0.0,
    0.0,
    0.0,
    0.0,
    0.0,
    0.0,
    0.0
   ]
  },
  {
   "name": "Total Post Drift",
   "type": "line",
   "yAxisIndex": 1,
   "lineStyle": {
    "width": 3
   },
   "data": [
    4.89,
    3.67,
    2.76,
    1.6,
    1.68,
    1.9,
    2.27,
    1.47,
    4.08
   ]
  }
 ]
}'></div>

<p class="fragment fade-up">Not forecasts: the <strong><a href="/building-wealth/tools/realvalue-family-sip-allocator/">mechanical output</a></strong> of the rebalancing algorithm, month after month.</p>

---

### 🌍 Two Legs to Nasdaq 100

<div id="st1p-dec-legs" class="echarts-container" data-chart='{
 "title": {
  "text": "Book to ETF bought (minutes)",
  "left": "center",
  "textStyle": {
   "color": "#888"
  }
 },
 "tooltip": {
  "trigger": "axis",
  "axisPointer": {
   "type": "shadow"
  }
 },
 "legend": {
  "bottom": 0,
  "textStyle": {
   "color": "#888"
  },
  "data": [
   "Book → initiated",
   "Bank processing",
   "Landing in IBKR",
   "Buying the ETF"
  ]
 },
 "grid": {
  "left": "3%",
  "right": "10%",
  "bottom": "14%",
  "containLabel": true
 },
 "xAxis": {
  "type": "value",
  "name": "min",
  "axisLabel": {
   "color": "#888"
  },
  "nameTextStyle": {
   "color": "#888"
  },
  "splitLine": {
   "lineStyle": {
    "color": "#666"
   }
  }
 },
 "yAxis": {
  "type": "category",
  "data": [
   "AU · Dec 4",
   "ICICI · Dec 1"
  ],
  "axisLabel": {
   "color": "#888"
  }
 },
 "series": [
  {
   "name": "Book → initiated",
   "type": "bar",
   "stack": "t",
   "itemStyle": {
    "color": "#64748B"
   },
   "data": [
    4,
    7
   ]
  },
  {
   "name": "Bank processing",
   "type": "bar",
   "stack": "t",
   "itemStyle": {
    "color": "#2563EB"
   },
   "data": [
    55,
    310
   ]
  },
  {
   "name": "Landing in IBKR",
   "type": "bar",
   "stack": "t",
   "itemStyle": {
    "color": "#10B981"
   },
   "data": [
    34,
    11
   ]
  },
  {
   "name": "Buying the ETF",
   "type": "bar",
   "stack": "t",
   "itemStyle": {
    "color": "#f5c542"
   },
   "data": [
    {
     "value": 53,
     "label": {
      "formatter": "2h 26m"
     }
    },
    {
     "value": 58,
     "label": {
      "formatter": "6h 26m"
     }
    }
   ],
   "label": {
    "show": true,
    "position": "right",
    "color": "#888",
    "formatter": "{b}"
   }
  }
 ]
}'></div>

<p class="fragment fade-up" style="font-size:0.65em;">Leg 1 hit the <strong>Bharat Connect Forex single-transaction limit</strong>. I kept the <a href="/building-wealth/blogs/state-of-the-1-portfolio-returns-allocation-rebalancing-october-2026/#shifting-the-investment-calendar">first working day</a> and sent the rest through AU.</p>

--

### 🌍 Two Legs / Costs

<div id="st1p-dec-costs" class="echarts-container" data-chart='{
 "title": {
  "text": "One-time cost by day",
  "left": "center",
  "textStyle": {
   "color": "#888"
  }
 },
 "tooltip": {
  "trigger": "axis",
  "axisPointer": {
   "type": "shadow"
  }
 },
 "legend": {
  "bottom": 0,
  "textStyle": {
   "color": "#888"
  },
  "data": [
   "Remittance",
   "IBKR commission"
  ]
 },
 "grid": {
  "left": "3%",
  "right": "4%",
  "bottom": "14%",
  "containLabel": true
 },
 "xAxis": {
  "type": "category",
  "data": [
   "Dec 1 · ICICI",
   "Dec 4 · AU"
  ],
  "axisLabel": {
   "color": "#888"
  }
 },
 "yAxis": {
  "type": "value",
  "axisLabel": {
   "formatter": "{value}%",
   "color": "#888"
  },
  "splitLine": {
   "lineStyle": {
    "color": "#666"
   }
  }
 },
 "series": [
  {
   "name": "Remittance",
   "type": "bar",
   "stack": "c",
   "barWidth": "40%",
   "itemStyle": {
    "color": "#2563EB"
   },
   "label": {
    "show": true,
    "formatter": "{c}%",
    "color": "#fff"
   },
   "data": [
    0.56,
    0.38
   ]
  },
  {
   "name": "IBKR commission",
   "type": "bar",
   "stack": "c",
   "itemStyle": {
    "color": "#f5c542"
   },
   "label": {
    "show": true,
    "position": "top",
    "color": "#888",
    "formatter": "{b}"
   },
   "data": [
    {
     "value": 0.1,
     "label": {
      "formatter": "0.66% total"
     }
    },
    {
     "value": 0.47,
     "label": {
      "formatter": "0.85% total"
     }
    }
   ]
  }
 ]
}'></div>

<p class="fragment fade-up" style="font-size:0.65em;">Overall <strong>0.67%</strong> one-time, against a <strong>0.39%</strong> yearly TER gap: <a href="/building-wealth/blogs/how-to-invest-in-nasdaq-100-from-india-mutual-funds-etfs-and-ibkr-guide/">ANAU</a> covers it in <strong>under two years</strong>.</p>

--

### 🌍 Two Legs / Moving Beyond FX Retail

<div style="display:flex;gap:16px;justify-content:center;flex-wrap:wrap;margin:14px 0;"><div style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">ICICI · FX Retail</div><div style="font-size:1.35em;font-weight:700;color:var(--text);line-height:1.2;">92.30 → 92.50</div><div style="font-size:0.5em;opacity:0.75;">live trade price → final</div></div><div style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">AU · direct</div><div style="font-size:1.35em;font-weight:700;color:var(--text);line-height:1.2;">92.92 → 93.11</div><div style="font-size:0.5em;opacity:0.75;">live market → AU's rate</div></div></div>

<div style="display:flex;gap:16px;justify-content:center;flex-wrap:wrap;margin:14px 0;"><div class="fragment fade-up" style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">AU interface</div><div style="font-size:1.35em;font-weight:700;color:#22c55e;line-height:1.2;">Clean</div><div style="font-size:0.5em;opacity:0.75;">simple, fully functional</div></div><div class="fragment fade-up" style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">AU processing fee</div><div style="font-size:1.35em;font-weight:700;color:var(--text);line-height:1.2;">₹0</div><div style="font-size:0.5em;opacity:0.75;">but ~0.20% in the rate</div></div><div class="fragment fade-up" style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">FX Retail at AU</div><div style="font-size:1.35em;font-weight:700;color:#ef4444;line-height:1.2;">None</div><div style="font-size:0.5em;opacity:0.75;">not in app or net banking</div></div></div>

<p class="fragment fade-up"><strong>How long will AU keep "Zero Markup &amp; Zero Charges"?</strong></p>

---

### 💭 Reflections

<div style="display:flex;gap:16px;flex-wrap:wrap;justify-content:center;"><div class="fragment fade-up" style="flex:1;min-width:200px;border:1px solid var(--accent);border-radius:14px;padding:16px;text-align:left;"><div style="font-size:1.4em;">👨‍👩‍👧</div><div style="font-weight:700;margin:6px 0;">Cashflows swapped</div><div style="font-size:0.6em;opacity:0.85;">My spouse's salary now runs the house, so more of mine can go international</div></div><div class="fragment fade-up" style="flex:1;min-width:200px;border:1px solid var(--accent);border-radius:14px;padding:16px;text-align:left;"><div style="font-size:1.4em;">🧾</div><div style="font-weight:700;margin:6px 0;"><a href="/building-wealth/blogs/state-of-the-1-portfolio-returns-allocation-rebalancing-december-2026/#cashflow-drag">20% cashflow drag</a></div><div style="font-size:0.6em;opacity:0.85;">TCS on every rupee sent, recovered via <a href="/building-wealth/books/the-global-indian-investor/05-tcs-opportunity-cost/#the-new-mechanism-adjusting-tcs-via-form-122">Form 122</a></div></div><div class="fragment fade-up" style="flex:1;min-width:200px;border:1px solid var(--accent);border-radius:14px;padding:16px;text-align:left;"><div style="font-size:1.4em;">🥇</div><div style="font-weight:700;margin:6px 0;">Gold still waits</div><div style="font-size:0.6em;opacity:0.85;">Underweight, but Nasdaq 100’s deeper gap takes everything first</div></div></div>

--

### 💭 Reflections / Building in Public

<div style="display:flex;gap:16px;flex-wrap:wrap;justify-content:center;"><div class="fragment fade-up" style="flex:1;min-width:200px;border:1px solid var(--accent);border-radius:14px;padding:16px;text-align:left;"><div style="font-size:1.4em;">⚙️</div><div style="font-weight:700;margin:6px 0;"><a href="https://labs.xfina.dev/portfolio-engine/">Portfolio Engine</a></div><div style="font-size:0.6em;opacity:0.85;">Runs on real data, on a branch for now</div></div><div class="fragment fade-up" style="flex:1;min-width:200px;border:1px solid var(--accent);border-radius:14px;padding:16px;text-align:left;"><div style="font-size:1.4em;">🎨</div><div style="font-weight:700;margin:6px 0;"><a href="/building-wealth/tools/">RealValue tools</a></div><div style="font-size:0.6em;opacity:0.85;">Follow the site theme, light and dark</div></div><div class="fragment fade-up" style="flex:1;min-width:200px;border:1px solid var(--accent);border-radius:14px;padding:16px;text-align:left;"><div style="font-size:1.4em;">🧭</div><div style="font-weight:700;margin:6px 0;"><a href="https://xsteer.in">Xsteer</a></div><div style="font-size:0.6em;opacity:0.85;">Waits until the Portfolio Engine is wrapped up</div></div><div class="fragment fade-up" style="flex:1;min-width:200px;border:1px solid var(--accent);border-radius:14px;padding:16px;text-align:left;"><div style="font-size:1.4em;">🎬</div><div style="font-weight:700;margin:6px 0;">3 new videos</div><div style="font-size:0.6em;opacity:0.85;">The book chapters are stalled</div></div></div>

---

<!-- camera: on, full, on, off -->
<!-- logo: url -->

<div>
<h3 data-gsap='{"from": {"opacity": 0, "y": -50, "scale": 1.5}, "duration": 0.8, "delay": 1.2}'>
<strong>Found this useful? 🙂</strong>
</h3>
</div>

<div style="font-size: 1.3em; margin: 30px 0;">
<p data-gsap='{"from": {"opacity": 0, "x": -100}, "duration": 0.6, "delay": 2}'>📝 Full report: <a href="/building-wealth/blogs/state-of-the-1-portfolio-returns-allocation-rebalancing-december-2026/">State of the 1 Portfolio (December 2026)</a></p>
<p data-gsap='{"from": {"opacity": 0, "scale": 0}, "duration": 0.6, "delay": 2.6, "ease": "back.out(2)"}'>👍 Like · 💬 Comment · 🔄 Share · 📌 Subscribe</p>
</div>

<h3 data-gsap='{"from": {"opacity": 0, "scale": 3, "rotation": 360}, "duration": 1.5, "delay": 3.4, "ease": "elastic.out(1, 0.3)"}'>
<strong>✨ Thank You 🙏</strong>
</h3>

<p data-gsap='{"from": {"opacity": 0, "y": 20}, "duration": 0.8, "delay": 4.4}'  style="font-size:0.9em;"><img src="/img/logo/building-wealth-icon.svg" alt="" style="height:1.1em;width:1.1em;vertical-align:-0.2em;margin:0 0.3em 0 0;border:0;box-shadow:none;background:none;display:inline;"><a href="https://sakthipriyan.com/building-wealth/">sakthipriyan.com/building-wealth</a></p>

---
title: "State of the 1 Portfolio — December 2026"
engine: slidetake
accent: "#f5c542"          # the section's colour, so a recording matches the site
date: "2026-12-06"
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
duration: 14m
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
<h4 class="subtitle-fade" data-gsap='{"from": {"opacity": 0, "y": 30}, "duration": 1, "delay": 2}'>Returns, allocation and this month's rebalancing</h4>
<br/>
<style>.bw-url-logo .lt{display:none !important;} body[data-mode="light"] .bw-url-logo .dk{display:none !important;} body[data-mode="light"] .bw-url-logo .lt{display:inline-block !important;}</style>
<p data-gsap='{"from": {"opacity": 0, "y": 20}, "duration": 1, "delay": 2.5}' class="bw-url-logo" style="margin:0;"><a href="https://sakthipriyan.com/building-wealth/" aria-label="sakthipriyan.com/building-wealth"><img class="dk" src="/img/logo/building-wealth-url-dark.svg" alt="sakthipriyan.com/building-wealth" style="height:2.4em;width:auto;border:0;box-shadow:none;background:none;margin:0;display:inline-block;"><img class="lt" src="/img/logo/building-wealth-url-light.svg" alt="sakthipriyan.com/building-wealth" style="height:2.4em;width:auto;border:0;box-shadow:none;background:none;margin:0;display:inline-block;"></a></p>

---

### Disclaimer
<!-- camera: on, off, on -->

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


---

### 📈 Performance

```echarts
{
 "title": {
  "text": "Invested → Market value → Gains",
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
   "Gold"
  ]
 },
 "grid": {
  "left": "3%",
  "right": "4%",
  "top": "14%",
  "bottom": "16%",
  "containLabel": true
 },
 "xAxis": {
  "type": "value",
  "max": 100,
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
  "inverse": true,
  "data": [
   "Invested",
   "Market value",
   "Gains"
  ],
  "axisLabel": {
   "color": "#888",
   "fontWeight": "bold"
  }
 },
 "series": [
  {
   "name": "Nasdaq 100",
   "type": "bar",
   "stack": "f",
   "barWidth": "55%",
   "itemStyle": {
    "color": "#2563EB"
   },
   "label": {
    "position": "inside",
    "formatter": "{c}%",
    "color": "#fff",
    "fontSize": 11
   },
   "data": [
    {
     "value": "33.49",
     "label": {
      "show": true
     }
    },
    {
     "value": "36.22",
     "label": {
      "show": true
     }
    },
    {
     "value": "46.58",
     "label": {
      "show": true
     }
    }
   ]
  },
  {
   "name": "Nifty 50",
   "type": "bar",
   "stack": "f",
   "barWidth": "55%",
   "itemStyle": {
    "color": "#F97316"
   },
   "label": {
    "position": "inside",
    "formatter": "{c}%",
    "color": "#fff",
    "fontSize": 11
   },
   "data": [
    {
     "value": "24.81",
     "label": {
      "show": true
     }
    },
    {
     "value": "23.16",
     "label": {
      "show": true
     }
    },
    {
     "value": "16.91",
     "label": {
      "show": true
     }
    }
   ]
  },
  {
   "name": "Next 50",
   "type": "bar",
   "stack": "f",
   "barWidth": "55%",
   "itemStyle": {
    "color": "#F59E0B"
   },
   "label": {
    "position": "inside",
    "formatter": "{c}%",
    "color": "#fff",
    "fontSize": 11
   },
   "data": [
    {
     "value": "11.63",
     "label": {
      "show": true
     }
    },
    {
     "value": "10.44",
     "label": {
      "show": true
     }
    },
    {
     "value": "5.91",
     "label": {
      "show": false
     }
    }
   ]
  },
  {
   "name": "Midcap 150",
   "type": "bar",
   "stack": "f",
   "barWidth": "55%",
   "itemStyle": {
    "color": "#10B981"
   },
   "label": {
    "position": "inside",
    "formatter": "{c}%",
    "color": "#fff",
    "fontSize": 11
   },
   "data": [
    {
     "value": "11.96",
     "label": {
      "show": true
     }
    },
    {
     "value": "10.46",
     "label": {
      "show": true
     }
    },
    {
     "value": "4.74",
     "label": {
      "show": false
     }
    }
   ]
  },
  {
   "name": "Smallcap 250",
   "type": "bar",
   "stack": "f",
   "barWidth": "55%",
   "itemStyle": {
    "color": "#047857"
   },
   "label": {
    "position": "inside",
    "formatter": "{c}%",
    "color": "#fff",
    "fontSize": 11
   },
   "data": [
    {
     "value": "5.31",
     "label": {
      "show": false
     }
    },
    {
     "value": "4.92",
     "label": {
      "show": false
     }
    },
    {
     "value": "3.44",
     "label": {
      "show": false
     }
    }
   ]
  },
  {
   "name": "Debt",
   "type": "bar",
   "stack": "f",
   "barWidth": "55%",
   "itemStyle": {
    "color": "#64748B"
   },
   "label": {
    "position": "inside",
    "formatter": "{c}%",
    "color": "#fff",
    "fontSize": 11
   },
   "data": [
    {
     "value": "6.13",
     "label": {
      "show": true
     }
    },
    {
     "value": "5.79",
     "label": {
      "show": false
     }
    },
    {
     "value": "4.52",
     "label": {
      "show": false
     }
    }
   ]
  },
  {
   "name": "Gold",
   "type": "bar",
   "stack": "f",
   "barWidth": "55%",
   "itemStyle": {
    "color": "#D4AF37"
   },
   "label": {
    "position": "inside",
    "formatter": "{c}%",
    "color": "#fff",
    "fontSize": 11
   },
   "data": [
    {
     "value": "6.67",
     "label": {
      "show": true
     }
    },
    {
     "value": "9.01",
     "label": {
      "show": true
     }
    },
    {
     "value": "17.91",
     "label": {
      "show": true
     }
    }
   ]
  }
 ]
}
```

--

### 📈 Performance / Drift

<!-- steps -->

```echarts
{
 "title": {
  "text": "1 Portfolio Drift · Nov after investment",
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
  },
  "min": -4,
  "max": 4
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
     "value": "0.21",
     "itemStyle": {
      "color": "#D4AF37"
     },
     "label": {
      "position": "left"
     }
    },
    {
     "value": "0.77",
     "itemStyle": {
      "color": "#64748B"
     },
     "label": {
      "position": "left"
     }
    },
    {
     "value": "-0.37",
     "itemStyle": {
      "color": "#047857"
     },
     "label": {
      "position": "right"
     }
    },
    {
     "value": "-0.37",
     "itemStyle": {
      "color": "#10B981"
     },
     "label": {
      "position": "right"
     }
    },
    {
     "value": "-0.37",
     "itemStyle": {
      "color": "#F59E0B"
     },
     "label": {
      "position": "right"
     }
    },
    {
     "value": "0.49",
     "itemStyle": {
      "color": "#F97316"
     },
     "label": {
      "position": "left"
     }
    },
    {
     "value": "-0.37",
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
}
```

```echarts
{
 "title": {
  "text": "1 Portfolio Drift · Dec before investment",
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
  },
  "min": -4,
  "max": 4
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
     "value": "-0.99",
     "itemStyle": {
      "color": "#D4AF37"
     },
     "label": {
      "position": "right"
     }
    },
    {
     "value": "0.79",
     "itemStyle": {
      "color": "#64748B"
     },
     "label": {
      "position": "left"
     }
    },
    {
     "value": "-0.08",
     "itemStyle": {
      "color": "#047857"
     },
     "label": {
      "position": "right"
     }
    },
    {
     "value": "0.46",
     "itemStyle": {
      "color": "#10B981"
     },
     "label": {
      "position": "left"
     }
    },
    {
     "value": "0.44",
     "itemStyle": {
      "color": "#F59E0B"
     },
     "label": {
      "position": "left"
     }
    },
    {
     "value": "3.16",
     "itemStyle": {
      "color": "#F97316"
     },
     "label": {
      "position": "left"
     }
    },
    {
     "value": "-3.78",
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
}
```

---

### 🎯 Monthly Investment

<p style="font-size:0.6em;opacity:0.8;">Using <a href="/building-wealth/tags/perpetual-rebalancing/">perpetual rebalancing</a> with the <a href="/building-wealth/state-of-the-1-portfolio-definitions/#how-the-plan-is-made">Forward Water-Filling</a> algorithm</p>

<div style="display:flex;gap:16px;justify-content:center;flex-wrap:wrap;margin:14px 0;"><div style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">Goes to</div><div style="font-size:1.35em;font-weight:700;color:#22c55e;line-height:1.2;">100%</div><div style="font-size:0.5em;opacity:0.75;">Nasdaq 100, a first</div></div><div class="fragment fade-up" style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">Total drift</div><div style="font-size:1.35em;font-weight:700;color:#22c55e;line-height:1.2;">4.85% → 4.08%</div><div style="font-size:0.5em;opacity:0.75;">−0.77%</div></div><div class="fragment fade-up" style="flex:1;min-width:150px;border:1px solid var(--accent);border-radius:14px;padding:14px 10px;text-align:center;"><div style="font-size:0.5em;opacity:0.75;text-transform:uppercase;letter-spacing:0.08em;">Water level</div><div style="font-size:1.35em;font-weight:700;color:var(--text);line-height:1.2;">−2.80%</div><div style="font-size:0.5em;opacity:0.75;">Nasdaq 100 alone</div></div></div>


--

### 🎯 Monthly Investment / Drift Correction
<!-- camera: on, off -->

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
<!-- camera: off, on -->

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
    "0.56",
    "0.38"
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
    "formatter": "{c}%",
    "color": "#111"
   },
   "data": [
    "0.10",
    "0.47"
   ]
  },
  {
   "name": "Total",
   "type": "bar",
   "stack": "c",
   "silent": true,
   "tooltip": {
    "show": false
   },
   "itemStyle": {
    "color": "transparent"
   },
   "label": {
    "show": true,
    "position": "top",
    "color": "#888",
    "fontWeight": "bold"
   },
   "data": [
    {
     "value": 0,
     "label": {
      "formatter": "0.66% total"
     }
    },
    {
     "value": 0,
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


--

### 🌍 Two Legs / The Question
<!-- camera: behind bottom -->

<p style="font-size:0.85em;"><strong>How long will AU keep "Zero Markup &amp; Zero Charges"?</strong></p>

---

### 💭 Reflections
<!-- camera: behind solid -->

<div><div class="fragment fade-up" style="display:flex;gap:12px;align-items:center;border:1px solid var(--accent);border-radius:10px;padding:4px 12px;text-align:left;margin:0 0 8px 0;"><div style="font-size:0.8em;">👨‍👩‍👧</div><div><div style="font-weight:700;font-size:0.55em;">Cashflows swapped</div><div style="font-size:0.4em;opacity:0.85;">My spouse's salary now runs the house, so more of mine can go international</div></div></div><div class="fragment fade-up" style="display:flex;gap:12px;align-items:center;border:1px solid var(--accent);border-radius:10px;padding:4px 12px;text-align:left;margin:0 0 8px 0;"><div style="font-size:0.8em;">🧾</div><div><div style="font-weight:700;font-size:0.55em;"><a href="/building-wealth/blogs/state-of-the-1-portfolio-returns-allocation-rebalancing-december-2026/#cashflow-drag">20% cashflow drag</a></div><div style="font-size:0.4em;opacity:0.85;">TCS on every rupee sent, recovered via <a href="/building-wealth/books/the-global-indian-investor/05-tcs-opportunity-cost/#the-new-mechanism-adjusting-tcs-via-form-122">Form 122</a></div></div></div><div class="fragment fade-up" style="display:flex;gap:12px;align-items:center;border:1px solid var(--accent);border-radius:10px;padding:4px 12px;text-align:left;margin:0 0 8px 0;"><div style="font-size:0.8em;">🥇</div><div><div style="font-weight:700;font-size:0.55em;">Gold still waits</div><div style="font-size:0.4em;opacity:0.85;">Underweight for the first time, but Nasdaq 100’s deeper gap takes everything first</div></div></div></div>

---

### 🛠️ Building in Public

<div style="display:flex;gap:18px;align-items:flex-start;text-align:center;"><div class="fragment fade-up" style="flex:1;min-width:0;"><div style="background:#22c55e;color:#111;border-radius:999px;padding:4px 0;font-weight:800;font-size:0.6em;letter-spacing:0.12em;">DONE</div><div style="border:1px solid var(--accent);border-radius:10px;padding:8px 12px;margin:8px 0;text-align:left;"><div style="font-weight:700;font-size:0.85em;"><a href="/building-wealth/books/the-global-indian-investor/">The Global Indian Investor</a></div><div style="font-size:0.6em;opacity:0.85;">Videos for chapters <a href="/building-wealth/videos/irish-etfs-vs-us-etfs-what-indian-investors-should-buy/">6</a> and <a href="/building-wealth/videos/selecting-the-global-indexes-irish-etfs-for-indian-investors/">7</a></div></div><div style="border:1px solid var(--accent);border-radius:10px;padding:8px 12px;margin:8px 0;text-align:left;"><div style="font-weight:700;font-size:0.85em;"><a href="/building-wealth/videos/fx-retail-via-bharat-connect-private-bank-speed-at-public-bank-rates/">FX Retail video</a></div><div style="font-size:0.6em;opacity:0.85;">Via Bharat Connect, from the deck</div></div><div style="border:1px solid var(--accent);border-radius:10px;padding:8px 12px;margin:8px 0;text-align:left;"><div style="font-weight:700;font-size:0.85em;"><a href="/building-wealth/tools/">RealValue tools</a></div><div style="font-size:0.6em;opacity:0.85;">Follow the site theme, light and dark</div></div><div style="border:1px solid var(--accent);border-radius:10px;padding:8px 12px;margin:8px 0;text-align:left;"><div style="font-weight:700;font-size:0.85em;"><a href="https://slidetake.com">Slidetake</a></div><div style="font-size:0.6em;opacity:0.85;">Several releases, used for these decks and videos</div></div></div><div class="fragment fade-up" style="flex:1;min-width:0;"><div style="background:#f5c542;color:#111;border-radius:999px;padding:4px 0;font-weight:800;font-size:0.6em;letter-spacing:0.12em;">IN PROGRESS</div><div style="border:1px solid var(--accent);border-radius:10px;padding:8px 12px;margin:8px 0;text-align:left;"><div style="font-weight:700;font-size:0.85em;"><a href="/building-wealth/books/the-global-indian-investor/">The Global Indian Investor</a></div><div style="font-size:0.6em;opacity:0.85;">Videos for published chapters</div></div><div style="border:1px solid var(--accent);border-radius:10px;padding:8px 12px;margin:8px 0;text-align:left;"><div style="font-weight:700;font-size:0.85em;"><a href="https://labs.xfina.dev/portfolio-engine/">Portfolio Engine</a></div><div style="font-size:0.6em;opacity:0.85;">Runs on real data with Xfingine, on a branch for now</div></div></div><div class="fragment fade-up" style="flex:1;min-width:0;"><div style="background:#94a3b8;color:#111;border-radius:999px;padding:4px 0;font-weight:800;font-size:0.6em;letter-spacing:0.12em;">TODO</div><div style="border:1px solid var(--accent);border-radius:10px;padding:8px 12px;margin:8px 0;text-align:left;"><div style="font-weight:700;font-size:0.85em;"><a href="/building-wealth/books/the-global-indian-investor/">The Global Indian Investor</a></div><div style="font-size:0.6em;opacity:0.85;">Remaining chapters, stalled</div></div><div style="border:1px solid var(--accent);border-radius:10px;padding:8px 12px;margin:8px 0;text-align:left;"><div style="font-weight:700;font-size:0.85em;"><a href="https://xsteer.in">Xsteer</a></div><div style="font-size:0.6em;opacity:0.85;">Cashflow planning, after the Portfolio Engine</div></div><div style="border:1px solid var(--accent);border-radius:10px;padding:8px 12px;margin:8px 0;text-align:left;"><div style="font-weight:700;font-size:0.85em;"><a href="/building-wealth/blogs/state-of-the-1-portfolio-returns-allocation-rebalancing-december-2026/#subscribe">Building Wealth Digest</a></div><div style="font-size:0.6em;opacity:0.85;">The monthly newsletter, starts from Jan 2027</div></div></div></div>

---

<!-- camera: on, full, on, off -->
<!-- logo: url -->

<div>
<h3 data-gsap='{"from": {"opacity": 0, "y": -50, "scale": 1.5}, "duration": 0.8, "delay": 1.2}'>
<strong>Found this useful? 🙂</strong>
</h3>
</div>

<p data-gsap='{"from": {"opacity": 0, "scale": 0}, "duration": 0.6, "delay": 2.0, "ease": "back.out(2)"}'>👍 Like · 💬 Comment · 🔄 Share · 📌 Subscribe</p>

<h3 data-gsap='{"from": {"opacity": 0, "scale": 3, "rotation": 360}, "duration": 1.5, "delay": 2.8, "ease": "elastic.out(1, 0.3)"}' style="margin-top:36px;">
<strong>✨ Thank You 🙏</strong>
</h3>


<div style="font-size: 1.3em; margin: 8px 0 4px;">
<p data-gsap='{"from": {"opacity": 0, "x": -100}, "duration": 0.6, "delay": 4.4}'>📝 Full report: <a href="/building-wealth/blogs/state-of-the-1-portfolio-returns-allocation-rebalancing-december-2026/">State of the 1 Portfolio (December 2026)</a></p>
</div>

<p data-gsap='{"from": {"opacity": 0, "y": 20}, "duration": 0.8, "delay": 5.2}' class="bw-url-logo" style="margin:24px 0 0;"><a href="https://sakthipriyan.com/building-wealth/" aria-label="sakthipriyan.com/building-wealth"><img class="dk" src="/img/logo/building-wealth-url-dark.svg" alt="sakthipriyan.com/building-wealth" style="height:2.4em;width:auto;border:0;box-shadow:none;background:none;margin:0;display:inline-block;"><img class="lt" src="/img/logo/building-wealth-url-light.svg" alt="sakthipriyan.com/building-wealth" style="height:2.4em;width:auto;border:0;box-shadow:none;background:none;margin:0;display:inline-block;"></a></p>

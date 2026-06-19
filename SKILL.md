---
name: nlp-to-jsx
description: >
  Converts any natural language request into a fully working, beautiful, mobile-first React (JSX) 
  artifact with interactive UI, charts, calculators, dashboards, trackers, or data visualizations.
  
  USE THIS SKILL whenever the user asks for:
  - "show me", "visualize", "build me", "create a dashboard", "make an app", "give me a tool"
  - Any calculator, projector, tracker, planner, or analyzer
  - Any data they want displayed visually (financial, health, fitness, productivity, etc.)
  - Comparisons, scenarios, what-if analysis
  - Any request that would be better as an interactive tool than a text answer
  - Follow-up requests like "now show this as a chart", "make this interactive", "turn this into a tool"
  
  Trigger even for casual phrasing: "how much would X grow", "show me my allocation", 
  "can I see this visually", "make me a planner for Y".
---

# NLP → JSX Skill

Turn any natural language request into a polished, interactive React artifact. This skill 
defines the exact patterns, constraints, and design system to follow every time.

---

## Step 1 — Classify the Request

Before writing any code, identify which UI type fits:

| Request type | UI Pattern |
|---|---|
| Financial projections, growth curves | AreaChart + scenario toggle + milestone table |
| Comparisons (A vs B vs C) | Side-by-side cards + BarChart or LineChart |
| Portfolio / allocation | PieChart (donut) + breakdown list |
| Calculator / what-if | Sliders + live-updating hero number |
| Tracker / logger | List with add/remove + BarChart over time |
| Planner / schedule | Card grid with status toggles |
| Ranked list / leaderboard | Sorted BarChart + table |
| Single metric dashboard | Big number hero + supporting sparklines |
| Form → output | Input fields + result panel |
| Data table | Sortable rows + search filter |

Pick the closest match and proceed. If multiple types fit, combine them with tabs.

---

## Step 2 — Design System

Always use this exact token set. Do not invent new colors per artifact — use the palette.

### Color Palette
```
Background:    #0D0D14   (page bg — near black)
Surface:       #16161F   (cards, panels)
Surface-2:     #1E1E2E   (dividers, chart gridlines)
Border-dim:    #2A2A40   (subtle card borders)

Accent-1:      #6C63FF   (primary — purple)
Accent-2:      #43B89C   (positive / success — teal)
Accent-3:      #FF6584   (negative / warning — coral)
Accent-4:      #F7B731   (highlight / caution — amber)
Accent-5:      #45AAF2   (info — blue)
Accent-6:      #FD9644   (secondary warm — orange)
Accent-7:      #A55EEA   (tertiary — violet)
Accent-8:      #26de81   (bright green)

Text-primary:  #E8E8F0
Text-muted:    #888888
Text-dim:      #555555
Text-faint:    #333333
```

### Typography
```
font-family: 'Inter', system-ui, sans-serif
Header:        fontSize 24–28, fontWeight 800
Section label: fontSize 11–12, letterSpacing 2–3, textTransform uppercase, color Text-muted
Card value:    fontSize 18–22, fontWeight 700, color = relevant accent
Body:          fontSize 13, color Text-primary
Caption:       fontSize 11–12, color Text-muted or Text-dim
```

### Spacing & Shape
```
Page padding:   24px 16px  (mobile-first)
Card padding:   16–20px
Card radius:    12–16px
Button radius:  10px
Chip radius:    6–8px
Card bg:        #16161F
Card border:    optional — border: 1px solid #2A2A40 or left accent strip
```

### Accent Strip Pattern (for emphasis cards)
```jsx
borderLeft: `3px solid ${color}`
```

### Gradient Hero Pattern
```jsx
background: `linear-gradient(135deg, ${color}22 0%, #16161F 100%)`,
border: `1px solid ${color}44`,
```

---

## Step 3 — Component Patterns

### Tabs
```jsx
const [tab, setTab] = useState("overview");
// Tabs bar:
<div style={{ display: "flex", gap: 6, marginBottom: 20 }}>
  {["overview","detail","action"].map(t => (
    <button key={t} onClick={() => setTab(t)} style={{
      flex: 1, padding: "9px 4px", borderRadius: 10, border: "none", cursor: "pointer",
      fontSize: 11, fontWeight: 600, textTransform: "capitalize",
      background: tab === t ? "#6C63FF" : "#16161F",
      color: tab === t ? "#fff" : "#888",
    }}>{t}</button>
  ))}
</div>
```

### Slider
```jsx
<input type="range" min={1} max={25} value={val}
  onChange={e => setVal(Number(e.target.value))}
  style={{ width: "100%", accentColor: "#6C63FF" }} />
```

### Scenario Selector (2-col grid)
```jsx
<div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 8 }}>
  {scenarios.map(s => (
    <button key={s.key} onClick={() => setActive(s.key)} style={{
      padding: "12px 10px", borderRadius: 12, border: `2px solid ${active === s.key ? s.color : "transparent"}`,
      background: active === s.key ? s.color + "22" : "#16161F",
      color: active === s.key ? s.color : "#666",
      cursor: "pointer", textAlign: "left",
    }}>
      <div style={{ fontSize: 14 }}>{s.emoji}</div>
      <div style={{ fontSize: 12, fontWeight: 700 }}>{s.label}</div>
      <div style={{ fontSize: 10, opacity: 0.7 }}>{s.desc}</div>
    </button>
  ))}
</div>
```

### Hero Number Card
```jsx
<div style={{
  background: `linear-gradient(135deg, ${color}22 0%, #16161F 100%)`,
  border: `1px solid ${color}44`,
  borderRadius: 16, padding: 20, textAlign: "center",
}}>
  <div style={{ fontSize: 11, color, letterSpacing: 2, textTransform: "uppercase", marginBottom: 6 }}>
    {label}
  </div>
  <div style={{ fontSize: 36, fontWeight: 900, color, lineHeight: 1.1 }}>
    {value}
  </div>
  <div style={{ fontSize: 13, color: "#888", marginTop: 8 }}>{subtext}</div>
</div>
```

### Stat Grid (2-col)
```jsx
<div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 }}>
  {stats.map(s => (
    <div key={s.label} style={{
      background: "#16161F", borderRadius: 14, padding: 16,
      borderLeft: `3px solid ${s.accent}`,
    }}>
      <div style={{ fontSize: 11, color: "#888", marginBottom: 4 }}>{s.label}</div>
      <div style={{ fontSize: 18, fontWeight: 700, color: s.accent }}>{s.value}</div>
    </div>
  ))}
</div>
```

### Row List Item (fund / item breakdown)
```jsx
<div style={{
  display: "flex", alignItems: "center", gap: 12,
  padding: "11px 0", borderBottom: "1px solid #1A1A2A",
}}>
  <div style={{ width: 8, height: 8, borderRadius: "50%", background: color, flexShrink: 0 }} />
  <div style={{ flex: 1 }}>
    <div style={{ fontSize: 13, fontWeight: 600 }}>{name}</div>
    <div style={{ fontSize: 11, color: "#666" }}>{subtitle}</div>
  </div>
  <div style={{ textAlign: "right" }}>
    <div style={{ fontSize: 14, fontWeight: 700, color }}>{primary}</div>
    <div style={{ fontSize: 11, color: "#43B89C" }}>{secondary}</div>
  </div>
</div>
```

### Tag / Badge
```jsx
<div style={{
  background: color + "22", border: `1px solid ${color}44`,
  borderRadius: 8, padding: "4px 10px",
  fontSize: 11, fontWeight: 700, color,
}}>
  {label}
</div>
```

### Action Badge (HOLD / BUY / SELL / REVIEW)
```jsx
<div style={{
  background: color + "22", color,
  fontSize: 10, fontWeight: 800, letterSpacing: 1,
  padding: "4px 8px", borderRadius: 6,
}}>
  {action}
</div>
```

### Alert / Info Box
```jsx
<div style={{
  background: "#101820", border: `1px solid ${color}33`,
  borderRadius: 12, padding: 16,
}}>
  <div style={{ fontSize: 13, fontWeight: 700, color, marginBottom: 8 }}>{icon} {title}</div>
  <div style={{ fontSize: 12, color: "#888", lineHeight: 1.8 }}>{body}</div>
</div>
```

---

## Step 4 — Chart Patterns

All charts use `recharts`. Always wrap in `<ResponsiveContainer width="100%" height={H}>`.

### AreaChart (growth curves, time series)
```jsx
<AreaChart data={data}>
  <defs>
    <linearGradient id="grad1" x1="0" y1="0" x2="0" y2="1">
      <stop offset="5%" stopColor={color} stopOpacity={0.4} />
      <stop offset="95%" stopColor={color} stopOpacity={0.02} />
    </linearGradient>
  </defs>
  <CartesianGrid strokeDasharray="3 3" stroke="#1A1A2E" />
  <XAxis dataKey="label" tick={{ fontSize: 10, fill: "#555" }} />
  <YAxis tickFormatter={fmt} tick={{ fontSize: 10, fill: "#555" }} />
  <Tooltip contentStyle={{ background: "#1A1A28", border: "none", borderRadius: 8, fontSize: 12 }} />
  <Area type="monotone" dataKey="value" stroke={color} fill="url(#grad1)" strokeWidth={2.5} dot={false} />
</AreaChart>
```

### PieChart / Donut
```jsx
<PieChart>
  <Pie data={data} cx="50%" cy="50%" innerRadius={55} outerRadius={85}
    dataKey="value" paddingAngle={3}>
    {data.map((e, i) => <Cell key={i} fill={e.color} />)}
  </Pie>
  <Tooltip formatter={fmt}
    contentStyle={{ background: "#1A1A28", border: "none", borderRadius: 8, fontSize: 12 }} />
</PieChart>
```

### Horizontal BarChart
```jsx
<BarChart data={data} layout="vertical">
  <CartesianGrid strokeDasharray="3 3" stroke="#1E1E2E" />
  <XAxis type="number" tickFormatter={fmt} tick={{ fontSize: 10, fill: "#666" }} />
  <YAxis type="category" dataKey="name" tick={{ fontSize: 11, fill: "#aaa" }} width={90} />
  <Tooltip formatter={fmt}
    contentStyle={{ background: "#1A1A28", border: "none", borderRadius: 8, fontSize: 12 }} />
  <Bar dataKey="value" radius={[0, 8, 8, 0]}>
    {data.map((e, i) => <Cell key={i} fill={e.color} />)}
  </Bar>
</BarChart>
```

### LineChart (multi-series comparison)
```jsx
<LineChart data={data}>
  <CartesianGrid strokeDasharray="3 3" stroke="#1A1A2E" />
  <XAxis dataKey="label" tick={{ fontSize: 10, fill: "#555" }} />
  <YAxis tickFormatter={fmt} tick={{ fontSize: 10, fill: "#555" }} />
  <Tooltip contentStyle={{ background: "#1A1A28", border: "none", borderRadius: 8, fontSize: 12 }} />
  <Legend wrapperStyle={{ fontSize: 11 }} />
  {series.map(s => (
    <Line key={s.key} type="monotone" dataKey={s.key} stroke={s.color} strokeWidth={2} dot={false} />
  ))}
</LineChart>
```

---

## Step 5 — Standard Page Structure

Every artifact follows this exact shell:

```jsx
export default function App() {
  // 1. State declarations
  // 2. useEffect for computed data
  // 3. Derived variables

  return (
    <div style={{
      minHeight: "100vh",
      background: "#0D0D14",
      color: "#E8E8F0",
      fontFamily: "'Inter', system-ui, sans-serif",
      padding: "24px 16px 40px",
    }}>
      {/* A. Eyebrow + Title */}
      {/* B. Hero card or stat grid */}
      {/* C. Primary control (slider / scenario selector / toggle) */}
      {/* D. Main chart */}
      {/* E. Breakdown section (tabs or list) */}
      {/* F. Detail table or milestone grid */}
      {/* G. Note / disclaimer (fontSize 11, color #333) */}
    </div>
  );
}
```

---

## Step 6 — Available Libraries

Only use these — no external CDN calls, no other imports:

```js
// React
import { useState, useEffect, useMemo, useCallback } from "react";

// Recharts (all chart types)
import { 
  AreaChart, Area, LineChart, Line, BarChart, Bar,
  PieChart, Pie, Cell, RadarChart, Radar, PolarGrid, PolarAngleAxis,
  XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer 
} from "recharts";

// Lucide icons (use sparingly)
import { TrendingUp, AlertCircle, CheckCircle, Info } from "lucide-react";

// Math
import * as math from "mathjs";  // only if complex calculations needed
```

**Never use:** localStorage, fetch(), external APIs, browser-specific APIs, CSS files, Tailwind.

---

## Step 7 — Data Handling Rules

1. **All data is hardcoded or computed in-component** — no API calls
2. Extract all constants to the top of the file in CAPS: `const TOTAL = 8789194`
3. Derive chart data in `useEffect` when it depends on state (sliders, toggles)
4. Use `useMemo` for expensive computations that don't need side effects
5. Format numbers with helper functions defined at top:
   ```js
   const fmt = (v) => v >= 1e7 ? `₹${(v/1e7).toFixed(2)}Cr` : `₹${(v/1e5).toFixed(1)}L`;
   const fmtK = (v) => `₹${(v/1000).toFixed(0)}k`;
   const fmtPct = (v) => `${v.toFixed(1)}%`;
   ```

---

## Step 8 — Mobile-First Rules

- All layouts use `display: flex` or `display: grid` — never fixed pixel widths
- Two-column grid: `gridTemplateColumns: "1fr 1fr"` — never more than 2 on mobile
- Chart heights: 160–240px (never taller than 260px)
- Touch targets: min 44px height for all buttons
- Text: never smaller than fontSize 11
- No horizontal scrolling — all content fits within page padding

---

## Step 9 — Quality Checklist

Before outputting, verify:
- [ ] Dark background (#0D0D14) throughout — no white/light backgrounds
- [ ] At least one interactive element (slider, tab, button toggle)
- [ ] At least one chart
- [ ] Hero number is prominent and large (fontSize 28+)
- [ ] Section labels use uppercase + letterSpacing
- [ ] All colors come from the palette above
- [ ] No `<form>` tags — use onClick handlers
- [ ] Default export is named `App`
- [ ] Disclaimer line at bottom if financial/health data
- [ ] `ResponsiveContainer` wraps all charts

---

## Step 10 — Example Triggers & What to Build

| User says | Build |
|---|---|
| "Show me my SIP growth" | AreaChart projector + milestone table + scenario toggle |
| "How is my allocation" | Donut PieChart + category breakdown + recommendation cards |
| "Build a BMI calculator" | Sliders (height/weight) + hero BMI number + category badge |
| "Track my expenses" | Bar chart by category + list with totals |
| "Compare these 3 plans" | 3-col card grid + LineChart comparison |
| "Show market scenarios" | Scenario selector grid + LineChart (bull/base/bear) |
| "Make a retirement planner" | Sliders (age, savings, rate) + AreaChart + milestone table |
| "Visualize my workout split" | PieChart (muscle groups) + weekly grid |
| "Show CAGR for these numbers" | Input fields + computed CAGR + BarChart |
| "Build a loan EMI calculator" | Sliders + donut (principal vs interest) + amortization table |

---

## Notes

- This skill covers Claude.ai JSX artifacts rendered in-browser
- The artifact runs as a single-file React component with no build step
- `recharts` and `lucide-react` are pre-bundled in the artifact renderer
- Always output to `/mnt/user-data/outputs/<descriptive-name>.jsx`
- Call `present_files` after creating the file

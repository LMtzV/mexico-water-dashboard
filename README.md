# Mexico Water Infrastructure Investment Dashboard

**Institutional-Grade Analysis for Infrastructure Investors & Development Finance Institutions**

## Overview

A professional, single-file HTML dashboard presenting comprehensive data on Mexico's water infrastructure investment requirements, desalination capacity gaps, expected returns by project type, and nearshoring-driven demand dynamics.

Designed for presentation to infrastructure fund LPs, development finance institutions (DFIs), and institutional investors. Built with Chart.js 4.4.0 and deployed as a standalone HTML file with no build process or external dependencies beyond CDN-hosted libraries.

## Key Metrics

- **Annual Investment Gap**: $5–7B per year (public + private investment vs. CONAGUA target)
- **Desalination Capacity Gap**: Mexico 118× below Chile per capita; targets 31-45× improvement by 2035
- **Target Equity IRR**: 14–18% for greenfield SWRO municipal PPP projects
- **Nearshoring FDI**: US$200B cumulative by 2035 from US manufacturing relocation
- **NADB Catalytic Fund**: US$400M deployed in 2025 to unlock private capital

## Dashboard Contents

### Charts Included

1. **Investment Gap Analysis** (Stacked Bar + Line)
   - Public investment, private investment, and unmet capital gap by year
   - CONAGUA required investment target as red reference line
   - Data: 2024–2035 annual deployments in USD Billions

2. **Desalination Capacity Comparison** (Horizontal Bar)
   - Mexico today, 2030E, and 2035E vs. peer countries (Peru, Colombia, Chile, Australia, Israel, Saudi Arabia)
   - Units: MLD per million population
   - Color coding: Mexico shown in red/amber/green progression; peers in blue shades

3. **Expected IRR by Project Type** (Horizontal Floating Bar)
   - After-tax unlevered equity return ranges across 8 project typologies
   - Water projects (Small B2B, SWRO Industrial, SWRO Municipal PPP, WWTP Federal PPS, Concession)
   - Reference comparables (Toll Roads, Energy PPP, Chile SWRO benchmark)
   - Range visualization showing min–max IRR

4. **Nearshoring Water Demand Projection** (Stacked Area)
   - Base water demand vs. nearshoring-driven incremental demand
   - Dual-axis chart: left axis = demand (MLD), right axis = cumulative FDI (USD Billions)
   - Illustrates manufacturing migration impact on Mexico's industrial water requirements

5. **WACC by Capital Structure** (Stacked Bar)
   - Debt and equity cost contributions across five scenario types
   - Shows financing impact on cost of capital
   - WACC totals: 6.54% (DFI refinance) to 14.00% (small commercial-only)

### Key Performance Indicator Strip

Four headline metrics displayed prominently below the header:
- Annual investment gap
- Desalination capacity gap vs. Chile
- Target equity IRR range
- NADB fund size (2025)

## Design & Styling

### Color Palette
- **Primary**: #2E75B6 (institutional blue)
- **Accent**: #00B0C8 (teal, primary data highlight)
- **Amber**: #F4B942 (Mexico 2030 projection)
- **Green**: #27AE60 (Mexico 2035 target; positive metrics)
- **Red**: #C0392B (warning, gap, Mexico baseline)
- **Background**: #0F1923 (dark navy, professional)
- **Card Background**: #1A2535 (slightly lighter for contrast)
- **Text**: White and light gray (#A0B0C0, #7F8FA3)

### Layout
- **Responsive grid**: 2 charts per row on desktop; stacks on tablet/mobile
- **Dark theme**: Professional, reduces eye strain in presentation environments
- **Card design**: Each chart in a rounded card with shadow on hover
- **Typography**: Google Fonts Inter (sans-serif) throughout
- **Animation**: Smooth 1-second chart loading with easing

### Accessibility
- High contrast ratios (WCAG AA compliant)
- Semantic HTML structure
- Keyboard-navigable tooltips
- Readable font sizes (min 11px for data labels)

## File Details

- **Format**: Single-file HTML with embedded CSS and JavaScript
- **Size**: ~55 KB (minified)
- **Dependencies**:
  - Chart.js 4.4.0 (CDN: jsdelivr)
  - Google Fonts: Inter
  - No build step required
- **Browser Support**: Modern browsers (Chrome, Firefox, Safari, Edge) with ES6 support

## Usage

1. **Download** or clone the repository
2. **Open** `index.html` in any modern web browser
3. **Full screen** recommended for presentations (F11 or Cmd+Ctrl+F)
4. **Print to PDF** for distribution (Ctrl+P or Cmd+P, print to file)

### Presentation Tips

- **16:9 aspect ratio** optimal for conference room displays
- **High-resolution monitors** recommended (1920×1080 or higher)
- **Presentation mode** works with standard web browsers (fullscreen mode)
- **Tooltips** appear on hover; click legends to toggle dataset visibility

## Data Sources

- **CONAGUA** (Comisión Nacional del Agua) — Water demand forecasts, infrastructure targets
- **World Bank** — Infrastructure investment analysis and comparative benchmarking
- **IDA Desalination Yearbook 2024** — Global desalination capacity data
- **ECLAC** — Nearshoring forecast and FDI projections
- **GEMEX** — Project-level IRR and cost-of-capital modeling
- **Comparable transaction analysis** — DFI projects, PPP benchmarks, regional infrastructure returns

## Author & Attribution

**Prepared by**: Luis Martinez
**Organization**: GEMEX Infrastructure Partners
**Date**: March 2026

For inquiries or data updates, contact the author directly.

---

**Disclaimer**: This analysis is for institutional investors and development finance institutions only. Not for public distribution without explicit written consent.

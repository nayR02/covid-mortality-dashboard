# COVID-19 Sex-Disaggregated Mortality Dashboard

A Power BI recreation of a published World Bank data visualization, rebuilt from public COVID-19 case and mortality data to practice gender-disaggregated health analytics and ratio-based KPI design.

## Project Overview

| | |
|---|---|
| **Recreation of** | World Bank World Development Report 2021, Figure B2.3.1 |
| **Tools** | Power BI Desktop, DAX |
| **Focus** | Ratio-based DAX measures, geo-mapping, comparative visualization, public health data storytelling |
| **Source** | World Bank Data Catalog / World Development Report 2021, Global Health 50/50 |

## What It Does

Recreates a published case-fatality-rate (CFR) comparison by sex, rebuilding the underlying calculation and visualization approach from public COVID-19 case and mortality data rather than starting from a template. The goal was to reproduce a real analytical output end-to-end — from raw public data to a polished chart matching a professional benchmark — as a way to practice ratio-based DAX logic against a well-documented reference.

## Key Features

- **CFR by sex (Male/Female) DAX ratio calculation** — case-fatality rate computed independently for each sex, enabling direct comparison
- **Geo-mapping visual** — country/region-level view of mortality patterns
- **Comparative bar chart** — side-by-side visualization of male vs. female CFR
- **Public health data storytelling** — structured to highlight a specific analytical finding (sex-based disparity in outcomes), matching the framing of the original World Bank figure

## Key Takeaways

- Practiced building DAX ratio measures (case-fatality rate) against a real, publicly sourced dataset
- Reproduced a professional, published data visualization as a benchmark for chart design and accuracy
- Applied geo-mapping and demographic segmentation together in a single Power BI view

## Files

- `WDR-2021_FigB_2.3.1.pbix` — Power BI file (data model, DAX measures, and report)
- `CovidMortalityRate.xlsx` — supporting/source data

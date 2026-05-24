## Climate Data Downscaling for Utility Planning — Xcel Energy

Utility companies plan infrastructure, grid load, and energy mix decisions years in advance. Those decisions depend on reliable weather projections — but large-scale climate simulations operate at coarse spatial and temporal resolution, producing daily outputs that are too broad for the hourly planning models utilities actually use. This project, delivered in partnership with Xcel Energy through the Carlson Analytics Lab Experiential Learning Program, built a production-oriented ML pipeline to bridge that gap.

---

## Context

- Client: Xcel Energy, a leading U.S. energy utility serving customers across eight states
- Program: Carlson Analytics Lab Experiential Learning Program (ELP), University of Minnesota
- Duration: 4-5 months, working on-site as an analytical consultant
- Team: 5-member cross-functional team
- Scope: Climate analytics to support long-range utility planning

---

## Problem Statement

Xcel Energy's planning models require high-resolution hourly weather data — temperature, humidity, solar radiation, and wind — projected over a 10-year planning horizon. Existing large-scale climate simulations (GCMs) provide daily outputs at spatial resolutions too coarse for regional operational use. Direct use of these outputs introduced systematic biases and diurnal pattern misalignment that made them unreliable for downstream planning decisions. The challenge was to transform 70 years of NASA climate simulation data into accurate, bias-corrected, hourly-resolution profiles usable by Xcel Energy's internal planning teams.

---

## Scope of Work

- Ingest and process 70 years of NASA climate simulation data (daily resolution, coarse spatial grid)
- Design and implement statistical downscaling pipelines to convert daily outputs to hourly resolution
- Apply bias-correction techniques to remove systematic errors introduced by the climate model structure
- Diagnose and resolve diurnal pattern misalignment — a structural modeling issue where simulated daily temperature and radiation cycles did not align with observed real-world patterns
- Build NLP pipelines to process and extract information from climate documentation and model metadata
- Analyze seasonal and long-term climate trends to validate model outputs and improve interpretability
- Deliver ML forecasting models for temperature and solar radiation with measurable accuracy improvement
- Visualize energy performance KPIs to support cross-regional operational planning

---

## How I Achieved It

The pipeline addressed two core challenges: temporal resolution and bias.

For temporal downscaling, statistical models were trained to disaggregate daily climate outputs into hourly profiles, preserving physically consistent patterns across temperature, humidity, solar radiation, and wind. This required learning the diurnal structure of each variable from historical observed data and applying those learned patterns to projected future outputs.

Bias correction was applied using distribution-mapping techniques that aligned the statistical properties of climate model outputs with long-term observational records. A key structural issue — diurnal pattern misalignment, where the simulated daily cycle of temperature and solar radiation was phase-shifted relative to real-world observations — was identified and corrected through targeted post-processing steps.

NLP pipelines were built to parse and structure climate model documentation and scenario metadata, enabling efficient cross-referencing of model configurations and supporting reproducibility across the 70-year data span.

Forecasting models for temperature and solar radiation were trained and validated against held-out observational data across multiple geographic regions within Xcel Energy's service territory. Results were surfaced through KPI dashboards designed for use by non-technical planning stakeholders.

---

## Technical Stack

- Language: Python
- Methods: Statistical downscaling, bias correction, distribution mapping, time series forecasting, NLP
- Data: NASA climate simulation datasets (70-year span, daily resolution)
- Visualization: Energy performance KPI dashboards for cross-regional planning
- Setting: Collaborative, client-facing engagement with iterative delivery cycles

---

## Results

- Built an end-to-end ML pipeline downscaling 70 years of NASA climate data from daily to hourly resolution across four variables: temperature, humidity, solar radiation, and wind
- Improved forecasting accuracy for temperature and solar radiation by 30% compared to the baseline approach
- Resolved diurnal pattern misalignment, a structural modeling challenge that was degrading the reliability of hourly projections for operational planning
- Delivered outputs over a 10-year planning horizon, directly supporting Xcel Energy's long-range infrastructure and grid planning decisions
- Supported cross-regional operational planning through KPI dashboards used by internal planning teams

---

## Note on Code and Data

This repository contains documentation only. Code and data are not published in accordance with the client engagement agreement with Xcel Energy and the Carlson Analytics Lab. The project was confirmed by Xcel Energy for portfolio disclosure.

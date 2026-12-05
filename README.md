# StratIQ AI

### From Raw Data to Explainable Business Intelligence

![Status](https://img.shields.io/badge/Status-MVP%20Planned-orange)
![Python](https://img.shields.io/badge/Backend-Python-blue)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688)
![React](https://img.shields.io/badge/Frontend-React-61DAFB)
![AI](https://img.shields.io/badge/AI-Explainable%20Analytics-purple)

> **Every result must have a calculation. Every insight must have evidence. Every recommendation must have a justification. Every analytical operation must be traceable.**

## Overview

StratIQ AI is a proposed AI-powered, explainable Data Analytics, Business Analysis and Business Intelligence web platform designed to transform raw datasets into actionable business intelligence.

The platform aims to integrate the professional capabilities of a **Data Analyst, Business Analyst and Business Intelligence Analyst** into a single analytical workspace. Users will be able to upload datasets, automatically clean and transform data, perform exploratory and statistical analysis, generate visualizations, and obtain a comprehensive Data Analysis Report.

Users can then describe a business problem in natural language. StratIQ AI will investigate the problem using relevant data, calculate business KPIs, evaluate hypotheses, identify evidence-supported contributing factors, estimate business impact where feasible, and recommend actionable solutions through a Business Intelligence Report.

Unlike a report generator that only produces narrative answers, StratIQ AI is designed to expose the actual methods, executed code, queries, formulas, transformations and evidence behind each result.

**Development status:** This repository is intended to document and develop the MVP. The features, architecture and technology stack below are planned; they should not be interpreted as implemented or validated capabilities.

## Table of Contents

- [Problem Statement](#problem-statement)
- [Project Objectives](#project-objectives)
- [Core Analytical Engines](#core-analytical-engines)
- [End-to-End Workflow](#end-to-end-workflow)
- [MVP Features](#mvp-features)
- [Explainability and Audit Trail](#explainability-and-audit-trail)
- [Example Business Investigation](#example-business-investigation)
- [Reports and Deliverables](#reports-and-deliverables)
- [Proposed System Architecture](#proposed-system-architecture)
- [Proposed Technology Stack](#proposed-technology-stack)
- [Proposed Repository Structure](#proposed-repository-structure)
- [Development Roadmap](#development-roadmap)
- [Testing and Success Criteria](#testing-and-success-criteria)
- [Security and Analytical Integrity](#security-and-analytical-integrity)
- [Long-Term Vision](#long-term-vision)
- [Getting Started](#getting-started)
- [Contributing](#contributing)
- [License](#license)

## Problem Statement

Organizations collect data through sales, marketing, finance, customer service, inventory and operations, but converting that data into reliable decisions can be time-consuming and technically demanding.

Common challenges include:

- Poor data quality, inconsistent formats and missing information.
- Repetitive data preparation, reporting and analysis tasks.
- Difficulty identifying meaningful KPIs and business performance drivers.
- Dashboards that show what happened without investigating why it happened.
- AI-generated recommendations that lack supporting calculations or evidence.
- Limited access to dedicated analytical expertise, especially for smaller businesses.

StratIQ AI aims to bridge the gap between raw data, analytical findings and informed business decisions through automated, transparent and reproducible analytical workflows.

## Project Objectives

1. Automate the essential data analytics lifecycle, from ingestion to reporting.
2. Apply professional Data Analyst, Business Analyst and BI Analyst methods as appropriate to the dataset and problem.
3. Generate accurate, relevant and reproducible statistical findings and business KPIs.
4. Investigate business problems and distinguish observed facts from hypotheses and assumptions.
5. Produce evidence-backed recommendations and prioritized business action plans.
6. Make analytical methods, calculations, transformations and outputs inspectable by users.
7. Create an extensible foundation for future predictive and prescriptive decision intelligence capabilities.

## Core Analytical Engines

### 1. Data Analyst Engine

Transforms raw data into reliable analytical information.

| Professional skill | Planned capability |
| --- | --- |
| Data ingestion and profiling | Read tabular datasets; identify schema, types, keys, missingness and quality issues |
| Data cleaning and validation | Handle confirmed duplicates, invalid values, missing data and inconsistent formats |
| Data transformation | Standardize values, reshape data and normalize known units where appropriate |
| Feature engineering | Generate meaningful date, numerical and business-derived features with documented formulas |
| Python and SQL analysis | Filter, group, aggregate and perform window calculations; support joins when multi-table ingestion is introduced |
| Descriptive statistics | Calculate counts, distributions, means, medians, percentiles, variance and standard deviation |
| Exploratory data analysis | Perform univariate, bivariate and relevant multivariate analysis |
| Statistical analysis | Evaluate correlations, anomalies and appropriate hypothesis tests with assumptions and sample sizes |
| Trend and segment analysis | Compare performance across time, products, customers and other valid dimensions |
| Data visualization | Select appropriate charts and provide clear labels and contextual explanations |
| Data storytelling | Communicate findings, limitations and analytical significance |
| Reproducibility | Preserve data versions, methods, parameters, outputs and execution records |

### 2. Business Analyst Engine

Translates a business question into a structured analytical investigation and an actionable improvement plan.

| Professional skill | Planned capability |
| --- | --- |
| Business understanding | Capture industry, objectives, context and relevant constraints |
| Requirements elicitation | Ask targeted questions when KPI definitions, targets or problem scope are unclear |
| Problem definition | Translate a natural language problem into measurable questions |
| Gap analysis | Compare current performance against provided targets or valid baselines |
| Hypothesis formulation | Generate and prioritize testable potential explanations |
| Root cause investigation | Investigate contributing factors using appropriate evidence and methods |
| Process analysis | Identify potential bottlenecks when process and timestamp data are available |
| Impact analysis | Quantify observed or estimated financial and operational impact where supported |
| Risk and cost-benefit analysis | Evaluate alternatives using available cost, risk and feasibility information |
| Solution prioritization | Rank actions by evidence, impact, urgency, effort and stated assumptions |
| Stakeholder communication | Present business-friendly findings, recommendations and success criteria |

Planned business analysis methods include KPI variance analysis, gap analysis, Pareto analysis, 5 Whys, fishbone analysis, process analysis, SWOT analysis, cost-benefit analysis and impact-effort prioritization. Only appropriate methods will be used. Qualitative frameworks organize hypotheses; they do not independently prove causation.

### 3. Business Intelligence Analyst Engine

Converts analytical findings into measurable business performance intelligence.

| Professional skill | Planned capability |
| --- | --- |
| Business metric modeling | Define metrics, dimensions, data grain and aggregation rules |
| KPI identification and calculation | Identify and compute supported metrics using documented formulas |
| Dashboard development | Create interactive KPI cards and charts |
| Dimensional analysis | Analyze performance by product, customer, region, category and time where available |
| Drill-down analysis | Investigate aggregated results at more granular levels |
| Period comparison | Compare appropriate periods, accounting for coverage and missing data |
| Benchmarking and variance analysis | Compare actuals against supplied targets or credible baselines |
| Business performance analysis | Analyze sales, profitability, customer behavior and operations |
| Executive reporting | Present meaningful insights, business impact and decisions clearly |

### 4. Verification and Transparency Layer

A shared layer across all three engines will validate results, record actual execution events, expose data lineage, check report claims against computed evidence and identify limitations or insufficient data.

The MVP will use modular analytical workflows rather than requiring separate autonomous AI agents for every role.

## End-to-End Workflow

```mermaid
flowchart TD
    A[Upload CSV or Excel Dataset] --> B[Data Profiling and Schema Review]
    B --> C[Data Cleaning and Validation]
    C --> D[Feature Engineering]
    D --> E[EDA and Statistical Analysis]
    E --> F[Data Visualization]
    F --> G[Validate Data Analysis Results]
    G --> H[Data Analysis Report]
    H --> I[Enter Business Problem]
    I --> J[Define Objective and Relevant KPIs]
    J --> K[Formulate Hypotheses]
    K --> L[Execute Targeted Python and SQL Analysis]
    L --> M[Business KPI and Performance Analysis]
    M --> N[Evaluate Evidence and Contributing Factors]
    N --> O[Recommendations and Action Plan]
    O --> P[Verify Claims and Document Limitations]
    P --> Q[Business Intelligence Report]
    B -.-> R[Analysis Audit Trail]
    C -.-> R
    D -.-> R
    E -.-> R
    G -.-> R
    L -.-> R
    M -.-> R
    P -.-> R
```

The user may stop after the general Data Analysis Report or proceed to the business investigation using the same versioned dataset.

## MVP Features

The initial version will focus on descriptive and diagnostic analytics for single-table CSV and Excel datasets, starting with retail, e-commerce and sales use cases. Generic dataset profiling and EDA should also work for other tabular domains where supported.

| Workspace | Planned functionality |
| --- | --- |
| Dashboard and Projects | Create projects, resume analyses, view progress and access previous reports |
| Dataset Upload | Upload CSV/XLSX, preview data, capture optional industry and business context |
| Data Understanding | Schema, column semantics, quality assessment, missingness and duplicate profiling |
| Data Cleaning | Suggest or apply justified transformations with before/after review |
| Feature Engineering | Generate derived features, show formulas, allow approval or rejection |
| Exploratory Data Analysis | Descriptive statistics, distributions, correlations, outliers, trends and segments |
| Data Visualization | Interactive charts, filters, labels and computed findings |
| Data Analysis Report | General dataset analysis with findings, evidence and limitations |
| Business Problem Input | Accept a natural language question and clarify ambiguous requirements |
| Business Investigation | Plan and execute targeted analysis; evaluate hypotheses and supporting evidence |
| KPI Dashboard | Display supported KPIs, calculation definitions, period comparisons and drill-downs |
| Business Insights | Identify and rank evidence-supported issues, risks and opportunities |
| Solutions and Action Plan | Recommend prioritized actions with rationale and measurable success metrics |
| Business Intelligence Report | Executive summary, KPIs, evidence, business impact and recommendations |
| Audit and Verification | Inspect executed Python/SQL, formulas, logs, source columns and validation results |
| Export Centre | Export cleaned data, reports and reproducibility artifacts |

### KPI Library

The engine will maintain a library of explicitly defined metrics. Each metric must specify its required fields, data grain, filters, units, aggregation formula and validation rules.

| Domain | Example KPIs |
| --- | --- |
| Sales | Revenue, order count, sales growth, average order value, average selling price |
| Finance | Gross profit, gross margin, net profit and ROI when the required cost data exists |
| Customer | Repeat purchase rate, retention, churn and customer acquisition cost when definable |
| Marketing | Conversion rate, ROAS and campaign ROI when attribution and spend data exist |
| Operations | Processing time, defect rate and productivity when appropriate inputs exist |
| Supply chain | On-time delivery rate, lead time and inventory turnover when supported |

For the MVP, prioritize sales and profitability metrics. Other domain metrics are candidates for later expansion. A KPI must be reported as unavailable if required inputs or agreed definitions are missing.

## Explainability and Audit Trail

Explainability is a core requirement, not an optional add-on. The application will show what it did, why a method was chosen, how results were calculated and what evidence supports each conclusion.

### Analysis execution log

Every analytical step should record:

- Run ID, project ID, dataset version, operation ID and timestamp.
- Operation, execution status and concise rationale.
- Input columns, filters, parameters and data grain.
- Actual executed Python code or SQL query, or the versioned function and parameters used.
- Input/output row counts, changed values and before/after summaries where applicable.
- Computed results, supporting evidence, warnings and validation outcomes.
- Output artifact references, library versions and reproducibility information.

Logs must be created by the execution layer at the time operations run, not invented by an LLM after the fact. Failed, skipped and cancelled operations must also be recorded. Sensitive values and credentials must be excluded from logs.

### Methodology inspector

Users should be able to expand an analytical step to inspect its method, rationale, inputs, formulas, code, result and limitations. Significant transformations must be reviewable and reversible through data versioning; the original upload remains unchanged.

### KPI calculation inspector

For example, an aggregate profit margin is calculated as:

```text
Profit Margin (%) = Total Profit / Total Revenue × 100
```

```sql
SELECT
    SUM(profit) AS total_profit,
    SUM(revenue) AS total_revenue,
    100.0 * SUM(profit) / NULLIF(SUM(revenue), 0) AS profit_margin_pct
FROM cleaned_sales;
```

This is illustrative SQL, not code already executed by the application. The actual metric definition must confirm what revenue and profit represent, whether returns and taxes are included, and whether the input data is at a valid transaction grain. A zero denominator produces an undefined metric rather than an invented percentage.

### Evidence-backed insight cards

Each business insight should have a stable identifier and include:

| Field | Description |
| --- | --- |
| Finding | What was observed |
| Method | How the finding was obtained |
| Evidence | Links to computed tables, charts, queries and relevant data |
| Business significance | Why the finding matters |
| Impact | Observed or estimated impact, with assumptions and units |
| Evidence strength | Support level based on stated criteria, not an invented probability |
| Limitations | Missing information, confounders and uncertainty |
| Recommendation | Suggested response and rationale |
| Success metric | KPI or outcome to monitor if the action is adopted |

Business hypotheses should be classified as **supported**, **not supported** or **insufficient evidence**. Association is not automatically causation. Financial contributions must not be added together unless their decomposition avoids double-counting.

## Example Business Investigation

**Business question:** Why is our profit decreasing even though our revenue is increasing?

The following is a hypothetical demonstration, not a real dataset analysis.

| KPI | Previous period | Current period | Change |
| --- | ---: | ---: | ---: |
| Revenue | INR 10,00,000 | INR 12,00,000 | +20% |
| Total costs | INR 8,00,000 | INR 10,30,000 | +28.75% |
| Profit | INR 2,00,000 | INR 1,70,000 | -15% |
| Profit margin | 20.00% | 14.17% | -5.83 percentage points |

The initial finding is that total costs increased by INR 2,30,000 while revenue increased by only INR 2,00,000, resulting in a profit decline of INR 30,000. This accounting explanation is not sufficient to identify the operational reasons for the increase in costs.

The investigation would then evaluate hypotheses such as:

| Hypothesis | Planned investigation | Example action if supported |
| --- | --- | --- |
| Higher discounts reduced margins | Compare discount bands, unit economics and product mix | Test targeted discount limits |
| Operating costs increased | Compare cost categories and changes over time | Review the highest-growth expenses |
| Lower-margin products gained share | Decompose product mix and margin changes | Evaluate promotion of higher-margin products |
| Supplier costs increased | Compare historical unit costs if available | Review sourcing and contract terms |

The report would show computed evidence, limitations and a prioritized action plan. It would not claim that any of the above hypotheses are established causes without appropriate evidence.

## Reports and Deliverables

The MVP is designed to generate five principal outputs:

| Output | Contents | Proposed format |
| --- | --- | --- |
| Cleaned Dataset | Validated and transformed data with approved engineered features | CSV |
| Data Analysis Report | Dataset profile, cleaning summary, statistics, charts, key findings and limitations | PDF / Web |
| Business Intelligence Report | Business question, KPIs, hypotheses, evidence, potential drivers and recommendations | PDF / Web |
| Business Action Plan | Priorities, suggested actions, dependencies, risks and measurable success criteria | PDF / Web |
| Analysis Audit Report | Dataset versions, execution logs, Python/SQL, formulas, methodology and validation records | JSON / Markdown / PDF |

Where feasible, reproducibility exports should include a manifest and versioned scripts or notebooks. Any unavailable artifacts or partially completed analyses should be clearly identified.

## Proposed System Architecture

```mermaid
flowchart TD
    UI[React Analytics Workspace] --> API[FastAPI Backend]
    API --> ORCH[Workflow Orchestrator]
    ORCH --> DA[Data Analyst Engine]
    ORCH --> BA[Business Analyst Engine]
    ORCH --> BI[Business Intelligence Engine]
    ORCH <--> AI[LLM Planning and Explanation]
    DA --> EXEC[Controlled Python and SQL Execution]
    BA --> EXEC
    BI --> EXEC
    EXEC <--> DATA[Versioned Dataset Storage]
    EXEC --> VAL[Validation and Evidence Registry]
    ORCH --> AUDIT[Audit Event Store]
    EXEC --> AUDIT
    VAL --> AUDIT
    VAL --> REPORT[Report Generation]
    AUDIT --> REPORT
    REPORT --> UI
```

### Architectural principle

The LLM interprets questions, proposes structured analytical plans and explains computed results. Deterministic Python and SQL tools perform calculations. A validation layer checks outputs and connects report claims to actual evidence.

LLM-generated plans are untrusted until validated against available fields, allowed operations and resource limits. Prefer prebuilt, parameterized analytical functions and read-only SQL in the MVP. Any arbitrary generated code execution must be isolated in a restricted sandbox; do not execute it directly on the application server.

## Proposed Technology Stack

| Layer | Proposed technology |
| --- | --- |
| Frontend | React, Tailwind CSS |
| Backend | Python, FastAPI |
| Project metadata and audit storage | SQLite initially |
| Tabular data processing | Pandas, NumPy, openpyxl |
| Feature engineering | Pandas, scikit-learn where appropriate |
| Statistical analysis | SciPy, statsmodels where needed |
| Analytical SQL | DuckDB |
| Visualization | Plotly |
| AI integration | Configurable LLM API with structured tool calls |
| Report generation | ReportLab or HTML-to-PDF pipeline |
| Dataset storage | Versioned local storage initially |
| Testing | pytest and frontend test tooling |
| Version control | Git and GitHub |
| Deployment | Docker-based deployment after local MVP validation |

Technology choices are provisional and may evolve during implementation.

## Proposed Repository Structure

```text
stratiq-ai/
├── frontend/                   # React application
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── services/
│       └── hooks/
├── backend/                    # FastAPI application
│   └── app/
│       ├── api/
│       ├── core/               # Settings and orchestration
│       ├── engines/
│       │   ├── data_analyst/
│       │   ├── business_analyst/
│       │   └── business_intelligence/
│       ├── execution/          # Controlled Python and SQL tools
│       ├── metrics/            # KPI definitions and calculations
│       ├── audit/              # Execution logs and evidence registry
│       ├── validation/         # Data and result checks
│       ├── reports/
│       └── storage/
├── data/
│   └── samples/                # Public or synthetic demo datasets
├── docs/                       # Architecture and methodology documentation
├── tests/                      # Unit, integration and end-to-end tests
├── .env.example                # Safe configuration template (no credentials)
├── .gitignore
└── README.md
```

This is the target structure, not a claim that these files or directories currently exist.

## Development Roadmap

### Phase 1 — Application Foundation

- [ ] Create repository and project structure.
- [ ] Design dashboard and analysis workspace using clearly labeled demo data.
- [ ] Implement CSV/XLSX ingestion, project storage and dataset versioning.
- [ ] Implement data profiling and schema review.
- [ ] Establish audit-event and evidence-record schemas.

### Phase 2 — Automated Data Analyst

- [ ] Implement safe cleaning operations and user approval for significant changes.
- [ ] Implement feature engineering with formula documentation.
- [ ] Implement descriptive statistics and exploratory analysis.
- [ ] Implement interactive visualizations and data validation.
- [ ] Generate downloadable Data Analysis Reports and cleaned datasets.

### Phase 3 — Business Analyst and Business Intelligence

- [ ] Accept natural language business questions and business context.
- [ ] Define a structured, validated analysis-planning interface.
- [ ] Build sales and profitability KPI definitions and calculations.
- [ ] Execute targeted investigations and evaluate hypotheses.
- [ ] Implement KPI dashboard, performance comparisons and drill-downs.
- [ ] Generate evidence-backed insights, recommendations and action plans.
- [ ] Generate Business Intelligence Reports.

### Phase 4 — Explainability, Verification and MVP Release

- [ ] Integrate execution logs throughout all analytical modules.
- [ ] Implement methodology, Python/SQL and KPI calculation inspectors.
- [ ] Link every report finding to computed evidence and dataset versions.
- [ ] Implement reproducibility exports, error handling and security controls.
- [ ] Test with public or synthetic business datasets and manually verified expected outputs.
- [ ] Deploy a demonstrable MVP and collect pilot-user feedback.

### Beyond the MVP

- [ ] Multi-table datasets, relational modeling and live database/API connectors.
- [ ] Predictive analytics, demand forecasting and customer churn modeling.
- [ ] What-if analysis, scenario simulation and decision optimization.
- [ ] Conversational follow-up analysis and advanced agent orchestration.
- [ ] Automated anomaly detection, KPI alerts and continuous monitoring.
- [ ] Industry-specific metric libraries and business health assessments.
- [ ] Recommendation tracking, experiments and impact measurement.
- [ ] Authentication, tenant isolation, team workspaces and enterprise deployment.
- [ ] Commercial subscriptions and API access, subject to validation of demand.

## Testing and Success Criteria

The MVP should be evaluated against manually verified reference datasets and known expected outputs. Proposed acceptance criteria:

| Area | Acceptance criterion |
| --- | --- |
| Ingestion | Valid CSV/XLSX files load correctly; malformed or oversized inputs fail safely |
| Data integrity | Original datasets remain unchanged; cleaning is documented and reversible |
| Feature engineering | Generated values match independently verified formulas |
| KPI accuracy | Counts and sums reconcile with reference calculations; rounding tolerances are documented |
| Statistical validity | Methods check relevant assumptions and report sample size and limitations |
| Business investigation | Hypotheses link to evidence and missing inputs are acknowledged |
| Transparency | Every reported numerical finding traces to a successful recorded execution |
| Reproducibility | The same versioned data, code and parameters reproduce deterministic results |
| Export | Reports and datasets match the displayed analysis version |
| Security | File handling, query controls and isolation pass relevant security tests |

Additional pilot metrics include analysis time saved, cost per completed analysis, usability, repeat usage and customer willingness to pay. These are evaluation targets, not existing traction or performance claims.

## Security and Analytical Integrity

- Never fabricate data, metrics, evidence, execution logs or business findings.
- Preserve original datasets and record all transformations.
- Avoid automatic deletion or imputation of critical business data without justified rules and review.
- Treat missing values as missing, not zero, unless the business definition explicitly supports it.
- Distinguish descriptive findings, associations, causal conclusions, assumptions and estimates.
- Verify numerical claims against actual computation before report generation.
- Apply file type and size checks, restricted execution, query validation and resource limits.
- Treat uploaded text and dataset contents as untrusted data, not executable instructions.
- Keep API keys and credentials server-side, outside Git history.
- Minimize sensitive data sent to external AI providers; disclose provider processing and obtain appropriate consent before using sensitive datasets.
- Avoid committing private datasets, generated reports, credentials or personal information to the repository.
- Require proper authentication, access control and tenant isolation before any multi-user deployment with private data. Until then, use the MVP locally with public or synthetic data.
- Present recommendations as decision support requiring appropriate human judgment.

## Long-Term Vision

StratIQ AI aims to evolve into a Virtual AI Business Intelligence Department that helps organizations move beyond descriptive reporting toward diagnostic, predictive and prescriptive analytics.

Its proposed product differentiation is the integration of professional analytical methods, natural language business investigations, evidence-backed recommendations and execution-level transparency in a unified workspace.

Potential users include small and medium-sized businesses, startups, analysts, consultants and business teams. A focused retail and e-commerce MVP will help validate the approach before expanding to other industries.

The ultimate goal is to help organizations understand what happened, investigate why it happened, evaluate what they should do and, in later versions, monitor whether their actions work.

## Getting Started

This README defines the initial project scope. Application source code and runnable setup instructions are not yet provided.

To begin development:

1. Create a GitHub repository named `stratiq-ai`.
2. Add this README.md to the repository root.
3. Initialize the frontend and backend using the proposed repository structure.
4. Add a `.gitignore` and safe `.env.example` before integrating an AI provider or uploading data.
5. Start with a public or synthetic retail dataset and work through the development roadmap.

Installation commands, environment variables, API documentation and deployment instructions should be added as their corresponding implementations become available.

## Contributing

Contributions and feedback are welcome once the implementation begins. Proposed contributions should include clear documentation, reproducible tests and evidence for analytical changes. Do not submit confidential datasets, credentials or personally identifiable information.

## License

A license has not yet been selected. The MIT License is suggested if the owner wishes to publish an open-source version. Add a `LICENSE` file only after deciding the licensing terms. Until a license is granted, no general permission to reuse the code should be assumed.

---

**StratIQ AI — Analyze with intelligence. Decide with evidence. Act with clarity.**

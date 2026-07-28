# AML & Fraud Detection Command Center

## Overview

A comprehensive anti-money laundering and fraud detection command center built on Snowflake. Provides real-time visibility into suspicious transactions, customer risk profiles, fraud alerts, behavior anomaly detection, and SAR monitoring — all from your existing transaction and customer data.

## How It Works

This app connects directly to your existing transaction, risk scoring, and alert tables via Snowflake's secure reference binding. All analytics run inside the application's own database — no external objects are created, and no data leaves your environment.

The app includes an **interactive column mapping step** — your tables can have any column names. The setup wizard lets you map your columns to the expected fields. Exact-match columns are auto-detected.

## Features

- **Executive Dashboard** — KPIs for total transactions, suspicious activity, fraud exposure, and high-risk customers with daily trend charts
- **Fraud Analysis** — Risk score distributions, severity breakdowns, top fraud reasons with horizontal bar visualizations
- **Customer Risk Scoring** — Risk levels (HIGH/MEDIUM/LOW), country analysis, top risky customers ranked by score
- **Real-Time Alerts** — Alert dispatch tracking, severity filtering, fraud reason distribution, status-based filtering
- **Behavior Profiling** — Customer behavior baselines, standard deviation analysis, anomaly detection thresholds
- **SAR Monitoring** — Alert-to-case-to-SAR funnel visualization, critical alert tracking, weekly trends

## Consumer Setup

1. **Install the application** from the Marketplace listing
2. **Bind table references** — grant SELECT on your transaction, risk, alert, and behavior tables
3. **Map your columns** — use the sidebar to map your column names to the expected fields. Exact-match columns are auto-detected.
4. **Open the Streamlit dashboard** — analytics are immediately available

No CREATE DATABASE or CREATE WAREHOUSE privileges are required. Column names do not need to match exactly — the app provides an interactive mapping step.

## Required Data

This app connects to **your** existing fraud/AML data via table references:

| Reference | Data Needed |
|-----------|-------------|
| Suspicious Transactions | Transaction records flagged as suspicious with amounts, types, merchant info, countries, fraud reasons, severities |
| Customer Risk Scores | Customer risk profiles with scores (0-100), risk levels, transaction volumes, cross-border counts |
| Fraud Summary KPIs | Aggregate metrics: total transactions, suspicious count, fraud percentage, high-risk customer count, total flagged amount |
| Fraud Alerts | Alert records with severities, statuses, fraud reasons, dispatch tracking |
| Customer Behavior Profiles | Behavior baselines: average amounts, standard deviations, common countries, active hours |
| Transactions (Silver) | Base transaction records with identifiers, amounts, and timestamps for trend analysis |

Column names do not need to match any specific convention. The app's column mapping wizard handles translation between your schema and the expected analytics model.

## Data Quality

The app handles missing or NULL data gracefully:
- Tabs with unavailable data show informative messages rather than errors
- Optional columns (if not mapped) disable only the relevant visualizations
- KPI cards show "--" when metrics are not yet available

## Data Privacy

- Data never leaves your account — all processing occurs within your Snowflake environment
- The app requests only SELECT privileges on your tables
- No data is copied, stored, or transmitted externally

## Version History

- **1.0** — Initial marketplace release

## Support

For issues or questions, contact Boolean Data at support@booleandata.io

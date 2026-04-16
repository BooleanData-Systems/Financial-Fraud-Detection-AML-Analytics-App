# AML & Fraud Detection Command Center

AI-Powered Financial Crime Detection accelerator built on Snowflake, Streamlit, and Cortex AI.

## Overview

Real-time visibility into suspicious transactions, customer risk profiles, fraud alerts, and SAR monitoring — all from your existing transaction data.

### Key Features

- **Executive Dashboard** — KPIs for total transactions, suspicious activity, fraud exposure, and high-risk customers
- **Fraud Analysis** — Risk score distributions, severity breakdowns, top fraud reasons
- **Customer Risk Scoring** — Risk levels (HIGH/MEDIUM/LOW), country analysis, top risky customers
- **Real-Time Alerts** — Alert dispatch tracking, severity filtering, fraud reason distribution with donut chart
- **Behavior Profiling** — Customer behavior baselines, anomaly detection thresholds
- **SAR Monitoring** — Alert-to-case-to-SAR funnel, critical alert tracking, weekly trends

## Setup

### Required Table References

After installing, bind your tables in Snowsight or via SQL.

#### 1. Suspicious Transactions (Required)

| Column | Type | Description |
|--------|------|-------------|
| TRANSACTION_ID | VARCHAR | Unique transaction identifier |
| ACCOUNT_ID | VARCHAR | Account identifier |
| CUSTOMER_ID | VARCHAR | Customer identifier |
| TRANSACTION_AMOUNT | NUMBER | Transaction amount |
| TRANSACTION_TYPE | VARCHAR | Type of transaction |
| TRANSACTION_TIMESTAMP | TIMESTAMP | When transaction occurred |
| MERCHANT_CATEGORY | VARCHAR | Merchant category code/name |
| TRANSACTION_COUNTRY | VARCHAR | Country where transaction occurred |
| CUSTOMER_COUNTRY | VARCHAR | Customer home country |
| IS_CROSS_BORDER | BOOLEAN | Cross-border flag |
| FRAUD_FLAG | BOOLEAN | Whether flagged as fraud |
| FRAUD_REASON | VARCHAR | Reason(s) for flagging |
| ALERT_SEVERITY | VARCHAR | CRITICAL, HIGH, or MEDIUM |
| CREATED_AT | TIMESTAMP | Record creation time |

#### 2. Customer Risk Scores (Required)

| Column | Type | Description |
|--------|------|-------------|
| CUSTOMER_ID | VARCHAR | Customer identifier |
| FULL_NAME | VARCHAR | Customer name |
| COUNTRY_CODE | VARCHAR | Country code |
| TOTAL_TRANSACTIONS | NUMBER | Total transaction count |
| SUSPICIOUS_TRANSACTIONS | NUMBER | Suspicious transaction count |
| TOTAL_VOLUME | NUMBER | Total transaction volume |
| MAX_TXN_AMOUNT | NUMBER | Maximum single transaction |
| DISTINCT_COUNTRIES | NUMBER | Countries transacted in |
| CROSS_BORDER_COUNT | NUMBER | Cross-border transactions |
| HIGH_RISK_MERCHANT_COUNT | NUMBER | High-risk merchant transactions |
| RISK_SCORE | NUMBER | Risk score (0-100) |
| RISK_LEVEL | VARCHAR | HIGH, MEDIUM, or LOW |
| LAST_UPDATED | TIMESTAMP | Last calculation time |

#### 3. Fraud Summary KPIs (Required)

| Column | Type | Description |
|--------|------|-------------|
| TOTAL_TRANSACTIONS | NUMBER | Total transaction count |
| TOTAL_SUSPICIOUS_TRANSACTIONS | NUMBER | Flagged transaction count |
| FRAUD_PERCENTAGE | NUMBER | Fraud rate percentage |
| HIGH_RISK_CUSTOMERS | NUMBER | High-risk customer count |
| TOTAL_SUSPICIOUS_AMOUNT | NUMBER | Total flagged amount |

#### 4. Fraud Alerts (Required)

| Column | Type | Description |
|--------|------|-------------|
| ALERT_ID | VARCHAR | Unique alert identifier |
| TRANSACTION_ID | VARCHAR | Linked transaction |
| CUSTOMER_ID | VARCHAR | Linked customer |
| ALERT_SEVERITY | VARCHAR | CRITICAL, HIGH, or MEDIUM |
| FRAUD_REASON | VARCHAR | Reason for alert |
| TRANSACTION_AMOUNT | NUMBER | Transaction amount |
| ALERT_TIMESTAMP | TIMESTAMP | When alert was created |
| ALERT_STATUS | VARCHAR | SENT, PENDING, etc. |
| DISPATCH_ATTEMPTS | NUMBER | Number of dispatch attempts |
| LAST_DISPATCH_TS | TIMESTAMP | Last dispatch time |

#### 5. Customer Behavior Profiles (Required)

| Column | Type | Description |
|--------|------|-------------|
| CUSTOMER_ID | VARCHAR | Customer identifier |
| AVG_TRANSACTION_AMOUNT | NUMBER | Average transaction amount |
| STDDEV_TRANSACTION_AMOUNT | NUMBER | Std deviation of amounts |
| MOST_COMMON_COUNTRY | VARCHAR | Most frequent country |
| ACTIVE_HOURS_START | NUMBER | Typical start hour |
| ACTIVE_HOURS_END | NUMBER | Typical end hour |
| LAST_UPDATED | TIMESTAMP | Last profile update |

#### 6. Transactions Silver (Required)

| Column | Type | Description |
|--------|------|-------------|
| TRANSACTION_ID | VARCHAR | Unique transaction identifier |
| TRANSACTION_AMOUNT | NUMBER | Transaction amount |
| TRANSACTION_TIMESTAMP | TIMESTAMP | When transaction occurred |

#### 7. ML Fraud Predictions (Optional)

ML model prediction outputs for fraud scoring.

### Binding References

```sql
CALL <app_name>.CONFIG.REGISTER_SINGLE_REFERENCE(
  'SUSPICIOUS_TRANSACTIONS_TABLE', 'ADD',
  SYSTEM$REFERENCE('TABLE', 'your_db.your_schema.suspicious_transactions', 'PERSISTENT', 'SELECT'));

CALL <app_name>.CONFIG.REGISTER_SINGLE_REFERENCE(
  'CUSTOMER_RISK_SCORE_TABLE', 'ADD',
  SYSTEM$REFERENCE('TABLE', 'your_db.your_schema.customer_risk_score', 'PERSISTENT', 'SELECT'));

CALL <app_name>.CONFIG.REGISTER_SINGLE_REFERENCE(
  'FRAUD_SUMMARY_KPIS_TABLE', 'ADD',
  SYSTEM$REFERENCE('TABLE', 'your_db.your_schema.fraud_summary_kpis', 'PERSISTENT', 'SELECT'));

CALL <app_name>.CONFIG.REGISTER_SINGLE_REFERENCE(
  'FRAUD_ALERTS_TABLE', 'ADD',
  SYSTEM$REFERENCE('TABLE', 'your_db.your_schema.fraud_alerts', 'PERSISTENT', 'SELECT'));

CALL <app_name>.CONFIG.REGISTER_SINGLE_REFERENCE(
  'CUSTOMER_BEHAVIOR_PROFILE_TABLE', 'ADD',
  SYSTEM$REFERENCE('TABLE', 'your_db.your_schema.customer_behavior_profile', 'PERSISTENT', 'SELECT'));

CALL <app_name>.CONFIG.REGISTER_SINGLE_REFERENCE(
  'TRANSACTIONS_SILVER_TABLE', 'ADD',
  SYSTEM$REFERENCE('TABLE', 'your_db.your_schema.transactions_silver', 'PERSISTENT', 'SELECT'));

CALL <app_name>.CONFIG.REGISTER_SINGLE_REFERENCE(
  'ML_FRAUD_PREDICTIONS_TABLE', 'ADD',
  SYSTEM$REFERENCE('TABLE', 'your_db.your_schema.ml_fraud_predictions', 'PERSISTENT', 'SELECT'));
```

## Privileges

| Privilege | Required | Purpose |
|-----------|----------|---------|
| CREATE DATABASE | Yes | Creates internal analytics schemas |
| EXECUTE TASK | Yes | Schedules automated data refresh |

## Data Privacy

- Data never leaves your account — all processing occurs within your Snowflake environment
- The app requests only SELECT privileges on your tables
- No data is copied, stored, or transmitted externally

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-04 | Initial Marketplace release |

📌 README.md — Risk Compliance Dashboard (Snowflake + Power BI + GCS)
🚀 Project Overview

This project delivers an end-to-end Risk & Compliance Analytics System built using:

Snowflake – Data warehousing, staging, core modeling, marts

Google Cloud Storage (GCS) – External storage + data ingestion

Power BI – Business intelligence dashboards

RBAC – Role-based access for BI users

The goal: provide a unified view of account activity, risk alerts, compliance flags, audits, overdue tax filings, KYC gaps, and regulatory submissions.

📂 Project Architecture
1. Data Ingestion

Source CSV files stored in Google Cloud Storage bucket

Snowflake STORAGE INTEGRATION + STAGE pointing to GCS

COPY INTO loads all staging tables:

Branches

Employees

Accounts

Transactions

Compliance Flags

Audit Logs

Tax Filings

Invoices

KYC

Sanctions List

Alerts

Risk Scoring Rules

Regulatory Reports

🗄️ Snowflake Layers
1️⃣ Staging Layer (STG_)

Raw tables loaded directly from CSV.
Example:
STG_ACCOUNTS, STG_TRANSACTIONS, STG_COMPLIANCE_FLAGS, etc.

All are varchar-based to ensure ingestion never breaks.

2️⃣ Core Layer (CORE_)

Cleansed + typed + relational model with PK/FK constraints.

Examples:

CORE_ACCOUNTS

CORE_TRANSACTIONS

CORE_COMPLIANCE_FLAGS

CORE_TAX_FILINGS

CORE_INVOICES

CORE_KYC_DOCUMENTS

CORE_REGULATORY_REPORTS

Includes type casting:

TRY_TO_DATE

TRY_TO_DECIMAL

TRY_TO_BOOLEAN

3️⃣ Data Marts (MART_)

Analytical objects used by Power BI:

✔ Active Accounts Summary

MART_ACTIVE_ACCOUNTS_SUMMARY
Transaction count + total amount for active accounts.

✔ Top 10 Debited Accounts (Last 6 Months)

MART_TOP_10_DEBITED_ACCOUNTS

✔ Compliance Flags Summary

MART_COMPLIANCE_FLAGS_SUMMARY

✔ Audit Summary

MART_ACCOUNT_AUDIT_SUMMARY

✔ Overdue Tax + Unlinked Invoices

MART_OVERDUE_TAX_AND_UNLINKED_INVOICES

✔ KYC + Sanctions Summary

MART_KYC_AND_SANCTIONS_SUMMARY

✔ High Risk Accounts (Risk Weighting Model)

MART_HIGH_RISK_ACCOUNTS_SUMMARY

✔ Regulatory Reporting Summary

MART_REGULATORY_REPORTS_SUMMARY

✔ Consolidated Risk Dashboard

MART_CONSOLIDATED_ACCOUNT_RISK_DASHBOARD

This is the main Power BI source.

⚖️ RBAC & Access Control
Role Created:
BI_ANALYST

Permissions Granted:

Warehouse usage

Database + schema usage

SELECT on all tables & views

Future grants enabled

Assigned to user: MRUNAL67463

📊 Power BI Dashboard

Power BI uses the MART_ views as a direct Snowflake source.

Key visuals include:

High risk account ranking

Alerts trend

KYC compliance gaps

Sanctions matches

Audit findings distribution

Region-wise operational risks

Tax + invoice overdue tracking

📎 Author

Mrunal Raskar
Snowflake | Power BI | Data Engineering | GCP
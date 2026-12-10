Subscription Growth & 6-Month LTV Optimisation Engine

An end-to-end data science, SQL warehousing, and statistical experimentation project evaluating user acquisition unit economics, early behavioural conversion drivers, and 6-month Lifetime Value (LTV) across a simulated cohort of 10,000 freemium users.
📊 Live Executive Dashboard: View Interactive Looker Studio Report https://datastudio.google.com/reporting/814a26f6-c75b-4e13-914e-419e3d602746

Business Problem & Objectives

Consumer subscription businesses rely on efficient acquisition spend and strong week-one onboarding engagement to maximise 6-month Lifetime Value (LTV). This project addresses three core commercial questions:
1. Channel Unit Economics: Which acquisition channels generate the highest 6-month LTV and strongest Return on Ad Spend (ROAS)?
2. Conversion Propensity Modelling: Which early user behaviours best predict paid subscription conversion?
3. Paywall Experimentation: Does a redesigned paywall variant deliver a statistically significant lift in conversion rate?

Tech Stack

• Data Warehousing & SQL: Google BigQuery
• Data Engineering & Machine Learning: Python (pandas, numpy, scikit-learn, SciPy)
• Business Intelligence & Visualisation: Looker Studio

Key Findings & Commercial Recommendations

• Reallocate Paid Acquisition Spend: Cohort analysis in BigQuery revealed that users acquired via Organic and Google Ads generate substantially higher 6-month LTV (£) than TikTok users, driven by stronger first-week feature engagement (notes_created_7d).
	• Recommendation: Shift 20% of paid social budget from TikTok toward Google Ads to improve overall ROAS.
• Optimise Week-One Activation (0.75 ROC-AUC): A Logistic Regression classifier identified notes_created_7d and paywall_views_7d as the strongest behavioural predictors of paid conversion.
	• Recommendation: Introduce an interactive onboarding checklist prompting new users to create at least 3 notes within their first 48 hours.
• Roll Out New Paywall Design (p < 0.05): A two-sample t-test evaluating a 10,000-user A/B experiment confirmed a statistically significant +2.5 percentage point conversion lift (p < 0.05).
	• Recommendation: Roll out the new paywall variant to 100% of users.

Data Quality & Root-Cause Iteration Log

• Anomaly Detected: During initial BI validation (v1_initial_dashboard_flat_anomaly.pdf), the daily signup time series displayed an unnatural flat plateau (~55–58 signups/day) caused by uniform date spacing in the initial data generation script.
• Root-Cause Remediation: Refactored the Python pipeline to model realistic organic growth and daily variance, overwrote the production table in Google BigQuery, and refreshed the downstream Looker Studio pipeline (v2_final_executive_dashboard.pdf) to verify the corrected growth curve.

Repository Structure

Show Code
Download diagram SVG

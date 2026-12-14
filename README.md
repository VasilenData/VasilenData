[![Vasilen Kanchev, Data Engineer: data systems with proof](assets/banner.svg)](https://vasilendata.github.io/)

**Data Engineer & Analytics Engineer · Python, SQL, dbt, PostgreSQL, AWS · Porto, Portugal · EU citizen, open to remote**

I build pipelines for numbers that change after they're reported: a chargeback that reverses a creator's earnings, a company that restates last year's revenue, a usage event that arrives late, a bad correction that must never reach a dashboard.

At Gosian Media I built the reporting app the whole agency runs on: earnings, chargebacks, PPV unlock rates, fan LTV, chatter pay and quotas for 140 creators on 6 platforms, refreshed every 8 hours. Python and dbt on PostgreSQL (AWS RDS, Docker) replaced 30+ spreadsheets and days of manual payroll. After a year I was promoted to Chief Revenue Officer (80+ staff), and I still own the data stack. Now looking for a dedicated Data Engineer or Analytics Engineer role.

[Portfolio](https://vasilendata.github.io/) · [Data Engineer CV](https://vasilendata.github.io/vasilen-kanchev-cv.pdf) · [Analytics Engineer CV](https://vasilendata.github.io/vasilen-kanchev-cv-analytics.pdf) · [LinkedIn](https://www.linkedin.com/in/vasilenkanchev/) · [Email](mailto:vasilen.business@gmail.com)

### Restatement Radar · which figures did companies change after reporting them?
dbt/DuckDB pipeline over **25.8M values from every SEC 10-K and 10-Q** filed 2025 Q1 to 2026 Q3, with 0 rows dropped. It finds **56,822 material changes at 4,101 companies**, such as DuPont's 2024 revenue recast after a spin-off. A weekly rebuild publishes only if 5 quality gates pass, the SEC API confirms 92 of 100 sampled changes, and a re-run in BigQuery's free sandbox matches DuckDB on all 15 checks.

[Explore the changes](https://vasilendata.github.io/restatement-radar/) · [Code](https://github.com/VasilenData/restatement-radar)

### Meterwork · why did this charge change?
FastAPI/PostgreSQL usage-billing API, **live on Render + Neon free tiers** with synthetic accounts. Late or corrected events regenerate statements that match independent SQL across **72 revisions and 24 accounts**, and a retry after a worker crash is never charged twice. Connection pooling lifted a 120 req/s ceiling to 320; load shedding held p95 at 44 ms at 480 req/s.

[Try it live](https://meterwork.onrender.com/) (the first visit can take a minute to wake) · [See the reconciliation](https://vasilendata.github.io/usage-metering-platform/#reconciliation) · [Code](https://github.com/VasilenData/usage-metering-platform)

### NYC Taxi · keep the last good report when a load fails
Dagster/dbt/DuckDB pipeline over **31.6M historical trips**. Eight reporting views switch to a validated release in one transaction, so a failed load keeps the last good one; publication fell from 11.4 s to 0.35 s (median of 3 runs). **259 tests.** A 30-day scheduled replay caught GitHub's cron launching runs a median 9.2 h late, so the checker now tells scheduler delay apart from pipeline failure.

[Results](https://vasilendata.github.io/projects/nyc-taxi/) · [Code](https://github.com/VasilenData/nyc-taxi-data-platform) · [Operating history](https://github.com/VasilenData/nyc-taxi-data-platform/blob/main/docs/OPERATING_HISTORY.md)

**More:** [run one proof per project](https://vasilendata.github.io/proof/) · [Gosian case study](https://vasilendata.github.io/gosian/) · [NoticeBridge](https://github.com/VasilenData/noticebridge-data-platform) (EU procurement notice corrections) · [Finance Mart](https://github.com/VasilenData/ecommerce-finance-mart)

**Open source:** [merged pull request in dbt Labs' official docs](https://github.com/dbt-labs/docs.getdbt.com/pull/10310) on how dbt log timestamps differ in time zone and precision by log format.

**Tools:** Python, SQL, dbt, PostgreSQL, AWS RDS, Docker, Tableau, Excel. **Also built with:** BigQuery, Dagster, DuckDB, Kafka, Spark, FastAPI, pytest, GitHub Actions.

<sub>Project code is AI-assisted and uses public or synthetic data. Demos and free-tier services are labelled and do not imply production use.</sub>

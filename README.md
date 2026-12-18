[![Vasilen Kanchev, Data Engineer: data systems with proof](assets/banner.svg)](https://vasilendata.github.io/)

**Data Engineer & Analytics Engineer · Python, SQL, dbt, PostgreSQL, AWS · Porto, Portugal · EU citizen, open to remote**

I build pipelines for numbers that change after they're reported: a chargeback that reverses a creator's earnings, a company that restates last year's revenue, a usage event that arrives late, a bad correction that must never reach a dashboard.

At Gosian Media I built the reporting app the whole agency runs on: earnings, chargebacks, PPV unlock rates, fan LTV, chatter pay and quotas for 140 creators on 6 platforms, refreshed every 8 hours. Python and dbt on PostgreSQL (AWS RDS, Docker) replaced 30+ spreadsheets and days of manual payroll. After a year I was promoted to Chief Revenue Officer (80+ staff), and I still own the data stack. Now looking for a dedicated Data Engineer or Analytics Engineer role.

[Portfolio](https://vasilendata.github.io/) · [Data Engineer CV](https://vasilendata.github.io/vasilen-kanchev-cv.pdf) · [Analytics Engineer CV](https://vasilendata.github.io/vasilen-kanchev-cv-analytics.pdf) · [LinkedIn](https://www.linkedin.com/in/vasilenkanchev/) · [Email](mailto:vasilen.business@gmail.com)

### Restatement Radar · which figures did companies change after reporting them?
dbt/DuckDB pipeline over **25.8M values from every SEC 10-K and 10-Q** filed 2025 Q1 to 2026 Q3, with 0 rows dropped. It finds **56,822 changes of 0.5% or more at 4,101 companies**, such as DuPont's 2024 revenue recast after a spin-off. Each fact keeps every reported version; the incremental build matches a full rebuild over 7.4M rows. A weekly rebuild publishes only if 5 quality gates pass, the SEC API confirms 92 of 100 sampled changes, and the same dbt project, built on a Snowflake free trial from all 25.8M raw rows, matches DuckDB on all 16 checks, row fingerprints included (a BigQuery port matches on 15 of 15).

[Explore the changes](https://vasilendata.github.io/restatement-radar/) · [Code](https://github.com/VasilenData/restatement-radar) · [Data model](https://github.com/VasilenData/restatement-radar/blob/main/docs/DATA_MODEL.md) · [Write-up](https://vasilendata.github.io/writing/restatements/)

### Meterwork · why did this charge change?
FastAPI/PostgreSQL usage-billing API, **live on Render + Neon free tiers** with synthetic accounts. Late or corrected events regenerate statements that match independent SQL across **72 revisions and 24 accounts**, and a retry after a worker crash is never charged twice. A load test traced a 120 req/s ceiling to 3.2 new database connections per request; a tenant-safe pool lifted it to 320, and load shedding held p95 at 44 ms at 480 req/s.

[Try it live](https://meterwork.onrender.com/) (the first visit can take a minute to wake) · [See the reconciliation](https://vasilendata.github.io/usage-metering-platform/#reconciliation) · [Code](https://github.com/VasilenData/usage-metering-platform) · [Data model](https://github.com/VasilenData/usage-metering-platform/blob/main/docs/DATA_MODEL.md) · [Write-up](https://vasilendata.github.io/writing/billing-api-capacity/)

### NYC Taxi · keep the last good report when a load fails
Dagster/dbt/DuckDB pipeline over **31.6M historical trips**. Eight reporting views switch to a validated release in one transaction, so a failed load keeps the last good one; publication fell from 11.4 s to 0.35 s (median of 3 runs). **260+ tests.** A 30-day scheduled replay traced every missed deadline to GitHub's cron launching runs late (median 9.3 h), not the pipeline: all 28 replays that ran matched the warehouse. The checker now tells scheduler delay apart from pipeline failure.

[Results](https://vasilendata.github.io/projects/nyc-taxi/) · [Code](https://github.com/VasilenData/nyc-taxi-data-platform) · [Data model](https://github.com/VasilenData/nyc-taxi-data-platform/blob/main/docs/DATA_MODEL.md) · [Operating history](https://github.com/VasilenData/nyc-taxi-data-platform/blob/main/docs/OPERATING_HISTORY.md)

### Writing
- [GitHub ran my 3-hourly pipeline 28% of the time](https://vasilendata.github.io/writing/github-scheduler/): measuring the scheduler, attributing lateness, and a monitor that republished a 16.8-hour-old export in 47 seconds.
- [56,822 numbers US companies changed after reporting them](https://vasilendata.github.io/writing/restatements/): defining "the same number", a parsing bug that hid real rows, and proving an incremental model.
- [Why my billing API stalled at 120 requests a second](https://vasilendata.github.io/writing/billing-api-capacity/): ruling out CPU and disk, finding connection setup, and making a pool safe for tenants.

**More:** [run one proof per project](https://vasilendata.github.io/proof/) · [Gosian case study](https://vasilendata.github.io/gosian/) · [HN Pulse](https://github.com/VasilenData/hn-pulse) (live dashboard with a self-healing monitor) · [NoticeBridge](https://github.com/VasilenData/noticebridge-data-platform) (EU procurement notice corrections) · [Finance Mart](https://github.com/VasilenData/ecommerce-finance-mart)

**Open source:** [merged pull request in dbt Labs' official docs](https://github.com/dbt-labs/docs.getdbt.com/pull/10310) on how dbt log timestamps differ in time zone and precision by log format.

**Tools:** SQL, Python, dbt, data modeling, data quality testing, PostgreSQL, AWS RDS, Docker, Tableau, Excel. **Also built with:** Snowflake (free trial), BigQuery (sandbox), Dagster, DuckDB, Kafka, Spark, FastAPI, pytest, GitHub Actions.

<sub>Project code is AI-assisted and uses public or synthetic data. Demos and free-tier services are labelled and do not imply production use.</sub>

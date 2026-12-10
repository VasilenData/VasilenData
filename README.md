[![Vasilen Kanchev — Data Engineer. Reliable data, explainable results.](assets/banner.svg)](https://vasilendata.github.io/)

**Data Engineer & Analytics Engineer | Python, SQL, dbt, PostgreSQL, AWS | Reliable revenue & billing data pipelines**

I build Python, SQL and dbt pipelines that keep numbers trustworthy when things go wrong: late data, retries, failed loads and corrections. At Gosian Media I built the daily cash-flow reporting system (in production since October 2026: 30+ spreadsheets into PostgreSQL on AWS RDS, 10+ hours of manual entry a week removed). After one year I was promoted to Chief Revenue Officer, where I lead 80+ staff and still own the data stack. I am looking for a dedicated Data Engineer or Analytics Engineer role.

**Porto, Portugal · EU citizen · Full-time remote roles with teams that hire in Portugal.**

[Portfolio](https://vasilendata.github.io/) · [DE CV](https://vasilendata.github.io/vasilen-kanchev-cv.pdf) · [AE CV](https://vasilendata.github.io/vasilen-kanchev-cv-analytics.pdf) · [LinkedIn](https://www.linkedin.com/in/vasilenkanchev/) · [Email](mailto:vasilen.business@gmail.com)

### Meterwork · explain a changed charge
FastAPI/PostgreSQL usage billing. Late or corrected events regenerate statements that match independent SQL across **72 revisions and 24 synthetic accounts**; quotas hold across two workers, and a retry after a worker crash is never charged twice.

[View the result](https://vasilendata.github.io/usage-metering-platform/#reconciliation) · [Inspect the engineering](https://github.com/VasilenData/usage-metering-platform)

### NYC Taxi · preserve valid reporting after failure
Dagster/dbt/DuckDB pipeline over **31.6M historical trips** (141 s full local run). Eight reporting tables publish in one validated transaction, so a failed load keeps the last good release; **246 tests**. A 24-day scheduled replay [measured GitHub's scheduler lag](https://github.com/VasilenData/nyc-taxi-data-platform/blob/main/docs/OPERATING_HISTORY.md). AWS remains undeployed.

[View the result](https://vasilendata.github.io/projects/nyc-taxi/) · [Inspect the engineering](https://github.com/VasilenData/nyc-taxi-data-platform)

### Finance Mart · reproduce a financial close
Python/DuckDB finance marts over **1.07M public invoice lines**, with **124 SQL-to-Excel checks**. Separate synthetic dbt models on DuckDB and PostgreSQL show late corrections and backfills matching full rebuilds, so a month-end close can be reproduced exactly.

[View the result](https://vasilendata.github.io/ecommerce-finance-mart/explorer/) · [Inspect the engineering](https://github.com/VasilenData/ecommerce-finance-mart)

[Run one focused proof per project](https://vasilendata.github.io/proof/) · [Professional case study](https://vasilendata.github.io/gosian/)

**New public-data study:** [NoticeBridge](https://github.com/VasilenData/noticebridge-data-platform) traces real TED procurement corrections through immutable notice history and a [read-only change explorer](https://vasilendata.github.io/noticebridge-data-platform/?notice=789562-2026#explorer). Dated public-data capture with tested interruption and recovery; operating history is still being established.

**Professional tools:** Python, SQL, dbt, PostgreSQL, AWS RDS, Docker, Tableau and Excel. **Also built with:** Dagster, DuckDB, Kafka, Spark, FastAPI, pytest and GitHub Actions.

Project implementation and review are AI-assisted. Local/synthetic exercises and read-only demos are labelled; they do not imply production adoption or independent review.

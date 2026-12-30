[![Vasilen Kanchev, Data Engineer: data systems with proof](assets/banner.svg)](https://vasilendata.github.io/)

**Data Engineer · Analytics Engineer** · Python, SQL, dbt, PostgreSQL · Porto, Portugal · EU citizen, open to remote

I build pipelines for financial numbers that change after they're reported. At Gosian Media I built the reporting app the whole agency runs on (140 creators on 6 platforms, refreshed every 8 hours), then was promoted to Chief Revenue Officer. I still own the data stack.

[Portfolio](https://vasilendata.github.io/) · [Data Engineer CV](https://vasilendata.github.io/vasilen-kanchev-cv.pdf) · [Analytics Engineer CV](https://vasilendata.github.io/vasilen-kanchev-cv-analytics.pdf) · [LinkedIn](https://www.linkedin.com/in/vasilenkanchev/) · [Email](mailto:vasilen.business@gmail.com)

**Still running, checked daily:** [![Restatement Radar](https://img.shields.io/endpoint?url=https%3A%2F%2Fvasilendata.github.io%2Fstatus%2Fbadges%2Fradar.json)](https://vasilendata.github.io/status/) [![Wikipedia revert pipeline](https://img.shields.io/endpoint?url=https%3A%2F%2Fvasilendata.github.io%2Fstatus%2Fbadges%2Fwiki.json)](https://vasilendata.github.io/status/) [![Meterwork](https://img.shields.io/endpoint?url=https%3A%2F%2Fvasilendata.github.io%2Fstatus%2Fbadges%2Fmeter.json)](https://vasilendata.github.io/status/) · [status page](https://vasilendata.github.io/status/)

| Project | What it shows | Links |
|---|---|---|
| **Restatement Radar** | 56,822 SEC figures companies changed after reporting, found in 25.8M values. It flags 160 of the 175 companies that filed an SEC restatement notice (91.4%), and a weekly Airflow 3 DAG publishes only if 7 gates pass. Every change is open data: Parquet and CSV that DuckDB or pandas read straight from the URL, plus a JSON file and an Atom alert feed per company. The same dbt project matches DuckDB on Snowflake (16 of 16 checks); [dbt docs](https://vasilendata.github.io/restatement-radar/lineage/) rebuild weekly. | [Explore](https://vasilendata.github.io/restatement-radar/) · [Use the data](https://github.com/VasilenData/restatement-radar#use-the-data) · [Code](https://github.com/VasilenData/restatement-radar) |
| **Meterwork** | Usage-billing API, live on Render + Neon free tiers, where a smoke test passes 21 of 21 checks. Publishing or revising a statement sends a signed webhook, saved in the same database transaction and retried with backoff. Billed through Stripe in test mode, 40 of 50 accounts match to the cent and the other 10 differ by exactly 1 cent of line rounding. A retried request is never charged twice; pooling lifted capacity from 120 to 320 requests/s. | [Live](https://meterwork.onrender.com/) · [Webhooks](https://github.com/VasilenData/usage-metering-platform/blob/main/docs/WEBHOOKS.md) · [Code](https://github.com/VasilenData/usage-metering-platform) |
| **Wikipedia Streaming** | Kafka and Spark join live Wikipedia edits to revert tags that arrive later. A 90-minute live run, with Spark killed mid-stream and restarted, matched 356 reverts, the same rows a batch recheck of the raw archive finds. A batch job then matched 1,425 of all 1,427 revert tags (99.9%), and the whole run now repeats daily on GitHub Actions. A browser page runs the same join on the live feed and reproduces both recorded runs row for row. | [Watch live](https://vasilendata.github.io/projects/wiki-reverts/live/) · [Results](https://vasilendata.github.io/projects/wiki-reverts/) · [Code](https://github.com/VasilenData/wiki-stream-lakehouse) |

**Writing:** [GitHub ran my pipeline 28% of the time](https://vasilendata.github.io/writing/github-scheduler/) · [56,822 numbers companies changed after reporting](https://vasilendata.github.io/writing/restatements/) · [Why my billing API stalled at 120 requests a second](https://vasilendata.github.io/writing/billing-api-capacity/)

**Open source:** [merged pull request in dbt Labs' official docs](https://github.com/dbt-labs/docs.getdbt.com/pull/10310)

<sub>Project code is AI-assisted and uses public or synthetic data. Free-tier demos are labelled and do not imply production use.</sub>

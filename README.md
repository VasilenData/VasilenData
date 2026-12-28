[![Vasilen Kanchev, Data Engineer: data systems with proof](assets/banner.svg)](https://vasilendata.github.io/)

**Data Engineer · Analytics Engineer** · Python, SQL, dbt, PostgreSQL · Porto, Portugal · EU citizen, open to remote

I build pipelines for financial numbers that change after they're reported. At Gosian Media I built the reporting app the whole agency runs on (140 creators on 6 platforms, refreshed every 8 hours), then was promoted to Chief Revenue Officer. I still own the data stack.

[Portfolio](https://vasilendata.github.io/) · [Data Engineer CV](https://vasilendata.github.io/vasilen-kanchev-cv.pdf) · [Analytics Engineer CV](https://vasilendata.github.io/vasilen-kanchev-cv-analytics.pdf) · [LinkedIn](https://www.linkedin.com/in/vasilenkanchev/) · [Email](mailto:vasilen.business@gmail.com)

| Project | What it shows | Links |
|---|---|---|
| **Restatement Radar** | 56,822 SEC figures companies changed after reporting, found in 25.8M values. The incremental build matches a full rebuild, and the same dbt project matches DuckDB on Snowflake (16 of 16 checks). [dbt docs](https://vasilendata.github.io/restatement-radar/lineage/) are rebuilt weekly. | [Explore](https://vasilendata.github.io/restatement-radar/) · [Code](https://github.com/VasilenData/restatement-radar) |
| **Meterwork** | Usage-billing API, live on Render + Neon free tiers and smoke-tested daily. A retried request is never charged twice, and a connection pool lifted capacity from 120 to 320 requests/s. | [Live](https://meterwork.onrender.com/) · [Code](https://github.com/VasilenData/usage-metering-platform) |
| **Wikipedia Streaming** | Kafka and Spark join live Wikipedia edits to revert tags that arrive later. A 90-minute live run, with Spark killed mid-stream and restarted, matched 356 reverts, the same rows a batch recheck of the raw archive finds. A batch job then matched 1,425 of all 1,427 revert tags (99.9%). | [Results](https://vasilendata.github.io/projects/wiki-reverts/) · [Code](https://github.com/VasilenData/wiki-stream-lakehouse) |

**Writing:** [GitHub ran my pipeline 28% of the time](https://vasilendata.github.io/writing/github-scheduler/) · [56,822 numbers companies changed after reporting](https://vasilendata.github.io/writing/restatements/) · [Why my billing API stalled at 120 requests a second](https://vasilendata.github.io/writing/billing-api-capacity/)

**Open source:** [merged pull request in dbt Labs' official docs](https://github.com/dbt-labs/docs.getdbt.com/pull/10310)

<sub>Project code is AI-assisted and uses public or synthetic data. Free-tier demos are labelled and do not imply production use.</sub>

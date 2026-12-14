<div align="center">

<a href="https://the-naman.github.io/the-naman/" title="Naman · Data Engineer · Bengaluru, India · open the live dashboard"><img src="assets/hero/hero.svg" width="100%" alt="Naman, Data Engineer in Bengaluru, India. Open to Data Engineering roles." title="Naman · Data Engineer · Bengaluru, India · open the live dashboard" /></a>

<a href="https://www.linkedin.com/in/thenaman" title="LinkedIn · linkedin.com/in/thenaman"><img src="assets/buttons/linkedin.svg" width="64" alt="LinkedIn" title="LinkedIn · linkedin.com/in/thenaman" /></a>&nbsp;&nbsp;
<a href="https://kumarnaman.com" title="Portfolio · kumarnaman.com"><img src="assets/buttons/portfolio.svg" width="64" alt="Portfolio" title="Portfolio · kumarnaman.com" /></a>&nbsp;&nbsp;
<a href="https://www.google.com/maps/place/Bengaluru,+Karnataka,+India" title="Bengaluru, India · open in Google Maps"><img src="assets/buttons/location.svg" width="64" alt="Bengaluru, India" title="Bengaluru, India · open in Google Maps" /></a>&nbsp;&nbsp;
<a href="https://the-naman.github.io/the-naman/" title="Live dashboard · hover cards, map and interactive charts"><img src="assets/buttons/dashboard.svg" width="64" alt="Live dashboard" title="Live dashboard · hover cards, map and interactive charts" /></a>&nbsp;&nbsp;
<a href="#support-me" title="Support me · Buy Me a Coffee or PayPal"><img src="assets/buttons/support.svg" width="64" alt="Support me" title="Support me · Buy Me a Coffee or PayPal" /></a>

</div>

<img src="assets/hero/divider.svg" width="100%" alt="" />

### About me

- **Data Engineer**, ex-<a href="https://www.capgemini.com/in-en/" title="Capgemini · Global IT services and consulting company; data engineering work in Bengaluru.">Capgemini</a> (Bengaluru). I build data platforms end to end: ingestion, modelling, quality, release and operations.
- I work mostly in **PySpark, SQL, Python and Databricks**, with Azure and AWS.
- **Cyber Security graduate**, so privacy and least privilege come first: masks, tokens, service principals, no secrets in Git.
- I also build and run my own sites on a hardened Linux server behind Cloudflare, starting with [kumarnaman.com](https://kumarnaman.com).
- Off the keyboard: ♟️ chess.

### Featured project

<a href="https://github.com/the-naman/bhg-fqf-lakehouse" title="Open the Group Lakehouse on GitHub: both projects in one repo"><img src="assets/project/lakehouse.svg" width="100%" alt="Group Lakehouse: sources into Bronze, Silver and Gold, a group view, dashboards and alerts, released from dev to test to prod" title="Open the Group Lakehouse on GitHub: both projects in one repo" /></a>

One end-to-end **Databricks lakehouse** for a healthcare group and the lender it acquired. Start at **[bhg-fqf-lakehouse](https://github.com/the-naman/bhg-fqf-lakehouse)**: it brings both company repos together as submodules on their production branches, with the shared architecture and results.

| Repo | Role | What it is |
|---|---|---|
| [**bhg-fqf-lakehouse**](https://github.com/the-naman/bhg-fqf-lakehouse) | Start here | Both projects in one place: shared README, architecture and results. Each folder is a submodule on that repo's prod branch |
| [**bio_health_group_hd**](https://github.com/the-naman/bio_health_group_hd) | Parent | The healthcare parent: its own lakehouse plus the nightly group view across both companies |
| [**flexi_quant_finance_fd**](https://github.com/the-naman/flexi_quant_finance_fd) | Acquired lender | 8 messy sources in 6 formats (incl. PDF and OCR), SCD2, a Kafka payment stream with a failed-payment alert |

**What it proves**

- **Messy sources:** 24 tables in 6 formats, including a PDF bank statement and OCR of deposit-slip images
- **Group view:** 401 people matched across the two companies; intercompany money counted once
- **Real time:** Kafka → Structured Streaming → 10-minute windows → a failed-payment alert, mailed once
- **Release safety:** dev → test → prod by pull request with approvals, 10 checks, tests and CodeQL; Asset Bundles validated in CI
- **Performance:** prod daily runs cut from 11–14 min to 7–10 min after measured tuning
- **Live:** [lh.kumarnaman.com](https://lh.kumarnaman.com) shows the lakehouse at work right now: both flows in 3D with each stage's live state and times (counts only)

**Get both projects**

```bash
git clone --recurse-submodules https://github.com/the-naman/bhg-fqf-lakehouse.git
```

Read more: [Plain-language walkthrough with diagrams](https://kumarnaman.com/blog/databricks-lakehouse-explained) · [Lakehouse live (lh.kumarnaman.com)](https://lh.kumarnaman.com) · [Portfolio](https://kumarnaman.com)

Column masks, keyed tokens, row filters and service principals throughout; secrets only in GitHub secrets and Databricks secret scopes. All data is synthetic.
<sub>Hover any box for details on the [live dashboard](https://the-naman.github.io/the-naman/).</sub>

### Skills & Tools

<img src="assets/skills/group-data-engineering.svg" width="100%" alt="Data engineering" /><br>
<a href="https://spark.apache.org/docs/latest/api/python/" title="PySpark · Batch and streaming pipelines in the lakehouse: Bronze, Silver and Gold"><img src="assets/skills/pyspark.svg" height="36" alt="PySpark" title="PySpark · Batch and streaming pipelines in the lakehouse: Bronze, Silver and Gold" /></a>
<a href="https://spark.apache.org/" title="Apache Spark · Distributed processing: joins, windows, skew and tuning"><img src="assets/skills/apache-spark.svg" height="36" alt="Apache Spark" title="Apache Spark · Distributed processing: joins, windows, skew and tuning" /></a>
<a href="https://www.databricks.com/" title="Databricks · Jobs as code, Asset Bundles, Unity Catalog, dev/test/prod workspaces"><img src="assets/skills/databricks.svg" height="36" alt="Databricks" title="Databricks · Jobs as code, Asset Bundles, Unity Catalog, dev/test/prod workspaces" /></a>
<a href="https://delta.io/" title="Delta Lake · ACID tables, MERGE, SCD2 history, time travel"><img src="assets/skills/delta-lake.svg" height="36" alt="Delta Lake" title="Delta Lake · ACID tables, MERGE, SCD2 history, time travel" /></a>
<a href="https://spark.apache.org/docs/latest/streaming/" title="Spark Structured Streaming · Watermarks, de-duplication and 10-minute windows on a Kafka stream"><img src="assets/skills/spark-structured-streaming.svg" height="36" alt="Spark Structured Streaming" title="Spark Structured Streaming · Watermarks, de-duplication and 10-minute windows on a Kafka stream" /></a>
<a href="https://kafka.apache.org/" title="Apache Kafka · Payment events streamed into the lakehouse"><img src="assets/skills/apache-kafka.svg" height="36" alt="Apache Kafka" title="Apache Kafka · Payment events streamed into the lakehouse" /></a>
<a href="https://www.informatica.com/" title="Informatica · ETL mappings and workflows"><img src="assets/skills/informatica.svg" height="36" alt="Informatica" title="Informatica · ETL mappings and workflows" /></a>

<img src="assets/skills/group-languages.svg" width="100%" alt="Languages" /><br>
<a href="https://en.wikipedia.org/wiki/SQL" title="SQL · Window functions, star schemas, the Gold layer written in SQL"><img src="assets/skills/sql.svg" height="36" alt="SQL" title="SQL · Window functions, star schemas, the Gold layer written in SQL" /></a>
<a href="https://www.python.org/" title="Python · Pipelines, CI tooling, alerting and test suites"><img src="assets/skills/python.svg" height="36" alt="Python" title="Python · Pipelines, CI tooling, alerting and test suites" /></a>
<a href="https://www.gnu.org/software/bash/" title="Bash · Deploy scripts and server automation"><img src="assets/skills/bash.svg" height="36" alt="Bash" title="Bash · Deploy scripts and server automation" /></a>
<a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" title="JavaScript · Front ends for personal web projects"><img src="assets/skills/javascript.svg" height="36" alt="JavaScript" title="JavaScript · Front ends for personal web projects" /></a>
<a href="https://developer.mozilla.org/en-US/docs/Web/HTML" title="HTML5 · Web pages and HTML alert mails"><img src="assets/skills/html5.svg" height="36" alt="HTML5" title="HTML5 · Web pages and HTML alert mails" /></a>
<a href="https://developer.mozilla.org/en-US/docs/Web/CSS" title="CSS3 · Layouts and animation for web projects"><img src="assets/skills/css3.svg" height="36" alt="CSS3" title="CSS3 · Layouts and animation for web projects" /></a>

<img src="assets/skills/group-databases.svg" width="100%" alt="Databases" /><br>
<a href="https://www.mysql.com/" title="MySQL · Relational sources and app back ends"><img src="assets/skills/mysql.svg" height="36" alt="MySQL" title="MySQL · Relational sources and app back ends" /></a>
<a href="https://www.oracle.com/database/" title="Oracle Database · Enterprise relational database"><img src="assets/skills/oracle-database.svg" height="36" alt="Oracle Database" title="Oracle Database · Enterprise relational database" /></a>
<a href="https://www.unitycatalog.io/" title="Unity Catalog · Catalogs per environment, column masks, row filters, grants"><img src="assets/skills/unity-catalog.svg" height="36" alt="Unity Catalog" title="Unity Catalog · Catalogs per environment, column masks, row filters, grants" /></a>

<img src="assets/skills/group-cloud-ops.svg" width="100%" alt="Cloud &amp; ops" /><br>
<a href="https://azure.microsoft.com/" title="Microsoft Azure · Cloud data services"><img src="assets/skills/microsoft-azure.svg" height="36" alt="Microsoft Azure" title="Microsoft Azure · Cloud data services" /></a>
<a href="https://aws.amazon.com/" title="Amazon Web Services · Cloud platform for the lakehouse sources"><img src="assets/skills/amazon-web-services.svg" height="36" alt="Amazon Web Services" title="Amazon Web Services · Cloud platform for the lakehouse sources" /></a>
<a href="https://aws.amazon.com/s3/" title="Amazon S3 · Landing zone for CSV, JSON, Excel, PDF and image files"><img src="assets/skills/amazon-s3.svg" height="36" alt="Amazon S3" title="Amazon S3 · Landing zone for CSV, JSON, Excel, PDF and image files" /></a>
<a href="https://aws.amazon.com/ec2/" title="Amazon EC2 · Virtual servers"><img src="assets/skills/amazon-ec2.svg" height="36" alt="Amazon EC2" title="Amazon EC2 · Virtual servers" /></a>
<a href="https://aws.amazon.com/iam/" title="AWS IAM · Least-privilege access for jobs and storage"><img src="assets/skills/aws-iam.svg" height="36" alt="AWS IAM" title="AWS IAM · Least-privilege access for jobs and storage" /></a>
<a href="https://www.kernel.org/" title="Linux · Ubuntu servers, systemd, nginx hosting"><img src="assets/skills/linux.svg" height="36" alt="Linux" title="Linux · Ubuntu servers, systemd, nginx hosting" /></a>
<a href="https://www.cloudflare.com/" title="Cloudflare · DNS, TLS and caching for personal sites"><img src="assets/skills/cloudflare.svg" height="36" alt="Cloudflare" title="Cloudflare · DNS, TLS and caching for personal sites" /></a>

<img src="assets/skills/group-bi.svg" width="100%" alt="BI" /><br>
<a href="https://www.microsoft.com/power-platform/products/power-bi" title="Microsoft Power BI · Reports and semantic models"><img src="assets/skills/microsoft-power-bi.svg" height="36" alt="Microsoft Power BI" title="Microsoft Power BI · Reports and semantic models" /></a>
<a href="https://www.databricks.com/product/business-intelligence" title="Databricks AI/BI Dashboards · Masked dashboards per viewer on the lakehouse"><img src="assets/skills/databricks-ai-bi-dashboards.svg" height="36" alt="Databricks AI/BI Dashboards" title="Databricks AI/BI Dashboards · Masked dashboards per viewer on the lakehouse" /></a>

<img src="assets/skills/group-build-ship.svg" width="100%" alt="Build &amp; ship" /><br>
<a href="https://github.com/the-naman" title="Git &amp; GitHub · Branch per environment, pull requests with approvals"><img src="assets/skills/git-github.svg" height="36" alt="Git &amp; GitHub" title="Git &amp; GitHub · Branch per environment, pull requests with approvals" /></a>
<a href="https://github.com/features/actions" title="GitHub Actions · CI checks, tests, deploys, alerts and this profile&#x27;s daily build"><img src="assets/skills/github-actions.svg" height="36" alt="GitHub Actions" title="GitHub Actions · CI checks, tests, deploys, alerts and this profile&#x27;s daily build" /></a>
<a href="https://kumarnaman.com" title="Web development · kumarnaman.com and other personal sites"><img src="assets/skills/web-development.svg" height="36" alt="Web development" title="Web development · kumarnaman.com and other personal sites" /></a>

<img src="assets/skills/group-workplace.svg" width="100%" alt="Workplace" /><br>
<a href="https://workspace.google.com/" title="Google Workspace · Docs, Sheets, Drive and Gmail"><img src="assets/skills/google-workspace.svg" height="36" alt="Google Workspace" title="Google Workspace · Docs, Sheets, Drive and Gmail" /></a>
<a href="https://www.microsoft.com/microsoft-365" title="Microsoft 365 · Excel, Teams and Office"><img src="assets/skills/microsoft-365.svg" height="36" alt="Microsoft 365" title="Microsoft 365 · Excel, Teams and Office" /></a>
<a href="https://www.servicenow.com/" title="ServiceNow · Incident and change tickets"><img src="assets/skills/servicenow.svg" height="36" alt="ServiceNow" title="ServiceNow · Incident and change tickets" /></a>

<img src="assets/skills/group-genai.svg" width="100%" alt="GenAI" /><br>
<a href="https://claude.ai/" title="Claude (Anthropic) · Coding, reviews and writing"><img src="assets/skills/claude-anthropic.svg" height="36" alt="Claude (Anthropic)" title="Claude (Anthropic) · Coding, reviews and writing" /></a>
<a href="https://chatgpt.com/" title="ChatGPT (OpenAI) · Research and drafting"><img src="assets/skills/chatgpt-openai.svg" height="36" alt="ChatGPT (OpenAI)" title="ChatGPT (OpenAI) · Research and drafting" /></a>
<a href="https://gemini.google.com/" title="Gemini (Google) · Research and drafting"><img src="assets/skills/gemini-google.svg" height="36" alt="Gemini (Google)" title="Gemini (Google) · Research and drafting" /></a>
<a href="https://grok.com/" title="Grok (xAI) · Research and drafting"><img src="assets/skills/grok-xai.svg" height="36" alt="Grok (xAI)" title="Grok (xAI) · Research and drafting" /></a>
<a href="https://www.perplexity.ai/" title="Perplexity · Search with sources"><img src="assets/skills/perplexity.svg" height="36" alt="Perplexity" title="Perplexity · Search with sources" /></a>

### GitHub activity

<a href="https://the-naman.github.io/the-naman/#activity" title="GitHub activity, refreshed every 3 hours: contributions and commits in the last 12 months, current and longest streak, public repositories, a 26-week matrix, weekly graph and languages. Open &#x27;Activity details&#x27; below for every number, or click for the interactive dashboard."><img src="https://raw.githubusercontent.com/the-naman/the-naman/output/stats.svg" width="100%" alt="GitHub activity: contributions, streaks, repositories, matrix, graph and languages, refreshed every 3 hours" title="GitHub activity, refreshed every 3 hours: contributions and commits in the last 12 months, current and longest streak, public repositories, a 26-week matrix, weekly graph and languages. Open &#x27;Activity details&#x27; below for every number, or click for the interactive dashboard." /></a>

<details>
<summary><b>Activity details: busiest day and week, monthly totals, every language</b></summary>

<img src="https://raw.githubusercontent.com/the-naman/the-naman/output/activity-details.svg" width="100%" alt="Activity details: summary, contributions per month and languages, refreshed every 3 hours" />

</details>

<a href="https://the-naman.github.io/the-naman/#trophies" title="GitHub trophies, ranked C → B → A → S → SS from live GitHub numbers: contributions, commits, streak, repositories, languages, pull requests, stars and years on GitHub. Open &#x27;Trophy details&#x27; below for the next target of each one."><img src="https://raw.githubusercontent.com/the-naman/the-naman/output/trophies.svg" width="100%" alt="GitHub trophies, ranked C to SS, refreshed every 3 hours" title="GitHub trophies, ranked C → B → A → S → SS from live GitHub numbers: contributions, commits, streak, repositories, languages, pull requests, stars and years on GitHub. Open &#x27;Trophy details&#x27; below for the next target of each one." /></a>

<details>
<summary><b>Trophy details: your rank and the next target for each trophy</b></summary>

<img src="https://raw.githubusercontent.com/the-naman/the-naman/output/trophy-details.svg" width="100%" alt="Trophy details: rank, next target and thresholds for each trophy" />

</details>

<a href="https://github.com/the-naman" title="Contribution graph">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/the-naman/the-naman/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/the-naman/the-naman/output/snake-light.svg" />
  <img src="https://raw.githubusercontent.com/the-naman/the-naman/output/snake-dark.svg" width="100%" alt="Contribution graph eaten by a snake" />
</picture>
</a>

### Support me

If my work helped you, you can support it here. Thank you!

<div align="center">

<a href="https://www.buymeacoffee.com/" title="Buy Me a Coffee · a coffee fuels the next build"><img src="assets/support/buymeacoffee.svg" width="270" alt="Buy Me a Coffee" title="Buy Me a Coffee · a coffee fuels the next build" /></a>
<a href="https://www.paypal.com/" title="PayPal · send any amount, any country"><img src="assets/support/paypal.svg" width="270" alt="PayPal" title="PayPal · send any amount, any country" /></a>
<a href="https://paytm.com/" title="Paytm · UPI and wallet, India"><img src="assets/support/paytm.svg" width="270" alt="Paytm" title="Paytm · UPI and wallet, India" /></a>

</div>

<img src="assets/hero/divider.svg" width="100%" alt="" />

<div align="center">

<a href="https://the-naman.github.io/the-naman/" title="Profile visitors, counted live"><img src="https://komarev.com/ghpvc/?username=the-naman&amp;label=PROFILE%20VISITORS&amp;color=8b5cf6&amp;style=for-the-badge" alt="Profile visitors" title="Profile visitors, counted live" /></a>

<sub>Built from <code>config/profile.yml</code> by the scripts in this repo; live cards refresh every 3 hours. The visitor counter is komarev.com and only sees GitHub's image proxy, never you.</sub>

</div>

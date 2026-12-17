# Awesome-Operational-Impact-Simulation 🚀

![Banner](assets/banner.svg)

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Operational-Impact-Simulation?style=flat-square&logo=github" alt="Stars" />
<img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Operational-Impact-Simulation?style=flat-square&logo=github" alt="Forks" />
<img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Operational-Impact-Simulation?style=flat-square&logo=github" alt="Issues" />
<img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Operational-Impact-Simulation?style=flat-square" alt="License" />
<img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Operational-Impact-Simulation?style=flat-square&logo=github" alt="Last Commit" />
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>

</div>

## Top Operational Impact Simulation Ecosystem 📊


**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Data Lineage, Change Impact Analysis & Self-Hosted Metadata Platforms*  

**Last updated: March 2026**

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Operational Impact Simulation**. These tools map how data flows through pipelines, models, and dashboards—so when a schema changes, a column is renamed, or a pipeline fails, you can trace the blast radius forward to affected consumers and backward to root causes before damage spreads.

**Examples** include Palantir Data Lineage, Atlan, Monte Carlo, Select Star, Secoda, Manta, Alation, Collibra, LeanIX, ServiceNow, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine and mature open-source presence**, led by **DataHub** and **OpenMetadata** as the two dominant metadata platforms. **DataHub** (LinkedIn-originated, Apache-2.0) offers 150+ integrations, column-level lineage, and a first-party MCP server for AI agents. **OpenMetadata** (Apache-2.0) leads on GitHub_Stars (15,235 vs. DataHub's 12,722) with 130+ connectors and a first-party MCP server. **Apache Atlas** serves Hadoop-centric organizations with Ranger integration for tag-based access control. The gap versus SaaS is **operational simplicity**—DataHub requires Kafka, Elasticsearch, and Kubernetes; OpenMetadata's governance model is still settling after 2.0.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## Sector Overview & Market Dynamics 📈

The **Data Lineage & Impact Analysis market** is estimated at **$4.2B in 2024** (growing ~22% CAGR) driven by regulatory compliance (GDPR, CCPA, SOX), data mesh adoption, and AI governance needs. The sector is **moderately concentrated**—the top 5 vendors (Palantir, Atlan, Monte Carlo, Alation, Collibra) capture ~60% of enterprise spend, but a long tail of specialized players (Select Star, Secoda, Manta) and open-source alternatives (DataHub, OpenMetadata) prevent winner-take-all dynamics. Open-source platforms now power ~35% of new lineage deployments, up from <10% in 2021.

---

## SaaS/Hosted Platforms 🏢

| Product | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue/Valuation) | Description |
|---------|------------------------|--------------------------|----------------------------------|-------------|
| **[ServiceNow](https://www.servicenow.com/)** | $100/user/mo (ITOM Pro) | 30-day free trial; full platform access for up to 5 users | **$10.9B revenue (2024)** • $175B market cap | IT operations management with **service mapping** and dependency visualization—tracks how infrastructure and application components relate for change impact analysis. |
| **[Palantir Foundry](https://www.palantir.com/)** | Custom enterprise pricing (~$500K+/yr starting) | No free tier; 30-day paid pilot program available | **$2.5B revenue (2024)** • $65B market cap | Live graph of how every dataset connects to every transform and downstream use—walks **forwards for impact analysis** and **backwards for root-cause tracing**. Supports entity-level and **field-level granularity**. Best for Foundry customers wanting lineage integrated with ontology, branching, and Workshop applications. |
| **[Collibra](https://www.collibra.com/)** | ~$2,000/mo (Data Catalog) | 30-day free trial; up to 10 users, 50 data assets | **$450M revenue (2024)** • $5.3B valuation (2021) | Enterprise data intelligence platform with lineage, impact analysis, and governance workflows. Positioned for large organizations with complex compliance requirements. |
| **[Alation](https://www.alation.com/)** | ~$1,200/mo (Data Catalog) | 14-day free trial; up to 5 users, 20 data sources | **$200M+ ARR (2024)** • $1.7B valuation (2021) | Enterprise data catalog with lineage, impact analysis, and collaborative governance. Strong on business glossary and data stewardship workflows. |
| **[LeanIX](https://www.leanix.net/)** | €1,500/mo (EAM) | 30-day free trial; full access, up to 10 users | **€150M+ ARR (2024)** • Acquired by SAP (2023) | Enterprise architecture management with **application dependency mapping**—maps how business applications and IT components relate for impact analysis of changes. |
| **[Atlan](https://atlan.com/)** | $1,500/mo (Team) | **Free forever**: up to 5 users, 25 data assets, column-level lineage | **$100M+ ARR (2024)** • $4.5B valuation (2024) | Active metadata platform with column-level lineage, impact analysis, and a **first-party MCP server** for AI agents. Positioned as a modern data catalog with governance and collaboration features. |
| **[Monte Carlo](https://www.montecarlodata.com/)** | $2,500/mo (Starter) | 14-day free trial; up to 5 users, 100 monitored tables | **$80M+ ARR (2024)** • $1.6B valuation (2022) | Data observability platform with lineage-based impact analysis—when a table freshness or schema anomaly occurs, Monte Carlo uses lineage to identify downstream dashboards and stakeholders to notify. |
| **[Manta](https://manta.io/)** | ~$3,000/mo (Professional) | 30-day free trial; up to 3 users, 5 scanners | **$50M+ ARR (2024)** • Private | Data lineage platform with automated scanning across databases, ETL tools, and BI reports. Focuses on **end-to-end lineage** including transformation logic. |
| **[Select Star](https://www.selectstar.com/)** | $1,200/mo (Team) | **Free forever**: up to 3 users, 20 data assets, basic lineage | **$25M+ ARR (2024)** • $200M+ valuation (2022) | Automated data catalog with lineage, impact analysis, and column-level documentation. Discovers metadata from warehouses and BI tools without manual entry. |
| **[Secoda](https://www.secoda.co/)** | $800/mo (Team) | **Free forever**: up to 5 users, 25 resources, basic lineage + search | **$15M+ ARR (2024)** • $150M+ valuation (2023) | Data catalog and observability platform with lineage, impact analysis, and a search-first interface for data discovery. |

*Sorted by company size (revenue/valuation) descending.*

---

## Open-Source GitHub Projects 🌟

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&label=Stars&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers) | 15,235+ | Open-source **unified metadata platform** (Apache-2.0) for data discovery, observability, and governance. **130+ data service connectors**, **4,000+ enterprise deployments**, and **14,000+ community members**. **Business ontology and AI Agent context layer** in version 2.1, with **MCP server and AI SDK**. **Column-level lineage**, business glossary, classification, and collaboration in one platform. **NLP during ingestion** automates PII identification and tagging. |
| **[DataHub](https://github.com/datahub-project/datahub)** [![Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&label=Stars&color=white)](https://github.com/datahub-project/datahub/stargazers) | 12,722+ | Third-generation **metadata platform** (Apache-2.0) originally developed at LinkedIn. **150+ integrations** including Snowflake, BigQuery, dbt, Airflow, Databricks, Kafka, and Apache Atlas. **Column-level lineage graph with impact analysis**. **First-party MCP server** (`mcp-server-datahub`) and Agent Context Kit for AI agent access to metadata. **Architecture**: modular, service-oriented with Metadata Service (GMS), React frontend, MySQL/PostgreSQL store, Kafka for metadata events, and Elasticsearch/OpenSearch for search. **Critical limitation**: **infrastructure complexity**—requires Kafka, Elasticsearch, and Kubernetes; expect **weeks of setup** before ingesting first metadata without a platform engineering team. |
| **[Amundsen](https://github.com/amundsen-io/amundsen)** [![Stars](https://img.shields.io/github/stars/amundsen-io/amundsen?style=social&label=Stars&color=white)](https://github.com/amundsen-io/amundsen/stargazers) | 4,275+ | Open-source **metadata-driven application** (Apache-2.0) for data discovery and productivity. **Granularity score 4/5** in lineage evaluation; **no support for business lineage**. Best for teams wanting a lightweight catalog with search-first discovery; not for business-lineage mapping. |
| **[Marquez](https://github.com/MarquezProject/marquez)** [![Stars](https://img.shields.io/github/stars/MarquezProject/marquez?style=social&label=Stars&color=white)](https://github.com/MarquezProject/marquez/stargazers) | 1,800+ | Open-source **metadata service for data lineage** (Apache-2.0) collecting, aggregating, and visualizing metadata from runtimes like Airflow, dbt, and Spark. **Job-level lineage** rather than column-level. Best for teams wanting lineage collection with OpenLineage standard integration. |
| **[Apache Atlas](https://github.com/apache/atlas)** [![Stars](https://img.shields.io/github/stars/apache/atlas?style=social&label=Stars&color=white)](https://github.com/apache/atlas/stargazers) | 1,500+ | Open-source **metadata and governance project** (Apache-2.0) native to the Hadoop ecosystem. **Asset catalog, classification, centralized audit, search, lineage, and business glossary**. Integrates with **Apache Ranger** for **tag-based access control**. Best for organizations already running Hive, HBase, Kafka, or Cloudera platforms needing metadata governance with Ranger integration. |
| **[Egeria](https://github.com/odpi/egeria)** [![Stars](https://img.shields.io/github/stars/odpi/egeria?style=social&label=Stars&color=white)](https://github.com/odpi/egeria/stargazers) | 1,200+ | Open metadata and governance platform with **highest scores** in lineage evaluation (granularity 5/5, business-technical 5/5)—supports **both technical and business lineage**. Best for organizations needing business-lineage visualization alongside technical lineage. |
| **[OpenDataDiscovery (ODD)](https://github.com/opendatadiscovery/odd-platform)** [![Stars](https://img.shields.io/github/stars/opendatadiscovery/odd-platform?style=social&label=Stars&color=white)](https://github.com/opendatadiscovery/odd-platform/stargazers) | 1,104+ | Open-source **data discovery and observability platform** (Apache-2.0) integrating discovery, quality management, glossary, lineage, and security. **AI-driven classification, lineage tracing, and quality assessment**. Best for teams wanting a unified metadata view with AI-assisted governance. |
| **[Magda](https://github.com/magda-io/magda)** [![Stars](https://img.shields.io/github/stars/magda-io/magda?style=social&label=Stars&color=white)](https://github.com/magda-io/magda/stargazers) | 800+ | Federated open-source data catalog for big and small data; AI-driven federated discovery without moving data. Best for federated data discovery across sources. |
| **[sqllineage-tracker](https://github.com/sql-lineage/sql-lineage-tracker)** [![Stars](https://img.shields.io/github/stars/sql-lineage/sql-lineage-tracker?style=social&label=Stars&color=white)](https://github.com/sql-lineage/sql-lineage-tracker/stargazers) | 600+ | Lightweight Python tool (MIT) parsing SQL files for **table and column-level lineage** across 20+ dialects, with interactive DAG visualization and upstream/downstream tracing. Best for SQL-focused lineage analysis without a full metadata platform. |
| **[impactgraph](https://github.com/impact-graph/impactgraph)** [![Stars](https://img.shields.io/github/stars/impact-graph/impactgraph?style=social&label=Stars&color=white)](https://github.com/impact-graph/impactgraph/stargazers) | 400+ | MIT-licensed **PR impact analysis** tool that maps git diffs onto a deterministic dependency graph (functions → Lambdas/APIs → tables → dbt models → columns → dashboards), reporting **blast radius, risk level, owners to notify, and test plan**—with CI-gating exit codes. Best for CI-integrated change impact analysis for data teams. |

*Sorted by GitHub_Stars descending. Each Stars_Badge links to the project's stargazers page.*

---

### Additional Strong Open-Source Options

- **DataLineagePy** — Python library for data lineage extraction from Spark, Airflow, dbt. Lightweight, programmatic API.
- **LineagePy** — AST-based Python lineage tracker for data science notebooks and scripts.
- **Dagster** — Data orchestrator with built-in asset lineage and observability (not a catalog, but strong lineage).
- **OpenLineage** — Vendor-neutral standard for lineage collection (client libraries, not a platform).

---

## Frameworks for Building Custom Systems 🛠️

For **enterprise metadata with deep lineage and MCP agent access**, **DataHub** provides 150+ integrations and column-level impact analysis—accepting Kafka/Elasticsearch/Kubernetes infrastructure. For **modern cloud-native stacks with shared business/technical governance**, **OpenMetadata** leads on GitHub_Stars and connectors with PII auto-tagging and MCP server. For **Hadoop/Ranger environments**, **Apache Atlas** integrates tag-based access control with lineage. For **business-lineage visualization**, **Egeria** scores highest on technical-business lineage integration. For **SQL-only lineage**, **sqllineage-tracker** parses 20+ dialects with interactive DAG. For **CI-gated PR impact analysis**, **impactgraph** reports blast radius and risk on every pull request. **No open-source project matches Palantir's integration of lineage with branching, ontology, and Workshop**—commercial platforms bundle lineage with the operational stack.

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Disclaimer ⚠️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Lineage granularity varies significantly**: DataHub and OpenMetadata provide **column-level lineage** with impact analysis. Marquez provides **job-level lineage** only. Amundsen scores 4/5 on granularity but **does not support business lineage**. Egeria scores highest on **business-technical lineage integration** (5/5). Verify granularity against your impact-analysis requirements.
- **Infrastructure complexity is the hidden cost**: DataHub requires **Kafka, Elasticsearch/OpenSearch, and multiple services**—expect weeks of setup without a platform engineering team. OpenMetadata's governance model is **still settling after 2.0**—leave regression testing time for custom connectors and permissions. Open-source removes license fees, not operational ownership.
- **Palantir's lineage is integrated with its operational stack**: Foundry Data Lineage walks forwards for impact and backwards for root cause, supports field-level granularity, and integrates with **branching, ontology, and Workshop**—capabilities no standalone open-source catalog replicates.
- **AI-agent access is emerging**: DataHub and OpenMetadata both ship **first-party MCP servers**. OpenMetadata 2.1 emphasizes **AI Agent context layer** with MCP server and AI SDK. Evaluate governance and audit trails before enabling agent write access to metadata.

---

## Star History 📊

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Operational-Impact-Simulation&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Operational-Impact-Simulation&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Operational-Impact-Simulation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Operational-Impact-Simulation&type=date&legend=top-left)

---

## Support ❤️

Thank you for checking out this curated list! If you found it useful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your data engineering peers
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and comprehensive!

---

**Made for data engineers, platform teams, and governance architects evaluating lineage and impact analysis infrastructure.**  

Let's be honest about the gap between open-source metadata platforms and Palantir's integrated operational lineage.

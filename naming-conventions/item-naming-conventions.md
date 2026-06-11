<table>
<tr>
<td>

# Fabric Item Naming Conventions

</td>
<td width="150" align="right">

<img src="../assets/hey-fabricators-logo.png" width="140" alt="Hey Fabricators logo">

</td>
</tr>
</table>

This page is a living reference for naming things in Microsoft Fabric. Fabric changes constantly — items get renamed, new item types turn up, and entirely new workloads get introduced from time to time. "Artifacts" became "items" along the way too. Rather than write something that goes stale in a year, this is a reference page we intend to keep editing as Fabric evolves.

## TL;DR

```
<Workload>_<ItemType>_<Index>_<Stage>_<Description>_<Suffix>
```

- **`Workload`** and **`ItemType`** and **`Description`** — use these.
- **`Index`**, **`Stage`**, and **`Suffix`** — use these where they add information (ordering, medallion layer, ML algorithm).
- Separate everything with underscores. Lakehouse names only accept letters, numbers, and underscores anyway, so picking underscores everywhere keeps one rule for the whole tenant.

Example: `DE_LH_100_BRONZE_WideWorldImporters` — a Data Engineering Lakehouse, first in the load order, Bronze layer, holding the Wide World Importers source data.

Jump to: [Workload prefixes](#workload-prefixes) · [Item type abbreviations](#item-type-abbreviations) · [Optional segments](#optional-segments) · [Naming restrictions](#naming-restrictions) · [Worked examples](#worked-examples) · [Folders, icons & task flows](#folders-icons-and-task-flows) · [Applying this pragmatically](#applying-this-pragmatically)

---

## Items, not artifacts

Microsoft now calls everything you create in a workspace an **item** — a Lakehouse, a Notebook, a Pipeline, a Semantic model, all of it. "Artifact" has fallen out of use in the docs and the UI. It's a small thing, but it's worth aligning your team's vocabulary to it: when you write internal docs, runbooks, or PR descriptions, "item" is the word that matches what Fabric itself shows you.

This page uses "item" throughout, and the convention below is a convention for **item names**.

## The naming pattern

Every item name is built from up to five segments, joined with underscores:

| Segment | Required? | Purpose | Example |
|---|---|---|---|
| **Workload** | Yes | Which Fabric workload the item belongs to | `DE`, `PBI`, `RTI` |
| **Item type** | Yes | What kind of item it is | `LH`, `RPT`, `EH` |
| **Index** | Optional | A three-digit number for ordering, sequencing, or load order | `100`, `200` |
| **Stage** | Optional | The medallion (or equivalent) layer the item operates on | `BRONZE`, `SILVER`, `GOLD` |
| **Description** | Yes | What the item is *for*, in PascalCase | `WideWorldImporters`, `SourceToBronze` |
| **Suffix** | Optional | Extra qualifier — most commonly the algorithm family for a Data Science model | `XGB`, `LGBM` |

A few notes on how these fit together:

- **Index and Stage often travel together.** A Bronze-layer pipeline that runs first might be `100_BRONZE`, while the Gold-layer notebook that runs after it is `300_GOLD`. You don't need both — pick whichever (or both) communicates the most for your project.
- **Description is doing the real work.** Everything else is metadata; the description is what a human will actually read to understand the item's purpose. Don't let the convention crowd it out — `DE_LH_100_BRONZE_WWI` is technically compliant but less useful than `DE_LH_100_BRONZE_WideWorldImporters`.
- **Not every item needs every segment.** A Power BI report that end users browse by name probably doesn't need an Index or Stage — see [Applying this pragmatically](#applying-this-pragmatically).

---

## Workload prefixes

Fabric groups item types into **workloads** (Microsoft's term for what used to be called "experiences"). Workload names and groupings change too — "Synapse Data Engineering" became "Data Engineering," for example — and Microsoft introduces entirely new workloads from time to time, so treat this list as a snapshot rather than a fixed set.

| Workload | Prefix | Notes |
|---|---|---|
| Power BI | `PBI` | Reports, semantic models, dashboards, paginated reports |
| Data Factory | `DF` | Pipelines, dataflows, copy jobs, mirroring orchestration |
| Data Engineering | `DE` | Lakehouses, notebooks, Spark jobs (formerly "Synapse Data Engineering") |
| Data Science | `DS` | Experiments, ML models (formerly "Synapse Data Science") |
| Data Warehouse | `DW` | Warehouses (formerly "Synapse Data Warehouse") |
| Databases | `DB` | SQL database in Fabric, mirrored databases |
| Real-Time Intelligence | `RTI` | Eventstreams, Eventhouses, Activator (formerly "Synapse Real-Time Analytics" + the standalone "Data Activator" experience) |
| Fabric IQ *(preview)* | `IQ` | Ontology, Graph, Plan, agents |

> **Naming `DA` is gone.** Data Activator used to be its own experience with its own prefix (`DA`). It's now part of Real-Time Intelligence as the **Activator** item type, taking the `RTI` workload prefix with an `ACT` item type code (see below).

---

## Item type abbreviations

### Power BI (`PBI`)

| Item | Abbreviation | Notes |
|---|---|---|
| Semantic model | `SM` | Renamed from "Dataset" — Microsoft retired the "dataset" terminology in favour of "semantic model" |
| Report | `RPT` | |
| Paginated report | `PRPT` | |
| Dashboard | `DASH` | |
| Scorecard | `SC` | Goals/metrics scorecards |
| App | `APP` | |
| Datamart | `DM` | **Legacy** — Microsoft has signalled no further investment; use a Warehouse or Lakehouse for new builds |

### Data Factory (`DF`)

| Item | Abbreviation | Notes |
|---|---|---|
| Pipeline (Data Pipeline) | `PL` | |
| Dataflow Gen2 | `DFG2` | Successor to "Dataflow" — note the "Gen2," there's no Gen1 equivalent left to be ambiguous with |
| Copy job | `CJ` | The preferred low-code option for bulk/incremental/CDC copy |
| Apache Airflow job | `AAF` | |
| Data Build Tool (dbt) job | `DBT` | |
| Variable library | `VL` | Workspace-scoped variables consumed by pipelines, dataflows, copy jobs, notebooks, and more |
| Mounted Data Factory | `MDF` | Reference to an Azure Data Factory instance from within Fabric |

### Data Engineering (`DE`)

| Item | Abbreviation | Notes |
|---|---|---|
| Lakehouse | `LH` | Still the most restrictive item — see [Naming restrictions](#naming-restrictions) |
| Notebook | `NB` | Shared with Data Science |
| Environment | `ENV` | Spark runtime/library configuration, attachable to notebooks and Spark job definitions |
| Spark Job Definition | `SJD` | Renamed from "Spark Job" (`SJ`) to match the official "Apache Spark job definition" term |
| API for GraphQL | `GQL` | A queryable GraphQL endpoint over Warehouses, Lakehouses, SQL databases, and mirrored databases |
| User data function | `UDF` | Reusable Python logic, callable from notebooks, pipelines, Activator, and Power BI |

### Data Science (`DS`)

| Item | Abbreviation | Notes |
|---|---|---|
| Notebook | `NB` | Shared with Data Engineering |
| Experiment | `EXP` | |
| ML Model | `MDL` | |

### Data Warehouse (`DW`)

| Item | Abbreviation | Notes |
|---|---|---|
| Warehouse | `WH` | |

> The SQL analytics endpoint that Fabric auto-generates for every Lakehouse and Warehouse isn't user-named, so it doesn't need a place in the convention.

### Databases (`DB`)

Covers Fabric's own transactional database and its mirroring capability.

| Item | Abbreviation | Notes |
|---|---|---|
| SQL database (Fabric) | `SQLDB` | |
| Mirrored database | `MIR` | Combine with a source-system tag — see below |

Mirroring supports a long and growing list of sources. Rather than invent an abbreviation for every one, append a short source tag after `MIR`, e.g.:

| Source | Tag | Example |
|---|---|---|
| Azure SQL Database | `ASQL` | `DB_MIR_ASQL_LegacyCRM` |
| Azure SQL Managed Instance | `ASQLMI` | |
| Azure Cosmos DB | `COSMOS` | |
| Snowflake | `SF` | |
| Azure Databricks (Unity Catalog) | `DBX` | |
| Azure Database for PostgreSQL | `PG` | |
| Azure Database for MySQL | `MY` | |
| Oracle | `ORA` | |
| SAP | `SAP` | |
| SharePoint list | `SPL` | |
| Dataverse | `DV` | |
| Google BigQuery | `BQ` | |
| SQL Server (Open Mirroring) | `OM` | |

### Real-Time Intelligence (`RTI`)

Formerly "Synapse Real-Time Analytics," and now also home to Activator (previously its own "Data Activator" experience). This is one of the fastest-moving workloads, so expect new item types to show up here over time.

| Item | Abbreviation | Notes |
|---|---|---|
| Eventstream | `ES` | |
| Eventhouse | `EH` | Container item — holds one or more KQL databases |
| KQL Database | `KDB` | Lives *inside* an Eventhouse — an Eventhouse can hold several KQL databases |
| KQL Queryset | `KQS` | |
| Real-Time Dashboard | `RTD` | Sometimes shown as "KQL Dashboard" in API/definition contexts |
| Activator | `ACT` | Formerly "Reflex," formerly its own `DA` workload — now `RTI_ACT_...` |
| Anomaly detector | `AD` | |
| Digital twin builder *(preview)* | `DTB` | |
| Event schema set | `ESS` | Part of the schema registry (preview) |

### Fabric IQ (`IQ`) — *preview*

Layers a shared semantic/business vocabulary over existing items. Several of these items are also accessible from Real-Time Intelligence or Power BI; use the `IQ` prefix when the item's primary purpose is the IQ layer itself.

| Item | Abbreviation | Notes |
|---|---|---|
| Ontology | `ONT` | Shared business vocabulary — entities, relationships, rules |
| Graph (model) | `GR` | |
| Graph queryset | `GQS` | |
| Plan | `PLN` | Planning/forecasting |
| Data agent | `DAG` | Conversational/Q&A agent grounded in semantic models or ontologies |
| Operations agent *(preview)* | `OPA` | Monitors live data and recommends/triggers actions |

---

## Optional segments

### Index numbers

Three-digit indexes (`100`, `200`, `300`...) are still the recommended way to encode ordering — load sequence, dependency order, or medallion progression. Leaving gaps (100, 200, 300 rather than 1, 2, 3) gives you room to insert steps later without renumbering everything.

### Medallion / stage tags

`BRONZE`, `SILVER`, and `GOLD` remain the most common stage tags for medallion architectures, but plenty of organisations use their own vocabulary — `RAW`, `BASE`, `ENRICHED`, `CURATED`, or domain-specific terms. Pick one set and apply it consistently; the convention doesn't care which words you use, only that you don't mix several sets in the same estate.

### ML algorithm suffixes

For Data Science models, an optional suffix identifies the underlying algorithm — handy when an experiment produces several candidate models and you want their names to be self-describing:

| Algorithm | Suffix |
|---|---|
| Decision Tree | `DT` |
| Random Forest | `RF` |
| Logistic Regression | `LOR` |
| Linear Regression | `LIR` |
| Support Vector Machine | `SVM` |
| K-Nearest Neighbours | `KNN` |
| XGBoost | `XGB` |
| LightGBM | `LGBM` |
| Gradient Boosting Machine | `GBM` |
| Neural Network | `NN` |
| Transformer | `TRF` |
| AutoML-selected | `AML` |

---

## Naming restrictions

Fabric's item-naming rules vary by item type. The Lakehouse remains the strictest — and therefore the practical lowest-common-denominator if you want one rule that's safe everywhere:

| Item type | Rule |
|---|---|
| **Lakehouse** | Must start with a letter (A–Z, a–z); only letters, numbers, and underscores after that — no spaces, hyphens, or other symbols; max 123 characters |
| **Variable library** | Must start with a letter; letters, numbers, underscores, hyphens, and spaces allowed; not case-sensitive; max 256 characters; no leading/trailing spaces |
| **Delta tables / columns** (inside a Lakehouse or Warehouse) | Letters, numbers, and underscores only — this constrains downstream table names even if the parent item allows more |
| **Most other items** (Reports, Pipelines, Notebooks, etc.) | Generally permissive — letters, numbers, spaces, underscores, hyphens, and most punctuation, up to 256 characters |

Because Lakehouse and Delta table naming is the tightest constraint, and because it's the one item type virtually every project includes, **underscore-only separators** (no spaces or hyphens) remain the safest universal choice.

---

## Worked examples

| Item | Name |
|---|---|
| Pipeline — first run, lands source data into Bronze | `DF_PL_100_BRONZE_SourceToBronze` |
| Dataflow Gen2 — transforms Bronze into Silver | `DF_DFG2_200_SILVER_BronzeToSilver` |
| Copy job — incremental copy from a CRM source | `DF_CJ_100_BRONZE_CRMIncrementalCopy` |
| Variable library — shared connection IDs | `DF_VL_Connections` |
| Lakehouse — raw Wide World Importers data | `DE_LH_100_BRONZE_WideWorldImporters` |
| Notebook — Silver-to-Gold transform | `DE_NB_300_GOLD_SilverToGold` |
| Environment — shared Spark baseline | `DE_ENV_SparkBaseline` |
| API for GraphQL — sales data endpoint | `DE_GQL_SalesAPI` |
| User data function — reusable validation logic | `DE_UDF_DataQualityChecks` |
| Experiment — propensity-to-buy modelling | `DS_EXP_PropensityToBuy` |
| ML Model — propensity model, XGBoost | `DS_MDL_PropensityToBuy_XGB` |
| Warehouse — curated sales data | `DW_WH_GOLD_Sales` |
| SQL database — operational orders store | `DB_SQLDB_OrdersOLTP` |
| Mirrored database — legacy CRM via Azure SQL | `DB_MIR_ASQL_LegacyCRM` |
| Eventstream — IoT sensor ingestion | `RTI_ES_IoTSensorFeed` |
| Eventhouse — telemetry landing zone | `RTI_EH_100_BRONZE_Telemetry` |
| Activator — low-stock alerting | `RTI_ACT_LowStockAlert` |
| Semantic model — sales reporting | `PBI_SM_Sales` |
| Report — sales dashboard | `PBI_RPT_Sales` |
| Paginated report — invoice statement | `PBI_PRPT_InvoiceStatement` |
| Ontology — shared retail vocabulary | `IQ_ONT_RetailOntology` |

---

## Folders, icons, and task flows

Fabric includes a few features that change *how much work a name needs to do*:

- **Colour-coded icons** make item types visually identifiable at a glance, even before you read the name.
- **Folders** let you organise items within a workspace, with up to 10 levels of nesting, grouping items by process, by medallion layer, by domain, or however suits your project.
- **Task flows** and the always-on **lineage view** give you a visual map of how items relate and depend on each other — something a name alone could never fully capture.

Do these make naming conventions redundant? **No — but they do change the division of labour.** Folders and task flows are *workspace-scoped, UI-only* organisational tools:

- They don't (yet) extend to Git integration or deployment pipelines in all cases — a folder structure in one workspace doesn't necessarily travel with the item.
- They're invisible outside the Fabric portal — in REST API responses, capacity metrics, audit logs, OneLake paths, and connection strings, the **item name is still the primary identifier**.
- Cross-workspace search and the OneLake catalog surface items by name first.

In practice: let folders and task flows carry the *visual, in-workspace* organisation, and let the naming convention carry the *portable, system-wide* identification. A well-named item in a well-organised folder is the best of both worlds; a well-organised folder full of `Pipeline 1`, `Pipeline 2`, `Copy of Pipeline 1 (3)` is not.

---

## Applying this pragmatically

Policing a naming convention across an entire tenant is hard, especially anywhere self-service or citizen development is encouraged. As in the original guidance, apply this with a light touch based on the item's audience:

- **Tier 1 — Governed, shared, cross-team items.** Lakehouses, Warehouses, pipelines, semantic models, and anything that other people or processes depend on. Apply the full convention here — this is where consistency pays off in monitoring dashboards, cost reports, CI/CD, and onboarding new team members.
- **Tier 2 — Team-internal development items.** Dev/test copies, working notebooks, scratch pipelines. A lighter touch works fine — workload + item type + description is often enough (`DE_NB_ScratchExploration`).
- **Tier 3 — Personal or exploratory work.** "My workspace" content, one-off analyses, throwaway reports. Don't impose this convention here; it adds friction without adding value.

For business-facing Power BI content in particular — reports and apps that end users browse by name — favour clear, business-friendly naming over strict adherence to the technical convention. A report titled "Q3 Regional Sales" is more useful to a sales director than `PBI_RPT_300_GOLD_Q3RegionalSales`.

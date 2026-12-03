---
title: Olist E-commerce - Part II, Orchestrated Pipeline (Prefect & Snowflake)
description: An orchestrated pipeline using the Brazilian Olist dataset, using Snowflake as the data warehouse, and Prefect as the orchestration tool.
tags: ["Snowflake", "dbt Core", "Python", "Prefect", "ELT", "PowerBI"]
order: 3
---

# Olist E-commerce - Part II, ELT Orchestrated Pipeline (Prefect & Snowflake)

## TL;DR

- Built a Prefect-orchestrated pipeline that ingests CSVs into Snowflake and triggers dbt transformations on completion.
- Set up Snowflake with a dedicated warehouse, database, schemas, role, and user scoped to the pipeline.
- Imported Snowflake's data into PowerBI, and built a overview dashboard.

*Personal Project · 2026 · Snowflake, Prefect, dbt Core, Python, PowerBI*


## The Problem: An end-to-end, self-updating pipeline that feeds a BI tool

In this project, I wanted to simulate being — or having — a stakeholder who wants to see how their business is doing on fixed intervals. Each day, orders get placed, cancelled, paid for, and delivered. The main requirement was a pipeline that updates a dashboard with the required metrics without human input. I used the Olist dataset again to continue building on my previous work.

I imagined the whole workflow as a series of boxes, each responsible for a part of the flow and passing data to the next:

**Box 1:** Where direct data from the orders lands — the CSV files I worked with.

**Box 2:** Processing the data and getting it ready for analysis, plus automating that process and making it as debuggable as possible.

**Box 3:** Analysis, questions, and metrics.

**Box 4:** The cloud infrastructure that surrounds and holds the whole process together.

This project focuses on <u>Box 2</u>. 

In a [previous project](https://nohakhaled.com/work/case-olist-dbt/), I had already partially worked on part of Box 2: transforming the data with dbt. In that same project, I also analyzed the data in MySQL and built a PowerBI report (Box 3). This project builds on that previous work; borrowing both my knowledge of the data and the dbt model.

## My Role & Constraints

I started the project right at Box 2, processing the data for analysis. In a real-life scenario, data would be pulled on a schedule or intervals from a specific source, like a data lake, a warehouse, or an API. For this project, I bypassed that step and worked with the CSV files directly. At the end, I imported the data from Snowflake, and built a sample review dashboard in PowerBI.

I set up the warehouse, database and schemas inside Snowflake, then I had to pause and learn properly Prefect before continuing. I documented the learning phases I went through in [this GitHub repo](https://github.com/NohaKhaled01/LearningPrefect).


## How I Built It: Approach & Key Decisions

### Snowflake Initial Setup

Inside Snowflake, I set up an X-Small warehouse with 60-second auto-suspend and auto-resume, created a database, and created two schemas: *raw* for the raw data and *analytics* for the transformed data.

I then created a new role, PIPELINE_ROLE, and granted it usage permissions on the warehouse, database, and schemas, plus read and write permissions within the schemas. I assigned the role to a newly created user, PIPELINE_USER, which was used later in Prefect.

### Prefect - Connecting to Snowflake & Ingesting data

**Connecting to Snowflake**

I set up the Prefect–Snowflake connection using Prefect's blocks: the *SnowflakeCredentials* block for PIPELINE_USER's credentials, and the *SnowflakeConnector* block for the warehouse, database, and schema details.

At the start of the project, Snowflake relied on username/password login. Toward the end, Snowflake changed this to MFA. To continue, I used a short private–public key script: it generated a private key file on my laptop and a public key, which I registered to PIPELINE_USER on Snowflake. I then modified the credentials block to read the private key string from the file and added a 'snowflake_jwt' authenticator to the block.

**Ingesting data**

I wrote a Python script that reads the CSV files from my laptop and uploads them to Snowflake. The ingestion used mapping to push the files in parallel and kept the default mapping failure mode: if one file fails, the whole flow fails. With three delayed retries, I decided to keep it that way rather than issuing a warning and continuing, because the downstream processes depended on all the data being available — missing data could have corrupted or failed the downstream flows.

I used an `if __name__ == "__main__"` block at the bottom of the script, containing the entry point and deployment details:

```python
if __name__ == "__main__":
    olist_ingestion_flow.from_source(
        source=str(Path(__file__).parent),
        entrypoint="olist_ingestion_map.py:olist_ingestion_flow",
    ).deploy(
        name="olist-mapingestion-deployment",
        work_pool_name="olist-etl-pool",
        tags=["olist", "ingestion", "optimized", "map"],
    )
```
Later, I replaced it with the prefect.yaml:
```yaml
deployments:
  # 1. Ingestion:
  - name: olist-ingest-yaml-deployment
    version: null
    tags: ["olist", "ingestion", "optimized", "map", "prefectyaml"]
    description: The ingestion flow - reads files locally, pushes them to snowflake
    schedule: {}
    flow_name: olist_ingestion_flow
    entrypoint: olist_ingestion_map.py:olist_ingestion_flow
    parameters: {}
    work_pool:
      name: olist-etl-pool
      work_queue_name: null
      job_variables: {}
```

### Transforming data in Snowflake

**Changes to the dbt model**

All transformations were carried out using dbt. I had already built a model that stages the data and transforms it into a star schema in a previous project. I reused that model here, changing the connection details to point at Snowflake instead of the previously used DuckDB, and updated a few areas to use Snowflake's SQL syntax (for example, *try_strptime* in DuckDB became *TRY_TO_TIMESTAMP* in Snowflake).

I also added a macro file that created schemas inside Snowflake for the different dbt stages. Only *raw* and *analytics* were defined at the start; when I ran dbt, *staging* and *intermediate* schemas were created and stored the views from those stages.

```sql
{% macro generate_schema_name(custom_schema_name, node) -%}
{%- set default_schema = target.schema -%}
{%- if custom_schema_name is none -%}
    -- If no custom schema is defined, use the profile schema (Analytics)
    {{ default_schema }}
{%- else -%}
    -- If a custom schema is defined, use ONLY the custom name
    {{ custom_schema_name | trim }}
{%- endif -%}
{%- endmacro %}
```

**Connecting dbt & Prefect**

I used the prefect-dbt library to run and monitor dbt inside Prefect. It surfaces each node in dbt as a task in Prefect where it can be monitored and checked. Below is a snapshot from the log:

![Figure 1: Snapshot of a part of the log file, showing dbt's running details ](../../../public/images/olist-prefect-log.png)

Inside the transformation script, I invoked a build command directly, with delayed retries. 

```python
# %% Running the dbt layer
@task(retries=3, retry_delay_seconds=10)
def run_dbt_transformations():
    logger = get_run_logger()
    logger.info("Starting dbt transformations...")

    PrefectDbtRunner(
        settings=PrefectDbtSettings(
            project_dir="olist_dbt"
        )
    ).invoke(["build"])
    
    logger.info("dbt run completed successfully!")
```

I was — and still am — aware that this is probably not the best behaviour. In bigger projects and with more data, it is much better to break it down into seed/test/run/build commands across separate scripts, so errors, warnings, and issues can be tracked down and fixed easily.

### Automating the transformation flow after ingestion

I used Prefect Automations to trigger the transformation deployment automatically when the ingestion flow run completes successfully. I set it up through Prefect's server UI:

![Figure 2: Automating the transformation deployment](../../../public/images/olist-prefect-automation.png)

### Building a PowerBI Dashboard

Inside PowerBI, I reused the same private-public key configuration used earlier in Prefect, to connect PowerBI to the warehouse on Snowflake. I then imported the data, configured the relationships between the tables, and built a simple dashboard that can be refreshed daily to updates the data and metrics.

![Figure 3: Relationships between imported tables in PowerBI](../../../public/images/olist-snowflake-powerbi-tables.png)

![Figure 4: Sample dashboard in PowerBI, updated daily on refresh](../../../public/images/olist-snowflake-powerbi.png)

## What Changed; What I Learnt

I went back and forth in a few areas. At the beginning I wrote the whole Prefect code as one single script, then broke it into multiple tasks, then into two scripts instead of one. I also ran dbt initially using *subprocess*, but that treated the whole dbt flow as a blackbox so I upgraded to *prefect-dbt* to be able to see the flow details. And towards the end, I attempted to use Docker to create an image for the pipeline. I did, but I felt unable to understand and explain it clearly, so I dropped it from this case study for now. 

The pipeline as it is still needs manual triggering. If I want to completely automate the whole pipeline, I would do the following: Add a schedule block in prefect.yaml, to run the deployments at specific times each day. And to be independent of my laptop, I would migrate to Prefect Cloud, or use another cloud platform with my current setup (the docker image probably). I would also use PowerBI services if I wanted to automate the dashboard refreshes. 

Overall, the back-and-forth to solve the issues I faced, and the upgrading of each step after it was done, was useful and helpful.

## What I'd Do Differently

1. Break the transformation script into multiple scripts and add more specific error messages where possible, to make debugging easier.
2. Avoid re-uploading unchanged CSVs through custom caching in the ingestion script, to speed up the ingestion process.

## See the code

- [View the code on GitHub](https://github.com/NohaKhaled01/Olist_Dataset-Prefect-dbt-Snowflake)
- [View the previous project case study](https://nohakhaled.com/work/case-olist-dbt/)
- [View the dbt build on GitHub](https://github.com/NohaKhaled01/Olist_Dataset-dbtProject)
- [View the original MySQL analysis on GitHub](https://github.com/NohaKhaled01/Olist_DataSet)
- [View Prefect's Learning Guide on GitHub](https://github.com/NohaKhaled01/LearningPrefect)

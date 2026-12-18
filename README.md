# Julian Charlan Kelly

**Senior Data Engineer · Healthcare data platforms**  
Los Angeles, CA · [LinkedIn](https://www.linkedin.com/in/juliancharlankelly/)

I build pipelines that turn clinical and operational data into datasets people can use and audit. Before engineering, I worked in emergency care, cardiothoracic care and hospice intake. That experience still shapes how I model data. A patient, an encounter and an observation each tell a different part of the story.

My recent work includes building a de-identification verification gate on Google Cloud, delivering access-controlled research data on AWS and leading engineering work from design through release. I work primarily in Python and SQL, with Snowflake, dbt and Airflow for warehouse pipelines.

## Selected engineering work

### [CMS hospital quality on Azure](https://github.com/JulianCKelly/azure-cms-hospital-quality)

Of 5,435 facilities in my CMS snapshot, 2,269 had no rating. The pipeline keeps those hospitals in the facility count and excludes them from the rating average. The repository includes reconstructed Data Factory and Databricks examples plus an offline Python and SQLite demo. Run the tests to see how the demo handles late arrivals, duplicate records and missing ratings.

### [Aster Analytics](https://github.com/JulianCKelly/aster-analytics)

Follow synthetic FHIR patient bundles through a Dagster workflow into Snowflake and dbt. Start with the [asset definitions](https://github.com/JulianCKelly/aster-analytics/blob/master/dagster_pipeline/definitions.py) to see how generation, loading and transformation fit together.

### [ClinicIQ](https://github.com/JulianCKelly/cliniciq-analytics-engineering)

Explore patient, encounter and observation models built from synthetic EMR data. The [staging models](https://github.com/JulianCKelly/cliniciq-analytics-engineering/tree/main/dbt/cliniciq_dbt/models/staging) show how source fields become typed analytical records.

### [SEC fundamentals](https://github.com/JulianCKelly/sec-fundamentals-pipeline)

A financial reporting example that maps XBRL tags to standard metrics and separates balance-sheet values from results measured over a period.

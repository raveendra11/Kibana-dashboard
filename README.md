# Kibana-dashboard

Simple starter project for building Kibana dashboards.

## Contents

- `dashboards/simple-dashboard.ndjson` - sample saved objects (data view + markdown dashboard panel)
- `data/sample-logs.csv` - sample log data to ingest into Elasticsearch

## Quick start

1. Start Elasticsearch and Kibana.
2. In Kibana, upload the sample data:
   - Go to **Machine Learning → Data Visualizer** (or **Integrations → Upload a file**).
   - Upload `data/sample-logs.csv`.
   - Set `@timestamp` as the time field and use an index name like `sample-logs-2026`.
3. Create a data view named `sample-logs-*` if Kibana did not create one automatically.
4. Import the dashboard:
   - Go to **Stack Management → Saved Objects → Import**.
   - Select `dashboards/simple-dashboard.ndjson` and confirm the import.
5. Open **Dashboard → Sample Logs Overview**.

## Customization

- If your index name is different, edit the data view title in the NDJSON file before importing.
- Duplicate the dashboard and add Lens visualizations for metrics like response time or status codes.

## Notes

The sample dashboard contains a markdown panel so it works even before you build charts. Replace it with Lens visualizations after you ingest data.

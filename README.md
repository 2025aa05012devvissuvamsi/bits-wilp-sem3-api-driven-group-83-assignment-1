# House price data pipeline on AWS

BITS WILP, AIMLCZG549 (API-driven Cloud Native Solutions), Assignment I, Group 83.

A data pipeline for a real-estate pricing problem, built on the Kaggle Ames house prices dataset (1460 rows, 81 columns).
Every 2 minutes it ingests new listings, cleans the data, runs the EDA and writes a report to S3.
All activity is logged to CloudWatch and shown on a CloudWatch dashboard.

## Stack

- EventBridge Scheduler `rate(2 minutes)` starts a Step Functions workflow:
  `GenerateBatch -> Ingest -> Preprocess -> EDA`
- Each step is a Lambda function built from one container image (pandas, scikit-learn, matplotlib)
- S3 for data and reports, CloudWatch for logs, metrics, dashboard and a failed-run alarm
- AWS SAM (`template.yaml`) for deployment, region `ap-southeast-2`
- Streamlit app (`app/`) that reads everything through the AWS service APIs
- Postman collection (`postman/`) for testing the APIs

## Layout

| Path | What it is |
|---|---|
| `src/pipeline/` | pipeline steps, also the Lambda code |
| `statemachine/pipeline.asl.json` | Step Functions definition |
| `template.yaml`, `samconfig.toml`, `Dockerfile` | infrastructure and image |
| `app/` | Streamlit dashboard |
| `scripts/` | local run and Kaggle loader |
| `postman/` | API collection and environment (no keys) |
| `docs/SETUP_AND_VIDEO_GUIDE.md` | full setup steps |

## Quick start

Deploy from AWS CloudShell (Sydney):

```bash
git clone https://github.com/2025aa05012devvissuvamsi/bits-wilp-sem3-api-driven-group-83-assignment-1.git grp83
cd grp83
sam build
sam deploy --parameter-overrides KaggleApiToken=<your-kaggle-token>
```

Run the app locally:

```powershell
pip install -r app/requirements.txt
python -m streamlit run app/app.py
```

Run the pipeline locally without AWS (needs `data/train.csv`):

```powershell
pip install -r requirements-dev.txt
python scripts/run_local.py --fresh --runs 2
```

The schedule is deployed disabled. Turn it on from the app sidebar only while testing, to keep costs low.

## Team

| Member | BITS ID |
|---|---|
| P Vamsi Krishna | 2025aa05012 |
| Sahini Murali Krishna | 2025aa05798 |
| Kameswara Rao K. | 2025aa05622 |
| Ansarul Islam Laskar | 2025aa05568 |

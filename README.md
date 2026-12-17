# SENTINEL cloud mapping: AWS, Azure and GCP, with the AWS column proved in code

This repository decides where each part of the SENTINEL fraud platform would run on AWS, Azure and GCP, and proves the AWS choices with one notebook:

1. a comparison table of services (below),
2. an IAM group with a least-privilege policy and a user, and proof that other actions are denied,
3. a boto3 script that creates an S3 bucket, uploads sample corpus documents, lists their sizes and makes a presigned link that expires in 15 minutes,
4. an EC2 report of instance families with vCPU and memory, and the pick for the API and for training,
5. clean-up that deletes the objects and the bucket.

## 1. Where every part of SENTINEL runs

| SENTINEL component | AWS | Azure | GCP | Why |
|---|---|---|---|---|
| Compute for the API | ECS on Fargate (or EC2 `m7i` behind an ALB) | Azure Container Apps (or AKS / VMs) | Cloud Run (or GKE / Compute Engine) | Stateless FastAPI container with steady load; serverless containers avoid patching servers, and the SENTINEL stream and UI already run on Fargate |
| GPU for training | EC2 `g5` (NVIDIA A10G, 24 GB); `p4d`/`p5` only for large jobs | NC-series VMs (e.g. NCasT4_v3, NC A100 v4) | Compute Engine G2 (L4) or A2 (A100) VMs | Qwen2.5-0.5B with LoRA/QLoRA needs one mid-size GPU; A100/H100 classes cost far more and need quota |
| Object storage for the corpus | S3 | Blob Storage | Cloud Storage | Cheap, durable documents with time-limited links (presigned / SAS / signed URLs) and upload events for re-indexing |
| Relational database | RDS for PostgreSQL (or Aurora) | Azure Database for PostgreSQL | Cloud SQL for PostgreSQL | Transactions and features are tabular, looked up by id and split; `pgvector` can double as a vector store |
| Document database | DocumentDB (MongoDB-compatible, not identical) | Cosmos DB (API for MongoDB or NoSQL) | Firestore (or MongoDB Atlas) | Case files and investigator notes are semi-structured JSON that changes shape |
| Vector search | OpenSearch (or S3 Vectors, `pgvector` on RDS, Bedrock Knowledge Bases) | Azure AI Search (or `pgvector` on PostgreSQL) | Vertex AI Vector Search (or `pgvector` on Cloud SQL / AlloyDB) | Top-k nearest policy chunks with document and chunk id for citations; the current build uses Qdrant |
| Cache | ElastiCache (Redis / Valkey) | Azure Managed Redis (successor to Azure Cache for Redis) | Memorystore | Sub-millisecond reads for velocity counters and hot features |
| Streaming of live transactions | Kinesis Data Streams | Event Hubs | Pub/Sub (+ Dataflow) | Ordered, high-throughput ingest with replay; SENTINEL already uses Kinesis |
| Managed LLMs | Bedrock | Azure OpenAI / Foundry Models | Vertex AI (Gemini, Model Garden) | Explanations without hosting GPUs; access is controlled by the cloud's IAM and data stays in that cloud |
| ML training workspace | SageMaker AI | Azure Machine Learning | Vertex AI (Training, Workbench) | Managed training jobs, tracking, registry and endpoints in one place |
| Monitoring | CloudWatch | Azure Monitor (Log Analytics, Application Insights) | Cloud Monitoring + Cloud Logging | Metrics, logs and alarms for latency, errors and stream lag |
| Audit logs | CloudTrail | Azure Activity Log (via Monitor) | Cloud Audit Logs | Tamper-resistant record of who called which API, kept in locked-down storage for regulators |
| Graph (extra, from task 2) | Neptune | Cosmos DB for Apache Gremlin | Spanner Graph (or Neo4j Aura) | Device and customer neighbourhood queries are graph traversals |

Only the AWS column is exercised by code. Azure and GCP entries are design choices; check each provider's current documentation before building.

## 2. IAM: least privilege

The notebook creates the group `sentinel-lab-group` with this inline policy (the bucket name and region are filled in at run time) and the user `sentinel-lab-user`. There is no `AdministratorAccess` anywhere.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageOneBucket",
      "Effect": "Allow",
      "Action": [
        "s3:CreateBucket",
        "s3:DeleteBucket",
        "s3:ListBucket",
        "s3:GetBucketLocation",
        "s3:PutBucketPublicAccessBlock"
      ],
      "Resource": "arn:aws:s3:::BUCKET_NAME"
    },
    {
      "Sid": "ObjectsInThatBucketOnly",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::BUCKET_NAME/*"
    },
    {
      "Sid": "DescribeEc2InOneRegion",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstanceTypes",
        "ec2:DescribeInstanceTypeOfferings"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "REGION_NAME"
        }
      }
    }
  ]
}
```

`proof/02_iam_denied_proof.txt` shows the lab user being **denied** `s3:ListAllMyBuckets`, `s3:PutObject` into another bucket, `ec2:DescribeVolumes` and `iam:ListUsers`, while `ec2:DescribeInstanceTypes` is allowed.

## 3. Setup

Requirements: Python 3.10+, a **sandbox** AWS account with a billing budget, and the AWS CLI v2.

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

python -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env                # Windows: copy .env.example .env
```

1. Sign in with an admin or SSO profile for the one-time IAM setup, for example `aws configure sso`, then `aws sso login --profile <name>`.
2. Edit `.env`: set `ADMIN_PROFILE` to that profile name (and `AWS_REGION` if you do not want `ap-south-1`).
3. `.env` holds profile names only. The lab user's access key is written to `~/.aws/credentials`, never to the repository.

## 4. How to run

```bash
jupyter notebook sentinel_aws_cloud.ipynb
```

Run the cells from top to bottom. Sections 2 to 5 create the IAM user, prove the denials, create the bucket, upload `corpus_sample/`, print the listing and the presigned link, print the EC2 report, then delete the objects and the bucket. Every section also saves its output to `proof/`. To use your real corpus, put your documents in `corpus_sample/` before running section 3.

Costs: one tiny S3 bucket for a few minutes. No EC2 instance is launched. When you are finished, set `RUN_IAM_TEARDOWN = True` in the last AWS cell to remove the lab user.

## 5. Output

Screenshots of a real run (add yours to `screenshots/` with these names):

| Step | Screenshot |
|---|---|
| IAM denied proof | ![IAM denied](screenshots/01-iam-denied-proof.png) |
| S3 listing and presigned link | ![S3](screenshots/02-s3-listing-presigned-link.png) |
| EC2 families and recommendation | ![EC2](screenshots/03-ec2-recommendation.png) |
| Clean-up | ![Cleanup](screenshots/04-cleanup.png) |

Text versions are in `proof/` (the presigned signature is removed from the saved files).

## 6. Security notes

- No keys, passwords or `.tfstate` files are committed. `.env`, `*.tfstate`, `*.tfvars`, key files and the rendered policy are in `.gitignore`.
- Before pushing, run `git status` and check that none of them appear. Clear the notebook outputs (Kernel menu, Restart and clear outputs) so presigned links and account details are not published.
- If a key is ever committed, deactivate it in IAM immediately. Deleting the file does not remove it from git history.
- The bucket blocks all public access. Documents are shared only through the 15-minute presigned link.

## 7. Publish to GitHub (public repository)

```bash
# 1. In Jupyter: Kernel > Restart and clear all outputs, then save
# 2. In the project folder:
git init
git add .
git status          # check: .env, *.tfstate and iam/policy.rendered.json must NOT be listed
git commit -m "SENTINEL cloud mapping and AWS proof"
# 3. Create an empty PUBLIC repository on GitHub, then:
git remote add origin https://github.com/<your-username>/<your-repo>.git
git branch -M main
git push -u origin main
```

Replace `<your-username>/<your-repo>` in the clone command above with your real repository.

## 8. Files

```
sentinel_aws_cloud.ipynb      the whole lab, one group of cells per section (0 to 5)
iam/policy.template.json      least-privilege policy with placeholders
corpus_sample/                documents uploaded to S3 (synthetic samples by default)
proof/                        saved outputs of each section
screenshots/                  screenshots used above
.env.example                  profile names and region (no secrets)
.gitignore
requirements.txt
```

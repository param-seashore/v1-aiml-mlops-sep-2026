# AWS SageMaker Model Release Pipeline — End-to-End Project Flow

This diagram follows the uploaded `Class17_AWS_SageMaker_Model_Release_Pipeline(1).ipynb` notebook. `[P#]` labels mark project phases, not notebook cell numbers. The registry-stage caveat after the diagram identifies a discrepancy between the notebook's narrated result and the supplied `release/deploy.py` code.

## High-level Mermaid diagram

This is the **overview**. The detailed text flow below explains what each stage does and which scripts execute it. The release gate compares the new artifact with the candidate on `main`; a production rollback is a separate workflow.

```mermaid
flowchart TD
    A["Pretrained XGBoost model artifact"] --> B["Pull request: CI quality gate"]
    B --> C{"Business metrics pass?"}
    C -- No --> STOP["Block merge"]
    C -- Yes --> D["Merge candidate change into main"]
    D --> E["Upload model to S3 and register SageMaker version"]
    A --> MANUAL["Manual release trigger"]
    MANUAL --> E
    E --> F["GitHub production: human approval"]
    F --> G["Approve registry version and deploy"]
    G --> H{"Endpoint already exists?"}
    H -- No --> I["Create first endpoint"]
    H -- Yes --> J["Blue/green canary with CloudWatch alarms"]
    I --> K["Verify actual live endpoint config"]
    J -- Healthy --> K
    J -- Alarm --> AUTO["SageMaker automatically restores old fleet"]
    AUTO --> FAILED["Release verification fails"]
    K --> L{"Expected version serving?"}
    L -- No --> FAILED
    L -- Yes --> M["Run live inference check: release complete"]
    M --> N["Optional: operator requests rollback to earlier version"]
    N --> O["GitHub production: human approval"]
    O --> P["Deploy prior registry version all at once"]
    P --> Q["Verify restored version is live"]
```

**Two distinct recovery paths:** CloudWatch alarms can automatically reverse a monitored canary deployment; an operator can separately trigger `rollback.yml` to restore an earlier registered model version. Registry lifecycle stage handling has the implementation caveat noted below.

## Detailed project flow

```text
START — a trained hotel-cancellation model is ready for release
  │
  ▼
[P0] Understand the release artifacts (training is ALREADY complete)
  │
  ├── Task ─────────── predict P(is_canceled) from 29 numeric features
  ├── models/baseline ─── XGBoost, 100 trees × depth 4 → first release
  ├── models/weighted ─── XGBoost, 300 trees × depth 6, cancellations ×3
  │                       → deliberately failing candidate
  ├── models/retrained ── XGBoost, 300 trees × depth 4 → passing candidate
  ├── candidate/model.tar.gz ── only model file the pipeline releases
  └── data/live.csv + live_labels.csv ── 1,000 known booking outcomes
  │
  ▼
[P1] BOOTSTRAP — prepare the release machinery (mostly one-time)
  │
  ├── GitHub: own repo, gh CLI, .github/workflows/release.yml
  ├── Local: Python environment + pinned boto3, explore.ipynb
  ├── AWS: infra/up.py
  │    ├── S3 bucket / hotel/releases/ prefix for versioned model files
  │    ├── IAM execution role for the SageMaker endpoint
  │    ├── IAM user + access key for GitHub Actions
  │    └── CloudWatch alarms: hotel-release-errors and -latency
  ├── GitHub Actions secrets: AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY
  ├── GitHub environment: production + required human reviewer
  └── infra/protect.sh: main requires PR + passing 'gate' check
  │
  ▼
[P2] EVENT ROUTER — what starts a workflow?
  │
  ├── A pull request opens / updates ────────────────┐
  │                                                   │
  │    [P3] QUALITY GATE — release/gate.py            │
  │      ├── load candidate/model.tar.gz from PR      │
  │      ├── load old candidate from origin/main       │
  │      │   (git show; NO AWS credentials needed)    │
  │      ├── score both on the same 1,000 bookings     │
  │      ├── flag bookings with predicted P > 0.5     │
  │      ├── false-alarm share = FP / (TP + FP)        │
  │      │   lower is better                           │
  │      ├── catch rate = TP / (TP + FN)               │
  │      │   higher is better                          │
  │      └── tolerate at most                         │
  │          +0.02 false-alarm share or               │
  │          -0.02 catch rate vs. main                 │
  │             │                                     │
  │             ├── FAIL → required check blocks PR   │
  │             │          weighted: 513 flagged,     │
  │             │          241 false alarms; reject   │
  │             │                                     │
  │             └── PASS → PR may merge to main       │
  │                        retrained: 289 flagged,    │
  │                        85 false alarms           │
  │                        │                          │
  ├── merge/push to main changing candidate/** ◄──────┘
  │                        │
  ├── manually run release.yml (first release / drill)
  │                        │
  │                        ▼
  │    [P4] REGISTER JOB — release/register.py
  │      ├── configure AWS credentials from GitHub secrets
  │      ├── obtain commit SHA + GitHub Actions run URL
  │      ├── create SageMaker model group if missing:
  │      │   hotel-cancellations
  │      ├── upload candidate/model.tar.gz to
  │      │   s3://<bucket>/hotel/releases/<commit>/model.tar.gz
  │      ├── create_model_package(...)
  │      │   ├── AWS XGBoost serving container
  │      │   ├── S3 model location
  │      │   ├── metadata: git_sha, Actions run URL
  │      │   └── approval: PendingManualApproval
  │      └── return new registry version through GITHUB_OUTPUT
  │                        │
  │                        ▼
  │    [P5] PRODUCTION HUMAN APPROVAL — GitHub environment
  │      ├── deploy job waits for a required reviewer
  │      ├── registry version exists, but is not live
  │      └── reviewer approves → deploy job proceeds
  │          (deploy.py records that approval in SageMaker)
  │                        │
  │                        ▼
  │    [P6] DEPLOY — release/deploy.py VERSION
  │      ├── update_model_package → Approved
  │      ├── create SageMaker model referring to registered package
  │      ├── create endpoint configuration:
  │      │   2 × ml.m5.large, version-specific name
  │      └── does hotel-release endpoint already exist?
  │            │
  │            ├── NO → create_endpoint (first release, no canary)
  │            │
  │            └── YES → update_endpoint (blue/green)
  │                      ├── blue: old serving fleet
  │                      ├── green: new fleet created separately
  │                      ├── CANARY: 1 of 2 instances' traffic (~50%)
  │                      ├── observe for 300 seconds
  │                      ├── monitor CloudWatch error + latency alarms
  │                      ├── healthy → all traffic to green
  │                      │             keep blue another 120 seconds
  │                      └── alarm → SageMaker automatically restores blue
  │                        │
  │                        ▼
  │    [P7] VERIFY THE REAL ENDPOINT — do not trust the waiter alone
  │      ├── endpoint_in_service waiter returns
  │      └── describe_endpoint: EndpointConfigName == expected version?
  │            │
  │            ├── NO → SageMaker is serving old version
  │            │          ├── read FailureReason
  │            │          ├── mark attempted version Rejected
  │            │          └── fail workflow; old Production stays live
  │            │
  │            └── YES → new model actually serves traffic
  │                       ├── intended registry lifecycle update:
  │                       │   new → Production; former → Archived (*)
  │                       ├── release/check_live.py
  │                       │   → invoke endpoint on 1,000 bookings
  │                       └── inspect outcome, endpoint, registry
  │                           │
  │                           ▼
  │                [P8] RELEASE COMPLETE — served model is verified
  │                baseline v1: 239 flagged / 78 false alarms
  │                retrained v2: 289 flagged / 85 false alarms
  │
  ├── manually run rollback.yml(version=N) ────────────────┐
  │                                                       │
  │   [P9] OPERATOR-INITIATED ROLLBACK                   │
  │     ├── GitHub environment 'production' reviewer       │
  │     ├── same production concurrency protection         │
  │     ├── SKIP PR quality gate                           │
  │     ├── SKIP S3 upload and model registration           │
  │     ├── release/deploy.py N --rollback                 │
  │     ├── reuse existing registered model version        │
  │     ├── blue/green ALL_AT_ONCE (no 300-sec canary)     │
  │     ├── verify endpoint and run check_live.py          │
  │     └── former Production → Rejected + Archived        │
  │                                                       │
  │         Important: rollback changes AWS, NOT Git main │
  │         → future PRs still compare against main's file │
  │         → restoring older file in Git may fail gate    │
  │                                                       │
  └───────────────────────────────────────────────────────┘
  │
  ▼
[P10] OBSERVABILITY & FAILURE DRILLS — run alongside releases
  ├── release/watch.py: invoke endpoint every 5 seconds
  │    └── baseline gives 239 flags; retrained gives 289
  │        alternating numbers reveal the canary switch
  ├── explore.ipynb: inspect versions, approvals, stages and endpoint
  ├── forced CloudWatch ALARM during canary
  │    └── SageMaker restores old fleet; deploy.py must fail honestly
  └── common pitfalls:
       ├── gate exists but is not a required status check
       ├── S3 PutObject granted without GetObject
       ├── confusing GitHub review with SageMaker approval status
       └── endpoint role lacks cloudwatch:DescribeAlarms
  │
  ▼
[P11] TEAR DOWN — infra/down.py
  ├── delete endpoint FIRST (ongoing compute cost)
  ├── delete endpoint configurations, models, registry versions/group
  ├── delete both alarms, release model objects, IAM role and user/key
  └── shared bucket remains; Studio domain is cleaned separately
  │
  ▼
END RESULT — a reviewable model release path with a way back:
  PR → enforced business-metric gate → S3 + versioned registry
     → human approval → monitored endpoint switch
     → actual-live verification → recorded release state
  PLUS: automatic alarm rollback and human-triggered rollback.

[P12] PRINCIPLES REINFORCED THROUGHOUT
  • train once, then promote an existing model artifact through release
  • evaluate operational metrics at the decision threshold, not only validation
  • a CI gate protects nothing unless GitHub requires it
  • a registry version is a record; the endpoint is the serving truth
  • carry commit SHA and workflow run URL into registry metadata
  • keep automatic release rollback separate from manual business rollback
```

**Implementation caveat (*)**: The notebook describes setting the newly deployed model package's lifecycle stage to `Production`, but its displayed `release/deploy.py` never makes that `update_model_package` call. It only archives a version *already* marked `Production`, and then prints that the new version is Production. As written, the stage transitions shown in the sample outputs would not follow from that script alone. A lifecycle update on the selected package is needed after the endpoint configuration check succeeds, for example:

```python
sm.update_model_package(
    ModelPackageArn=arn,
    ModelLifeCycle={
        "Stage": "Production",
        "StageStatus": "Approved",
        "StageDescription": f"Serving on {ENDPOINT}",
    },
)
```

The diagram describes the intended registry lifecycle and explicitly marks this missing operation. In the notebook, the quality gate also compares against the model file on `main`, **not** necessarily the currently serving version after a manual rollback.

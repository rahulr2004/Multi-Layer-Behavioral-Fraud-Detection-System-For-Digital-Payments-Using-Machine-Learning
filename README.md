# Multi-Layer Behavioral Fraud Detection System for Digital Payments

MLBFD is a research prototype for UPI-style payments. A sender transfers virtual funds to a registered payee. Before the transfer settles, the server evaluates the sender's recent activity, the payee, the device and the payment details. It can approve the transfer, warn the sender, request two verification codes or block the payment. An administrator can inspect the decision and its contributing signals.

The project includes a Flask service, a browser-based wallet and admin dashboard, three Flutter clients, a model training pipeline and the team's [research paper (PDF)](docs/research-paper.pdf).

## How a payment is evaluated

1. **Identify the parties.** A registered user signs in and selects a registered payee. Login and payment authorization use separate PINs.
2. **Build the transaction context.** The backend derives features from the amount, time, sender history, device, location and payee relationships. For example, it compares the requested amount with the sender's typical payment and checks how many payments they recently attempted.
3. **Combine seven risk signals.** The engine uses a trained stacking model when available and a weighted score as its fallback. Rules can raise the final score when the combined score understates a risk, such as a mismatch between a QR code and the selected payee.
4. **Act on the final score.** A step-up holds the payment pending verification by email and Telegram. The decision includes layer scores and reasons. When a compatible tree model is available, the system can also return SHAP feature contributions.

| Risk layer | What the engine examines |
| --- | --- |
| Behavioral model | How the transaction compares with patterns learned from the 22-feature input |
| Velocity | Recent bursts of payments |
| Payment graph | Flow between accounts and signs of a possible mule account |
| Payee and QR | Payee history, reported scam identifiers and QR consistency |
| Account compromise | Device changes and unusual travel between observed locations |
| Amount deviation | How far the requested amount departs from the sender's history |
| Website trust | Reputation of a domain associated with the payment |

| Final score | Decision | Effect |
| --- | --- | --- |
| Below 40 | `APPROVED` | Allow the transfer |
| 40 to below 60 | `APPROVED_WITH_WARNING` | Allow the transfer and flag the risk |
| 60 to below 80 | `REQUIRES_2FA` | Require verification before settlement |
| 80 to 100 | `BLOCKED` | Stop the transfer |

See the [scoring engine](backend/fraud_detection.py), [prediction and explanation code](backend/predictor.py) and [transfer routes](backend/api.py).

## Run the web application

The project workflow uses **Python 3.11**. SQLite is the default database and Waitress serves the Flask app. A fresh checkout runs the scoring engine with its fallback behavior until you supply trained model files. The datasets, weights, local database and live service credentials are excluded from version control.

### 1. Install the Python environment

On Windows, run these commands in PowerShell. The final argument to `git clone` sets a short local folder name.

```powershell
git clone https://github.com/rahulr2004/Multi-Layer-Behavioral-Fraud-Detection-System-For-Digital-Payments-Using-Machine-Learning.git mlbfd
cd mlbfd
py -3.11 -m venv backend\.venv
.\backend\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
Copy-Item .env.example .env
```

On Linux or macOS, use `python3.11 -m venv backend/.venv`, activate it with `source backend/.venv/bin/activate`, then run `python -m pip install -r backend/requirements.txt` and `cp .env.example .env`. Use that environment's `python` for the commands below.

### 2. Configure the server and verification channels

Edit the repository-root `.env`. The application loads this file at startup.

| Settings | What to supply |
| --- | --- |
| `MLBFD_SECRET_KEY`, `JWT_SECRET_KEY`, `HASH_PEPPER` | Three independent random values. Generate one per setting with `python -c "import secrets; print(secrets.token_hex(32))"`. Keep these stable across restarts. |
| `DATABASE_URL` | Keep the template's SQLite URL for the local demo. |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USER`, `EMAIL_PASSWORD`, `EMAIL_FROM` | SMTP settings for delivering the email code. For Gmail, use an app password. |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_BOT_USERNAME` | Credentials for your own bot. Enable polling for the interactive registration flow. |
| `EMAIL_DRY_RUN`, `TELEGRAM_DRY_RUN` | Set both to `false` for real delivery. The automated payment-flow smoke test uses mock senders. |

The OTP setup guide walks through linking a Telegram account and diagnosing delivery failures. [OTP setup](OTP_SETUP.md) · [Email](README_EMAIL.md) · [Telegram](README_TELEGRAM.md)

### 3. Start the service and try a payment

```powershell
.\backend\.venv\Scripts\python.exe backend\otp_doctor.py
.\backend\.venv\Scripts\python.exe serve.py
```

Open [registration](http://localhost:5000/user/register) and create two demo accounts with distinct contact details. Complete verification for both, then use the [wallet](http://localhost:5000/user/login) to send a small amount from one account to the other. Open the [admin dashboard](http://localhost:5000/admin) on the server machine to inspect the transaction, its verdict and any alerts.

For a phone on the same Wi-Fi, enter the server's LAN address in the client. The Android WebView client presents the web wallet. The separate sender and receiver clients have their own Flutter projects. [Phone setup](README_PHONE_APP.md) · [Flutter APK builds](README_APK.md) · [LAN setup](README_LAN.md)

## Training the models

The prediction layer supports XGBoost, random forest, logistic regression, isolation forest, a dense neural network, an attention LSTM and a reconstruction autoencoder. The trainer consumes four prepared data sources, splits each in chronological order and writes model artifacts under `backend/models/`.

1. Obtain the inputs used by the loader. Under the dataset root it expects `Tier1/PS_20174392719_1491204439457_log.csv`, `Tier1/train_transaction.csv`, `Tier1/train_identity.csv` and `Tier2/Base.csv`. Set `RAW_DATASETS_DIR` in the [data loader](backend/data_loader.py) to your dataset directory. The archived default is a machine-specific Windows path.
2. Run the commands below from the repository root using the project environment. The loader prepares PaySim, IEEE-CIS and Bank Account Fraud (BAF) data. The simulator generates the fourth input. Both write to `data/`.
3. Restart the server after training so it loads the artifacts. Calibration and fusion write additional outputs consumed by the prediction pipeline.

```bash
python data_loader.py
python upi_simulator.py
python train_all_models.py
python calibrate_and_tune.py
python learned_fusion.py
```

The [dataset audit](DATA_AUDIT.md) describes available fields, feature mappings and leakage checks. The [feature builder](backend/feature_builder.py) defines the input order.

## What the research paper measured

The team evaluated the **model layer** offline on synthetic PaySim transfers and BAF account applications, preserving the natural proportion of fraud. These are the paper's reported XGBoost results. End-to-end accuracy on observed UPI payments remains unmeasured.

| Evaluation | Fraud-class F1 | Precision-recall metric |
| --- | ---: | ---: |
| PaySim extract, random split | 0.831 | PR-AUC 0.894 |
| BAF, random split | 0.244 | PR-AUC 0.164 |
| Later PaySim transfers from unseen senders, using amount and type | 0.307 | Average precision 0.226 |
| Same PaySim transfers, adding closing balances and simulator flag | 0.790 | Average precision 0.724 |
| Later BAF applications, using application-time fields | 0.266 | Average precision 0.191 |

The two time-ordered PaySim rows use the same test transfers. The higher F1 includes closing balances and a simulator flag, so the amount-and-type row is the relevant comparison for a decision made when a payment is requested. Tables IV and VI give the splits and evaluation details. [Research paper](docs/research-paper.pdf)

## Verification

Run these commands from the repository root with the configured Python environment.

| Command | What it checks |
| --- | --- |
| `python scripts/smoke_test.py` | Exercises registration, login and payment decisions using mock OTP senders and a temporary database. The test forces payment verdicts to exercise each policy path. |
| `python -m pytest -q` | Runs the backend regression suite. Some tests assert that prepared datasets, trained models and calibration outputs exist locally. |
| `python latency_benchmark.py --iterations 10` | Samples scoring latency. Use a demo database because the benchmark can create test users. |

The [accuracy and latency report](ACCURACY_REPORT.md) records earlier project runs. The [GitHub Actions workflow](.github/workflows/ci.yml) defines the checks run on pushes and pull requests.

## Repository guide

| Location | Contents |
| --- | --- |
| [backend](backend/) | Flask API, database models, OTP delivery, risk scoring, training and inference |
| [dashboard](dashboard/) | Wallet and admin templates, browser JavaScript and stylesheets |
| [flutter_app](flutter_app/) | Android WebView client (`mlbfd_app`) and dedicated sender and receiver clients |
| [database](database/) | SQL schema |
| [tests](tests/) and [scripts](scripts/) | Regression tests, smoke test and project maintenance utilities |
| [docs](docs/) | Research paper, project report, architecture reference and report-generation code |

For implementation details, start with the [full project reference](docs/MLBFD_Complete_Project_Details.md) or its [PDF edition](docs/MLBFD_Complete_Project_Details.pdf). The [technical handoff](PROJECT_HANDOFF.md) and [hosting guide](README_HOSTING.md) cover operations.

## Authors and project history

The paper lists **Rahul R, Vandana Sardar, Jalaja G, Vikyath Shetty, Chirag P and Darshan Kumar M Kamagond** of the Department of AI and Machine Learning, BGS College of Engineering and Technology, Bengaluru. This repository publishes the supplied project snapshot and accompanying paper. The original project documentation points to the [team repository](https://github.com/chiragparamesh/Major-Project).
